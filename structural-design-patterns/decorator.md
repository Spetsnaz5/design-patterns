# Decorator 設計模式

## 1. Intent (意圖)
![decorator](../images/decorator.png)
裝飾者模式 (Decorator) 是一種結構型設計模式，它能讓你將行為封裝在包含這些行為的特殊封裝物件中，從而動態地將新行為附加到物件上。

## 2. Problem (問題)
想像一個通知函式庫，最初只支援電子郵件。當需要新增簡訊、Facebook、Slack 等通知方式時，若使用繼承來組合多種通知類型，會導致子類別數量呈組合式爆炸性增長，使程式碼臃腫且難以管理。

## 3. 如何實作 (How to Implement)
1.  確定核心元件和多個可選層次。
2.  建立一個包含共同方法的元件介面。
3.  實作一個具體元件類別，定義其基本行為。
4.  建立一個基礎裝飾器類別，它應包含一個對被包裝物件的引用（類型為元件介面），並將所有工作委派給該物件。
5.  確保所有類別都實作元件介面。
6.  透過繼承基礎裝飾器來建立具體裝飾器，在呼叫父方法之前或之後添加其行為。
7.  客戶端程式碼負責建立和組合裝飾器。

## 4. Structure (物件結構)

```text
+-----------------------+
|<<interface>>Component |
+-----------------------+
| + execute()           |
+-----------+-----------+
            ^
            |
    +-------+-------+
    |               |
+-----------+   +-----------+
|ConcreteComp|  | BaseDecor |
|           |  | (abstract)|
+-----------+   +-----------+
| + execute()|  | - wrapper |
+-----------+   +-----------+
                | + execute()|
                +-----------+
                    ^
                    |
                +-----------+
                |ConcreteDec|
                +-----------+
                | + execute()|
                +-----------+
```

**詳細解說：**
1.  **Component (組件介面)**：宣告封裝器和被封裝物件公用的介面。
2.  **Concrete Component (具體組件)**：被封裝物件類別。它定義了基礎行為，但裝飾器可以改變這些行為。
3.  **Base Decorator (基礎裝飾器)**：擁有一個指向被封裝物件的參考欄位。
4.  **Concrete Decorators (具體裝飾器)**：定義了可動態新增至組件的額外行為。

## 5. Applicability (適用性)
當需要在執行時為物件添加新行為，而無需修改其現有程式碼時，應使用裝飾者模式。它允許將業務邏輯分層，並在執行時動態組合不同層次的物件，同時保持共同介面。當無法使用繼承來擴展物件行為時（例如，對於 `final` 類別），此模式也很有用。

### 使用場景範例 (PHP)

**場景一：不同類型的通知系統**
如問題所述，基礎是傳送郵件，裝飾器可以增加傳送簡訊、微信通知等功能。

```php
interface Notifier { public function send(string $message): void; }
class EmailNotifier implements Notifier { public function send(string $message): void { echo "Email: $message\n"; } }

abstract class BaseDecorator implements Notifier {
    protected $wrappee;
    public function __construct(Notifier $n) { $this->wrappee = $n; }
    public function send(string $message): void { $this->wrappee->send($message); }
}
```

## 6. Pseudocode (範例)

### PHP 範例

```php
<?php

namespace RefactoringGuru\Decorator\Conceptual;

/**
 * The base Component interface defines operations that can be altered by
 * decorators.
 * 
 * 基礎組件介面定義了可被裝飾器修改的操作。
 */
interface Component
{
    public function operation(): string;
}

/**
 * Concrete Components provide default implementations of the operations. There
 * might be several variations of these classes.
 * 
 * 具體組件提供操作的預設實作。
 */
class ConcreteComponent implements Component
{
    public function operation(): string
    {
        return "ConcreteComponent";
    }
}

/**
 * The base Decorator class follows the same interface as the other components.
 * The primary purpose of this class is to define the wrapping interface for all
 * concrete decorators. The default implementation of the wrapping code might
 * include a field for storing a wrapped component and the means to initialize
 * it.
 * 
 * 基礎裝飾器類別遵循與其他組件相同的介面。
 */
class Decorator implements Component
{
    /**
     * @var Component
     */
    protected $component;

    public function __construct(Component $component)
    {
        $this->component = $component;
    }

    /**
     * The Decorator delegates all work to the wrapped component.
     */
    public function operation(): string
    {
        return $this->component->operation();
    }
}

/**
 * Concrete Decorators call the wrapped object and alter its result in some way.
 */
class ConcreteDecoratorA extends Decorator
{
    public function operation(): string
    {
        return "ConcreteDecoratorA(" . parent::operation() . ")";
    }
}

class ConcreteDecoratorB extends Decorator
{
    public function operation(): string
    {
        return "ConcreteDecoratorB(" . parent::operation() . ")";
    }
}

function clientCode(Component $component)
{
    echo "RESULT: " . $component->operation();
}

$simple = new ConcreteComponent();
$decorator1 = new ConcreteDecoratorA($simple);
$decorator2 = new ConcreteDecoratorB($decorator1);
clientCode($decorator2);
```

### Python 範例

```python
class Component():
    """
    The base Component interface defines operations that can be altered by
    decorators.
    """

    def operation(self) -> str:
        pass


class ConcreteComponent(Component):
    def operation(self) -> str:
        return "ConcreteComponent"


class Decorator(Component):
    """
    The base Decorator class follows the same interface as the other components.
    """

    _component: Component = None

    def __init__(self, component: Component) -> None:
        self._component = component

    @property
    def component(self) -> Component:
        return self._component

    def operation(self) -> str:
        return self._component.operation()


class ConcreteDecoratorA(Decorator):
    def operation(self) -> str:
        return f"ConcreteDecoratorA({self.component.operation()})"


class ConcreteDecoratorB(Decorator):
    def operation(self) -> str:
        return f"ConcreteDecoratorB({self.component.operation()})"


def client_code(component: Component) -> None:
    print(f"RESULT: {component.operation()}", end="")


if __name__ == "__main__":
    simple = ConcreteComponent()
    decorator1 = ConcreteDecoratorA(simple)
    decorator2 = ConcreteDecoratorB(decorator1)
    client_code(decorator2)
```

## 7. Pros and Cons (優點和缺點)

**優點：**
*   你可以無需建立新子類別即可擴充物件的行為。
*   你可以在執行時新增或刪除物件的職責。
*   單一職責原則：你可以將實現了許多不同行為變體的類別拆分為多個較小的類別。

**缺點：**
*   在封裝器堆疊中刪除特定封裝器比較困難。
*   實作不受裝飾器棧順序影響的裝飾器比較困難。
