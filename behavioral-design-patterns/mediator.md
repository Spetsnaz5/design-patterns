# Mediator 設計模式

## 1. Intent (意圖)
![mediator](../images/mediator.png)
中介者模式 (Mediator) 是一種行為設計模式，能讓你減少物件之間混亂的依賴關係。該模式會限制物件之間的直接互動，迫使它們透過一個中介者物件進行合作。

## 2. Problem (問題)
當對話框中的多個 UI 元素（如文字欄位、核取方塊、按鈕）直接相互通訊時，會產生混亂的依賴關係，導致類別難以重用。例如，一個核取方塊可能與特定的文字欄位緊密耦合，使其無法在其他地方使用。

## 3. 如何實作 (How to Implement)
1. 識別緊密耦合的類別。
2. 宣告中介者介面，通常只需一個通知方法。
3. 實作具體中介者類別，負責儲存組件參考並管理其互動。
4. 最後，修改組件，使其僅與中介者通訊，而非直接相互通訊。

## 4. Structure (物件結構)

```text
+-----------------------+           +-----------------------+
|<<interface>>Mediator  |<----------|       Component       |
+-----------------------+           +-----------------------+
| + notify(sender, event)|          | - mediator: Mediator  |
+-----------+-----------+           +-----------+-----------+
            ^                                   ^
            |                                   |
+-----------+-----------+           +-----------+-----------+
|   ConcreteMediator    |           |   ConcreteComponent   |
+-----------------------+           +-----------------------+
| - componentA          |
| - componentB          |
| + notify(sender, event)|
+-----------------------+
```

**詳細解說：**
1.  **Components (組件)**：是包含商業邏輯的各種物件。
2.  **Mediator (中介者介面)**：宣告了與組件通訊的方法。
3.  **Concrete Mediator (具體中介者)**：封裝了各種組件間的關係。
4.  **組件不應意識到其他組件的存在**：如果組件中發生了重要的事件，它只能通知中介者。

## 5. Applicability (適用性)
當類別之間緊密耦合且難以修改、組件因依賴其他組件而無法重用，或者為了在不同情境下重用基本行為而建立大量組件子類別時，應使用中介者模式。它將類別間的關係提取到一個獨立的類別中，使組件彼此獨立且更易於重用。

### 使用場景範例 (PHP)

**場景一：航空管制系統**
飛機在降落或起飛時不直接相互通訊，而是與塔台（中介者）溝通。

```php
interface Mediator { public function notify(object $sender, string $event): void; }

abstract class BaseComponent {
    protected $mediator;
    public function setMediator(Mediator $mediator) { $this->mediator = $mediator; }
}

class Airplane extends BaseComponent {
    public function land() { $this->mediator->notify($this, "landing"); }
}
```

## 6. Pseudocode (範例)

### PHP 範例

```php
<?php

namespace RefactoringGuru\Mediator\Conceptual;

/**
 * The Mediator interface declares a method used by components to notify the
 * mediator about various events.
 * 
 * 中介者介面宣告了一個方法，組件用來通知中介者各種事件。
 */
interface Mediator
{
    public function notify(object $sender, string $event): void;
}

/**
 * Concrete Mediators implement cooperative behavior by coordinating several
 * components.
 */
class ConcreteMediator implements Mediator
{
    private $component1;
    private $component2;

    public function __construct(Component1 $c1, Component2 $c2)
    {
        $this->component1 = $c1;
        $this->component1->setMediator($this);
        $this->component2 = $c2;
        $this->component2->setMediator($this);
    }

    public function notify(object $sender, string $event): void
    {
        if ($event == "A") {
            echo "Mediator reacts on A and triggers following operations:\n";
            $this->component2->doC();
        }

        if ($event == "D") {
            echo "Mediator reacts on D and triggers following operations:\n";
            $this->component1->doB();
            $this->component2->doC();
        }
    }
}

class BaseComponent
{
    protected $mediator;
    public function __construct(Mediator $mediator = null) { $this->mediator = $mediator; }
    public function setMediator(Mediator $mediator): void { $this->mediator = $mediator; }
}

class Component1 extends BaseComponent
{
    public function doA(): void { echo "Component 1 does A.\n"; $this->mediator->notify($this, "A"); }
    public function doB(): void { echo "Component 1 does B.\n"; }
}

class Component2 extends BaseComponent
{
    public function doC(): void { echo "Component 2 does C.\n"; }
    public function doD(): void { echo "Component 2 does D.\n"; $this->mediator->notify($this, "D"); }
}

$c1 = new Component1();
$c2 = new Component2();
$mediator = new ConcreteMediator($c1, $c2);

echo "Client triggers operation A.\n";
$c1->doA();
```

### Python 範例

```python
from __future__ import annotations
from abc import ABC


class Mediator(ABC):
    """
    The Mediator interface declares a method used by components to notify the
    mediator about various events.
    """

    def notify(self, sender: object, event: str) -> None:
        pass


class ConcreteMediator(Mediator):
    def __init__(self, component1: Component1, component2: Component2) -> None:
        self._component1 = component1
        self._component1.mediator = self
        self._component2 = component2
        self._component2.mediator = self

    def notify(self, sender: object, event: str) -> None:
        if event == "A":
            print("Mediator reacts on A and triggers following operations:")
            self._component2.do_c()

        if event == "D":
            print("Mediator reacts on D and triggers following operations:")
            self._component1.do_b()
            self._component2.do_c()


class BaseComponent:
    """
    The Base Component provides the basic functionality of storing a mediator's
    instance inside component objects.
    """

    def __init__(self, mediator: Mediator = None) -> None:
        self._mediator = mediator

    @property
    def mediator(self) -> Mediator:
        return self._mediator

    @mediator.setter
    def mediator(self, mediator: Mediator) -> None:
        self._mediator = mediator


class Component1(BaseComponent):
    def do_a(self) -> None:
        print("Component 1 does A.")
        self.mediator.notify(self, "A")

    def do_b(self) -> None:
        print("Component 1 does B.")


class Component2(BaseComponent):
    def do_c(self) -> None:
        print("Component 2 does C.")

    def do_d(self) -> None:
        print("Component 2 does D.")
        self.mediator.notify(self, "D")


if __name__ == "__main__":
    c1 = Component1()
    c2 = Component2()
    mediator = ConcreteMediator(c1, c2)

    print("Client triggers operation A.")
    c1.do_a()
```

## 7. Pros and Cons (優點和缺點)

**優點：**
*   單一職責原則：你可以將多個組件間的交流萃取到同一位置，使其更易於理解和維護。
*   開閉原則：你無需修改實際組件就能新增中介者。
*   你可以減輕程式中多個組件間的耦合程度。

**缺點：**
*   中介者可能會演變成上帝物件。