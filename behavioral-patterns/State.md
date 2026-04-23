# 狀態模式 (State)

![狀態模式](https://refactoring.guru/images/patterns/content/state/state-en.png)

## 意圖 (Intent)

**狀態**是一種行為設計模式，讓你能在一個物件的內部狀態變化時改變其行為，使其看上去就像改變了自身所屬的類別一樣。

---

## 問題 (Problem)

狀態模式與**有限狀態機 (Finite State Machine)** 的概念緊密相關。

假設你有一個 `Document` (文件) 類別。文件可以處於 `Draft` (草稿)、`Moderation` (審閱) 和 `Published` (已發布) 三種狀態之一。文件的 `publish` 方法在不同狀態下的行為截然不同：
*   在 `Draft` 狀態下，它會將文件轉移到 `Moderation`。
*   在 `Moderation` 狀態下，如果目前使用者是管理員，它會將文件轉移到 `Published`。
*   在 `Published` 狀態下，它什麼都不做。

如果狀態很多，你的類別中將充斥著大量的 `if-else` 或 `switch-case` 語句。

![問題示意圖](https://refactoring.guru/images/patterns/diagrams/state/problem2-en-1.5x.png?id=b434789130221879f4320d60fc0ceba8)

---

## 解決方案 (Solution)

狀態模式建議為物件的所有可能狀態新建一個類別，然後將所有特定狀態的行為抽取到這些類別中。

原始物件（稱為**上下文 Context**）不再直接實作行為，而是儲存一個指向當前狀態物件的引用，並將所有與狀態相關的工作委派給該物件。

當需要切換狀態時，只需將上下文中的狀態物件替換為另一個即可。這讓行為的改變看起來就像是物件更換了類別。

---

## 結構 (Structure)

![結構圖](https://refactoring.guru/images/patterns/diagrams/state/structure-en.png)

1.  **上下文 (Context)**：儲存指向具體狀態物件的引用，並將所有與狀態相關的工作委派給它。
2.  **狀態 (State)**：介面宣告了特定狀態相關的方法。
3.  **具體狀態 (Concrete States)**：為特定狀態相關的行為提供自己的實作。
4.  上下文和具體狀態都可以設定上下文的下一個狀態，並修改其引用。

---

## 虛擬碼 (Pseudocode)

在本範例中，**狀態**模式讓音樂播放器的控制項根據當前的播放狀態而產生不同的行為。

![狀態模式虛擬碼範例](https://refactoring.guru/images/patterns/diagrams/state/example.png)

音樂播放器物件包含一個狀態物件的引用，該狀態物件負責執行與播放器狀態相關的所有工作。當你點擊播放器的按鈕時，播放器會將請求委派給當前的狀態物件。狀態物件在執行完動作後，可以根據需要將播放器切換到另一個狀態。

```php
<?php

// AudioPlayer 類別充當上下文。
// 它還持有一個指向某個狀態類別實例的引用，
// 該實例代表音訊播放器的當前狀態。
class AudioPlayer
{
    public State $state;
    private $UI;
    private int $volume = 0;
    private array $playlist = [];
    private string $currentSong = "";

    public function __construct()
    {
        $this->state = new ReadyState($this);

        // 上下文將使用者輸入的處理委派給狀態物件。
        // 結果自然取決於當前活動的狀態，
        // 因為每個狀態都可以以不同方式處理輸入。
        $UI = new UserInterface();
        $UI->lockButton->onClick([$this, 'clickLock']);
        $UI->playButton->onClick([$this, 'clickPlay']);
        $UI->nextButton->onClick([$this, 'clickNext']);
        $UI->prevButton->onClick([$this, 'clickPrevious']);
    }

    // 其他物件必須能夠切換音訊播放器的活動狀態。
    public function changeState(State $state): void
    {
        $this->state = $state;
    }

    // UI 方法將執行委派給當前活動的狀態。
    public function clickLock(): void
    {
        $this->state->clickLock();
    }

    public function clickPlay(): void
    {
        $this->state->clickPlay();
    }

    public function clickNext(): void
    {
        $this->state->clickNext();
    }

    public function clickPrevious(): void
    {
        $this->state->clickPrevious();
    }

    // 狀態可以呼叫上下文中的一些服務方法。
    public function startPlayback(): void
    {
        // ...
    }

    public function stopPlayback(): void
    {
        // ...
    }

    public function nextSong(): void
    {
        // ...
    }

    public function previousSong(): void
    {
        // ...
    }

    public function fastForward(int $time): void
    {
        // ...
    }

    public function rewind(int $time): void
    {
        // ...
    }
}

// 基礎狀態類別宣告所有具體狀態應實作的方法，
// 並提供一個指向與狀態關聯的上下文物件的反向引用。
// 狀態可以使用反向引用將上下文轉換到另一個狀態。
abstract class State
{
    protected AudioPlayer $player;

    // 上下文透過狀態建構函數傳遞自身。
    // 這可以幫助狀態在需要時取得一些有用的上下文資料。
    public function __construct(AudioPlayer $player)
    {
        $this->player = $player;
    }

    abstract public function clickLock(): void;
    abstract public function clickPlay(): void;
    abstract public function clickNext(): void;
    abstract public function clickPrevious(): void;
}

// 具體狀態實作與上下文狀態相關的各種行為。
class LockedState extends State
{
    // 解鎖已鎖定的播放器時，它可能進入兩種狀態之一。
    public function clickLock(): void
    {
        if ($this->player->playing) {
            $this->player->changeState(new PlayingState($this->player));
        } else {
            $this->player->changeState(new ReadyState($this->player));
        }
    }

    public function clickPlay(): void
    {
        // 已鎖定，不執行任何操作。
    }

    public function clickNext(): void
    {
        // 已鎖定，不執行任何操作。
    }

    public function clickPrevious(): void
    {
        // 已鎖定，不執行任何操作。
    }
}

// 它們也可以觸發上下文中的狀態轉換。
class ReadyState extends State
{
    public function clickLock(): void
    {
        $this->player->changeState(new LockedState($this->player));
    }

    public function clickPlay(): void
    {
        $this->player->startPlayback();
        $this->player->changeState(new PlayingState($this->player));
    }

    public function clickNext(): void
    {
        $this->player->nextSong();
    }

    public function clickPrevious(): void
    {
        $this->player->previousSong();
    }
}

class PlayingState extends State
{
    public function clickLock(): void
    {
        $this->player->changeState(new LockedState($this->player));
    }

    public function clickPlay(): void
    {
        $this->player->stopPlayback();
        $this->player->changeState(new ReadyState($this->player));
    }

    public function clickNext(): void
    {
        if ($event->doubleclick) {
            $this->player->nextSong();
        } else {
            $this->player->fastForward(5);
        }
    }
}

// 使用範例
$player = new AudioPlayer();
$player->clickPlay();
$player->clickNext();
```

---

## 適用範圍 (Applicability)

*   **當物件行為隨狀態改變而改變，且狀態數量多、程式碼頻繁變更時。**
*   **當類別中充斥著大量與物件狀態相關的巨型條件分支語句時。**
*   **當相似狀態和基於條件的狀態機轉換中存在許多重複程式碼時。**

---

## 如何實現 (How to Implement)

1.  確定哪個類別將充當**上下文**。
2.  宣告狀態介面。
3.  為每個實際狀態建立一個實作狀態介面的具體類別。
4.  在上下文類別中添加一個指向狀態介面類型的引用欄位，以及一個用於設定該欄位的公有設定器。
5.  再次檢查上下文的方法，將簡單的條件語句替換為委派給狀態物件的方法。
6.  若要切換上下文狀態，請建立一個狀態類別實例並將其傳遞給上下文。

---

## 優缺點 (Pros and Cons)

| 優點 | 缺點 |
| :--- | :--- |
| ✓ **單一職責原則**。將特定狀態相關的程式碼放在獨立類別中。 | ✗ 如果狀態機只有很少的幾個狀態，或者很少發生改變，那麼應用該模式可能會顯得過度設計。 |
| ✓ **開閉原則**。無需修改現有狀態類別或上下文即可引入新狀態。 | |
| ✓ 簡化上下文代碼，消除臃腫的狀態機條件語句。 | |

---

## 與其他模式的關係 (Relations with Other Patterns)

*   **橋接模式 (Bridge)**、**狀態**、**策略模式 (Strategy)**（在某種程度上還包括**適配器 (Adapter)**）模式的結構非常相似。但是，它們在解決不同的問題。
*   **狀態**可被視為**策略**的擴展。兩者都基於組合機制：它們都透過將部分工作委派給「幫手」物件來改變其行為。策略讓這些物件完全獨立且互不感知。但狀態模式不限制具體狀態之間的依賴關係，允許它們自行改變上下文的狀態。

---

## 程式碼範例 (Code Examples)

### PHP 範例

#### 概念範例

```php
<?php

namespace RefactoringGuru\State\Conceptual;

/**
 * 上下文 (Context) 定義了客戶端感興趣的介面。
 */
class Context
{
    /**
     * @var State 對當前狀態物件的引用。
     */
    private $state;

    public function __construct(State $state)
    {
        $this->transitionTo($state);
    }

    /**
     * 上下文允許在運行時更改狀態物件。
     */
    public function transitionTo(State $state): void
    {
        echo "Context: 轉換到 " . get_class($state) . "。\n";
        $this->state = $state;
        $this->state->setContext($this);
    }

    /**
     * 上下文將部分行為委派給當前的狀態物件。
     */
    public function request1(): void
    {
        $this->state->handle1();
    }

    public function request2(): void
    {
        $this->state->handle2();
    }
}

/**
 * 基礎狀態 (Base State) 類別。
 */
abstract class State
{
    /**
     * @var Context
     */
    protected $context;

    public function setContext(Context $context)
    {
        $this->context = $context;
    }

    abstract public function handle1(): void;

    abstract public function handle2(): void;
}

/**
 * 具體狀態 (Concrete States) 實作與上下文狀態相關的各種行為。
 */
class ConcreteStateA extends State
{
    public function handle1(): void
    {
        echo "ConcreteStateA 處理請求 1。\n";
        echo "ConcreteStateA 想要更改上下文的狀態。\n";
        $this->context->transitionTo(new ConcreteStateB());
    }

    public function handle2(): void
    {
        echo "ConcreteStateA 處理請求 2。\n";
    }
}

class ConcreteStateB extends State
{
    public function handle1(): void
    {
        echo "ConcreteStateB 處理請求 1。\n";
    }

    public function handle2(): void
    {
        echo "ConcreteStateB 處理請求 2。\n";
        echo "ConcreteStateB 想要更改上下文的狀態。\n";
        $this->context->transitionTo(new ConcreteStateA());
    }
}

/**
 * 用戶端程式碼。
 */
$context = new Context(new ConcreteStateA());
$context->request1();
$context->request2();
```

#### Output.txt: 執行結果

```text
Context: 轉換到 RefactoringGuru\State\Conceptual\ConcreteStateA。
ConcreteStateA 處理請求 1。
ConcreteStateA 想要更改上下文的狀態。
Context: 轉換到 RefactoringGuru\State\Conceptual\ConcreteStateB。
ConcreteStateB 處理請求 2。
ConcreteStateB 想要更改上下文的狀態。
Context: 轉換到 RefactoringGuru\State\Conceptual\ConcreteStateA。
```

#### 實戰範例

此範例展示了如何使用狀態模式來管理電商訂單的流轉過程（待付款、已發貨、已完成）。

```php
<?php

namespace RefactoringGuru\State\RealWorld;

/**
 * 上下文：訂單。
 */
class Order
{
    private $state;

    public function __construct() { $this->transitionTo(new PaymentPendingState()); }

    public function transitionTo(OrderState $state): void
    {
        echo "訂單狀態轉換為：" . get_class($state) . "\n";
        $this->state = $state;
        $this->state->setOrder($this);
    }

    public function proceed(): void { $this->state->proceed(); }
    public function cancel(): void { $this->state->cancel(); }
}

/**
 * 狀態基底類別。
 */
abstract class OrderState
{
    protected $order;
    public function setOrder(Order $order) { $this->order = $order; }
    abstract public function proceed(): void;
    abstract public function cancel(): void;
}

/**
 * 具體狀態：待付款。
 */
class PaymentPendingState extends OrderState
{
    public function proceed(): void { echo "付款成功，準備發貨。\n"; $this->order->transitionTo(new ShippedState()); }
    public function cancel(): void { echo "訂單已取消。\n"; }
}

/**
 * 具體狀態：已發貨。
 */
class ShippedState extends OrderState
{
    public function proceed(): void { echo "用戶已確認收貨。\n"; $this->order->transitionTo(new CompletedState()); }
    public function cancel(): void { echo "已發貨訂單不能直接取消，需申請退貨。\n"; }
}

/**
 * 具體狀態：已完成。
 */
class CompletedState extends OrderState
{
    public function proceed(): void { echo "訂單已完成，無後續操作。\n"; }
    public function cancel(): void { echo "已完成訂單不能取消。\n"; }
}

/**
 * 測試。
 */
$order = new Order();
$order->proceed();
$order->proceed();
$order->cancel();
```

#### Output.txt: 執行結果

```text
訂單狀態轉換為：RefactoringGuru\State\RealWorld\PaymentPendingState
付款成功，準備發貨。
訂單狀態轉換為：RefactoringGuru\State\RealWorld\ShippedState
用戶已確認收貨。
訂單狀態轉換為：RefactoringGuru\State\RealWorld\CompletedState
已完成訂單不能取消。
```

### Python 範例

#### 概念範例

```python
from __future__ import annotations
from abc import ABC, abstractmethod


class Context:
    """
    上下文 (Context) 類別。
    """

    _state = None

    def __init__(self, state: State) -> None:
        self.transition_to(state)

    def transition_to(self, state: State):
        print(f"Context: 轉換到 {type(state).__name__}。")
        self._state = state
        self._state.context = self

    def request1(self):
        self._state.handle1()

    def request2(self):
        self._state.handle2()


class State(ABC):
    """
    基礎狀態 (Base State) 類別。
    """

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
        print("ConcreteStateA 處理請求 1。")
        print("ConcreteStateA 想要更改上下文的狀態。")
        self.context.transition_to(ConcreteStateB())

    def handle2(self) -> None:
        print("ConcreteStateA 處理請求 2。")


class ConcreteStateB(State):
    def handle1(self) -> None:
        print("ConcreteStateB 處理請求 1。")

    def handle2(self) -> None:
        print("ConcreteStateB 處理請求 2。")
        print("ConcreteStateB 想要更改上下文的狀態。")
        self.context.transition_to(ConcreteStateA())


if __name__ == "__main__":
    context = Context(ConcreteStateA())
    context.request1()
    context.request2()
```

#### Output.txt: 執行結果

```text
Context: 轉換到 ConcreteStateA。
ConcreteStateA 處理請求 1。
ConcreteStateA 想要更改上下文的狀態。
Context: 轉換到 ConcreteStateB。
ConcreteStateB 處理請求 2。
ConcreteStateB 想要更改上下文的狀態。
Context: 轉換到 ConcreteStateA。
```
