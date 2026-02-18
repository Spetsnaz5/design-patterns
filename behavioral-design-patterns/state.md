# State 設計模式

## 1. Intent (意圖)
![state](../images/state.png)
狀態模式 (State) 是一種行為設計模式，它讓物件在其內部狀態改變時改變其行為。物件看起來好像修改了它的類別。

## 2. Problem (問題)
當物件的行為依賴於其內部狀態，且狀態轉換規則複雜時，常導致程式碼中充斥著大量的條件判斷（`if` 或 `switch` 語句）。這種基於條件判斷的狀態機難以維護，因為任何狀態或行為的變更都可能需要修改多處程式碼，導致程式碼膨脹且難以預測。

## 3. 如何實作 (How to Implement)
1.  確定哪個類別將作為「上下文」（Context），它可能是現有類別或新類別。
2.  宣告一個「狀態介面」（State Interface），定義所有狀態特有的方法。
3.  為每個具體狀態建立一個實作狀態介面的類別，並將上下文類別中與該狀態相關的程式碼提取到這些新類別中。
4.  在上下文類別中，新增一個狀態介面類型的參考欄位和一個公共設定器，用於切換當前狀態。
5.  將上下文方法中空的狀態條件判斷替換為對狀態物件相應方法的呼叫。
6.  在上下文、各個狀態或客戶端中，透過建立新的狀態類別實例並傳遞給上下文來切換狀態。

## 4. Structure (物件結構)

```text
+-----------------------+           +-----------------------+
|        Context        |           |    State (abstract)   |
+-----------------------+           +-----------------------+
| - state: State        |           | + handle1()           |
+-----------------------+<----------| + handle2()           |
| + transitionTo(state) |           +-----------+-----------+
| + request1()          |                       ^
| + request2()          |                       |
+-----------+-----------+           +-----------+-----------+
            |                       |    ConcreteState      |
            |                       +-----------------------+
            +---------------------->| + handle1()           |
                                    | + handle2()           |
                                    +-----------------------+
```

**詳細解說：**
1.  **Context (上下文)**：保存對具體狀態物件的引用，並將所有與狀態相關的工作委派給它。上下文透過狀態介面與狀態物件通訊。
2.  **State (狀態抽象類別)**：宣告特定於狀態的方法。在 PHP 實作中通常使用抽象類別以便儲存對上下文的反向引用。
3.  **Concrete States (具體狀態)**：為特定於狀態的方法提供自己的實作。狀態物件可以保存對上下文物件的反向引用，用於發起狀態轉換。
4.  **Client (客戶端)**：可以初始化上下文並傳遞初始狀態。

## 5. Applicability (適用性)
當物件的行為因其狀態而異，且狀態數量龐大或狀態相關的程式碼頻繁變更時，應使用狀態模式。它適用於類別中包含大量條件語句，根據類別欄位的值改變行為的情況，以及在基於條件的狀態機中存在大量重複程式碼的場景。

### 使用場景範例 (PHP)

**場景一：文件審核流程**
文件可能有「草稿」、「審核中」、「已發佈」等狀態。不同狀態下，點擊「發佈」按鈕的結果不同。

```php
interface State { public function publish(): void; }

class DraftState implements State {
    private $document;
    public function publish(): void { echo "Moderation.\n"; $this->document->transitionTo(new ModerationState()); }
}
```

## 6. Pseudocode (範例)

### PHP 範例

```php
<?php

namespace RefactoringGuru\State\Conceptual;

/**
 * The Context defines the interface of interest to clients. It also maintains a
 * reference to an instance of a State subclass, which represents the current
 * state of the Context.
 * 
 * 上下文（Context）定義了客戶端感興趣的介面。它還維護一個對狀態子類別實例的引用，
 * 該實例代表上下文的目前狀態。
 */
class Context
{
    private $state;

    public function __construct(State $state) { $this->transitionTo($state); }

    /**
     * The Context allows changing the State object at runtime.
     */
    public function transitionTo(State $state): void
    {
        echo "Context: Transition to " . get_class($state) . ".\n";
        $this->state = $state;
        $this->state->setContext($this);
    }

    /**
     * The Context delegates part of its behavior to the current State object.
     */
    public function request1(): void { $this->state->handle1(); }
    public function request2(): void { $this->state->handle2(); }
}

abstract class State
{
    protected $context;
    public function setContext(Context $context) { $this->context = $context; }
    abstract public function handle1(): void;
    abstract public function handle2(): void;
}

class ConcreteStateA extends State
{
    public function handle1(): void { echo "StateA handles request1.\n"; $this->context->transitionTo(new ConcreteStateB()); }
    public function handle2(): void { echo "StateA handles request2.\n"; }
}

class ConcreteStateB extends State
{
    public function handle1(): void { echo "StateB handles request1.\n"; }
    public function handle2(): void { echo "StateB handles request2.\n"; $this->context->transitionTo(new ConcreteStateA()); }
}

$context = new Context(new ConcreteStateA());
$context->request1();
$context->request2();
```

### Python 範例

```python
from __future__ import annotations
from abc import ABC, abstractmethod


class Context:
    """
    The Context defines the interface of interest to clients.
    """

    _state = None

    def __init__(self, state: State) -> None:
        self.transition_to(state)

    def transition_to(self, state: State):
        print(f"Context: Transition to {type(state).__name__}")
        self._state = state
        self._state.context = self

    def request1(self):
        self._state.handle1()

    def request2(self):
        self._state.handle2()


class State(ABC):
    @property
    def context(self) -> Context:
        return self._context

    @context.setter
    def context(self, context: Context) -> None:
        self._context = context

    @abstractmethod
    def handle1(self) -> None:
        pass

    @abstractmethod
    def handle2(self) -> None:
        pass


class ConcreteStateA(State):
    def handle1(self) -> None:
        print("ConcreteStateA handles request1.")
        self.context.transition_to(ConcreteStateB())

    def handle2(self) -> None:
        print("ConcreteStateA handles request2.")


class ConcreteStateB(State):
    def handle1(self) -> None:
        print("ConcreteStateB handles request1.")

    def handle2(self) -> None:
        print("ConcreteStateB handles request2.")
        self.context.transition_to(ConcreteStateA())


if __name__ == "__main__":
    context = Context(ConcreteStateA())
    context.request1()
    context.request2()
```

## 7. Pros and Cons (優點和缺點)

**優點：**
*   單一職責原則：將與特定狀態相關的程式碼放在單獨的類別中。
*   開閉原則：無需修改現有狀態類別或上下文即可引入新狀態。
*   消除龐大的狀態機條件陳述式，使程式碼更簡潔。

**缺點：**
*   如果狀態機只有很少的狀態或者很少發生改變，應用該模式可能會顯得過度設計。
