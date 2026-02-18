# Memento 設計模式

## 1. Intent (意圖)
![memento](../images/memento.png)
備忘錄模式 (Memento) 是一種行為設計模式，允許在不暴露物件實作細節的情況下保存和恢復物件之前的狀態。

## 2. Problem (問題)
在應用程式中實作「復原」功能時，若要儲存物件狀態的快照，直接複製物件的私有欄位會破壞封裝性，導致程式碼脆弱。若為快照而暴露內部細節，則類別會變得過於脆弱；反之，若限制存取，則無法建立快照。

## 3. 如何實作 (How to Implement)
實作備忘錄模式時，首先確定發起人（originator）類別。接著，建立一個不可變的備忘錄（memento）類別，其欄位應與發起人狀態相對應，並僅透過建構子接收資料。若語言支援，將備忘錄巢狀於發起人內部；否則，使用中介介面供其他物件與備忘錄互動，僅暴露元資料。在發起人中加入產生備忘錄（返回介面類型）和從備忘錄恢復狀態的方法。最後，管理員（caretaker）負責管理何時請求、儲存和恢復備忘錄。

## 4. Structure (物件結構)

```text
+-----------------------+           +-----------------------+
|       Originator      |           |<<interface>>Memento   |
+-----------------------+           +-----------------------+
| - state               |           | - state               |
+-----------------------+           +-----------------------+
| + save(): Memento     |           | + getState()          |
| + restore(m: Memento) |           +-----------+-----------+
+-----------+-----------+                       ^
            |                                   |
            |           +-----------------------+-----------+
            |           |               Caretaker           |
            |           +-----------------------+-----------+
            +---------->| - mementos: Memento[]             |
                        | + backup()                        |
                        | + undo()                          |
                        +-----------------------------------+
```

**詳細解說：**
1.  **Originator (發起人)**：可以生成自身狀態的快照，也可以在需要時透過快照恢復自身狀態。
2.  **Memento (備忘錄)**：是保存發起人狀態的價值物件（Value Object）。
3.  **Caretaker (管理員)**：僅知道何時以及為何保存發起人的狀態，以及何時恢復狀態。

## 5. Applicability (適用性)
當需要建立物件狀態快照以恢復到先前狀態，且直接存取物件欄位會破壞其封裝性時，可使用備忘錄模式。它允許完整複製物件狀態（包括私有欄位）並獨立儲存，適用於「復原」功能和交易回溯。

### 使用場景範例 (PHP)

**場景一：文字編輯器的狀態復原**
當編輯器內容改變時，建立一個備忘錄存入歷史堆疊中。

```php
class Editor {
    private $text;
    public function setText(string $text) { $this->text = $text; }
    public function save(): Memento { return new Memento($this->text); }
    public function restore(Memento $m) { $this->text = $m->getState(); }
}

class Memento {
    private $state;
    public function __construct(string $state) { $this->state = $state; }
    public function getState(): string { return $this->state; }
}
```

## 6. Pseudocode (範例)

### PHP 範例

```php
<?php

namespace RefactoringGuru\Memento\Conceptual;

/**
 * The Originator holds some important state that may change over time.
 */
class Originator
{
    private $state;

    public function __construct(string $state)
    {
        $this->state = $state;
        echo "Originator: My initial state is: {$this->state}\n";
    }

    public function doSomething(): void
    {
        echo "Originator: I'm doing something important.\n";
        $this->state = substr(md5(mt_rand()), 0, 10);
        echo "Originator: and my state has changed to: {$this->state}\n";
    }

    public function save(): Memento
    {
        return new ConcreteMemento($this->state);
    }

    public function restore(Memento $memento): void
    {
        $this->state = $memento->getState();
        echo "Originator: My state has changed to: {$this->state}\n";
    }
}

interface Memento
{
    public function getName(): string;
    public function getState(): string;
}

class ConcreteMemento implements Memento
{
    private $state;
    private $date;

    public function __construct(string $state)
    {
        $this->state = $state;
        $this->date = date('Y-m-d H:i:s');
    }

    public function getState(): string { return $this->state; }
    public function getName(): string { return $this->date . " / (" . substr($this->state, 0, 9) . "...)"; }
}

class Caretaker
{
    private $mementos = [];
    private $originator;

    public function __construct(Originator $originator) { $this->originator = $originator; }
    public function backup(): void { $this->mementos[] = $this->originator->save(); }
    public function undo(): void
    {
        if (!count($this->mementos)) return;
        $memento = array_pop($this->mementos);
        $this->originator->restore($memento);
    }
}

$originator = new Originator("Initial-state");
$caretaker = new Caretaker($originator);

$caretaker.backup();
$originator->doSomething();
$caretaker.undo();
```

### Python 範例

```python
from __future__ import annotations
from abc import ABC, abstractmethod
from datetime import datetime
from random import sample
from string import ascii_letters


class Originator():
    """
    The Originator holds some important state that may change over time.
    """

    _state = None

    def __init__(self, state: str) -> None:
        self._state = state
        print(f"Originator: My initial state is: {self._state}")

    def do_something(self) -> None:
        print("Originator: I'm doing something important.")
        self._state = "".join(sample(ascii_letters, 10))
        print(f"Originator: and my state has changed to: {self._state}")

    def save(self) -> Memento:
        return ConcreteMemento(self._state)

    def restore(self, memento: Memento) -> None:
        self._state = memento.get_state()
        print(f"Originator: My state has changed to: {self._state}")


class Memento(ABC):
    @abstractmethod
    def get_name(self) -> str:
        pass

    @abstractmethod
    def get_state(self) -> str:
        pass


class ConcreteMemento(Memento):
    def __init__(self, state: str) -> None:
        self._state = state
        self._date = str(datetime.now())[:19]

    def get_state(self) -> str:
        return self._state

    def get_name(self) -> str:
        return f"{self._date} / ({self._state[0:9]}...)"


class Caretaker():
    def __init__(self, originator: Originator) -> None:
        self._mementos = []
        self._originator = originator

    def backup(self) -> None:
        self._mementos.append(self._originator.save())

    def undo(self) -> None:
        if not len(self._mementos):
            return
        memento = self._mementos.pop()
        self._originator.restore(memento)


if __name__ == "__main__":
    originator = Originator("Super-duper-initial-state.")
    caretaker = Caretaker(originator)

    caretaker.backup()
    originator.do_something()
    caretaker.undo()
```

## 7. Pros and Cons (優點和缺點)

**優點：**
*   你可以在不破壞封裝性的情況下建立物件狀態快照。
*   你可以透過讓管理員維護發起人狀態歷史記錄來簡化發起人的程式碼。

**缺點：**
*   如果客戶端過於頻繁地建立備忘錄，程式將消耗大量的記憶體。
*   管理員必須完整追蹤發起人的生命週期，這樣才能銷毀過期的備忘錄。
