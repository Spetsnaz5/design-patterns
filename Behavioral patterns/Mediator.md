# 中介者模式 (Mediator)

![中介者模式](https://refactoring.guru/images/patterns/content/mediator/mediator-2x.png)

## 意圖 (Intent)

**中介者**是一種行為設計模式，能讓你減少物件之間混亂無序的依賴關係。該模式會限制物件之間的直接互動，迫使它們透過一個中介者物件進行合作。

---

## 問題 (Problem)

假設你有一個建立和編輯客戶資料的對話方塊。它由各種表單控制項組成，如文字方塊、複選框、按鈕等。

有些控制項之間存在複雜的關係。例如，選中「我有一隻狗」複選框可能會顯示一個隱藏的文字方塊用於輸入狗的名字。點擊「提交」按鈕前，需要校驗所有欄位的內容。

如果你直接在每個控制項類別中編寫這些邏輯，這些類別將變得難以複用，因為它們與特定的對話方塊緊密耦合。

![問題示意圖](https://refactoring.guru/images/patterns/diagrams/mediator/example.png)

---

## 解決方案 (Solution)

中介者模式建議停止元件之間的直接交流，使其相互獨立。元件必須透過呼叫中介者物件來間接合作。

最終，組件僅依賴於一個中介者類別，而無需與數十個其他元件耦合。

這就像機場的**航空交通管制塔台**。飛行員在起飛或降落時不會直接與其他飛行員溝通，而是與塔台聯絡。塔台負責協調所有飛機的動作，確保它們不會發生碰撞。

---

## 結構 (Structure)

![結構圖](https://refactoring.guru/images/patterns/diagrams/mediator/structure.png)

1.  **元件 (Components)**：是包含業務邏輯的各種類別。每個元件都有一個對中介者的引用。元件不了解其他元件，它們只負責通知中介者發生的事件。
2.  **中介者 (Mediator)**：介面宣告了與元件交流的方法，通常僅包含一個通知方法。
3.  **具體中介者 (Concrete Mediator)**：封裝了多個元件之間的關係。具體中介者通常會保存所有受其管理的元件引用。

---

## 虛擬碼 (Pseudocode)

在本範例中，**中介者**模式透過將各種 UI 元件（如按鈕、勾選框和文字欄位）之間的通訊轉移到一個中介者物件中，來幫助減少它們之間的依賴關係。

![中介者模式虛擬碼範例](https://refactoring.guru/images/patterns/diagrams/mediator/example.png)

與其讓組件之間相互傳遞資訊，中介者會攔截組件發出的事件，並將其轉發給其他需要的組件。例如，勾選「我有狗」勾選框後，中介者會自動顯示原本隱藏的「狗的名字」輸入欄位。

```php
<?php

// 中介者介面宣告了元件用來通知中介者各種事件的方法。
// 中介者可以對這些事件做出反應，並將執行傳遞給其他元件。
interface Mediator
{
    public function notify(Component $sender, string $event): void;
}

// 具體中介者類別。各個元件之間錯綜複雜的連接關係
// 已被解開並移入中介者中。
class AuthenticationDialog implements Mediator
{
    private string $title;
    private Checkbox $loginOrRegisterChkBx;
    private Textbox $loginUsername;
    private Textbox $loginPassword;
    private Textbox $registrationUsername;
    private Textbox $registrationPassword;
    private Textbox $registrationEmail;
    private Button $okBtn;
    private Button $cancelBtn;

    public function __construct()
    {
        // 透過將當前中介者傳入建構函數來建立所有元件物件，以建立連結。
    }

    // 當某個元件發生事件時，它通知中介者。
    // 收到通知後，中介者可自行處理，或將請求傳遞給另一個元件。
    public function notify(Component $sender, string $event): void
    {
        if ($sender === $this->loginOrRegisterChkBx && $event === "check") {
            if ($this->loginOrRegisterChkBx->checked) {
                $this->title = "Log in";
                // 1. 顯示登入表單元件。
                // 2. 隱藏註冊表單元件。
            } else {
                $this->title = "Register";
                // 1. 顯示註冊表單元件。
                // 2. 隱藏登入表單元件。
            }
        }

        if ($sender === $this->okBtn && $event === "click") {
            if ($this->loginOrRegisterChkBx->checked) {
                // 嘗試使用登入憑證尋找使用者。
                // if (!found)
                //     在登入欄位上方顯示錯誤訊息。
            } else {
                // 1. 使用註冊欄位的資料建立使用者帳號。
                // 2. 讓該使用者登入。
                // ...
            }
        }
    }
}

// 元件透過中介者介面與中介者溝通。
// 這樣，你就可以透過將元件與不同的中介者物件連結，
// 在其他情境中重用相同的元件。
class Component
{
    protected Mediator $dialog;

    public function __construct(Mediator $dialog)
    {
        $this->dialog = $dialog;
    }

    public function click(): void
    {
        $this->dialog->notify($this, "click");
    }

    public function keypress(): void
    {
        $this->dialog->notify($this, "keypress");
    }
}

// 具體元件彼此不直接溝通。它們只有一個溝通管道，
// 即向中介者發送通知。
class Button extends Component
{
    // ...
}

class Textbox extends Component
{
    // ...
}

class Checkbox extends Component
{
    public bool $checked = false;

    public function check(): void
    {
        $this->dialog->notify($this, "check");
    }

    // ...
}

// 使用範例
$dialog = new AuthenticationDialog();
$checkbox = new Checkbox($dialog);
$checkbox->check();
```

---

## 適用範圍 (Applicability)

*   **當一些類別由於與多個其他類別緊密耦合而難以修改時。**
*   **當你不能在不同組件中複用某個類別，因為它依賴於很多其他類別時。**
*   **如果為了能在不同情境下複用一些基本行為，導致你不得不建立大量的元件子類別時。**

---

## 如何實現 (How to Implement)

1.  找到一組相互耦合、且如果能讓它們更獨立會更有利的類別（例如，為了方便維護或重用）。
2.  宣告中介者介面，並描述中介者和元件之間的通訊。
3.  實作具體中介者類別。該類別將從保存對其管理的元件的引用中受益。
4.  元件應該持有對中介者物件的引用。連結通常在元件的構造函數中建立，其中中介者物件作為參數傳遞。
5.  修改元件，使其在事件發生時通知中介者，而不是直接呼叫其他元件。

---

## 優缺點 (Pros and Cons)

| 優點 | 缺點 |
| :--- | :--- |
| ✓ **單一職責原則**。你可以將多個元件之間的交流抽取到同一位置。 | ✗ 中介者可能會演變成「上帝物件 (God Object)」。 |
| ✓ **開閉原則**。你可以在不修改實際元件的情況下新增中介者。 | |
| ✓ 你可以減輕元件之間的耦合情況。 | |
| ✓ 你可以更方便地複用各個元件。 | |

---

## 與其他模式的關係 (Relations with Other Patterns)

*   **責任鏈**、**命令**、**中介者**和**觀察者**用於處理請求發送者和接收者之間的不同連接方式。
*   **中介者**和**觀察者模式 (Observer)** 的區別往往很模糊。在中介者模式中，中介者物件封裝了多個物件之間的互動；而在觀察者模式中，目標物件僅僅是將通知發送給它的觀察者。
*   你可以使用**外觀模式 (Facade)** 來簡化對複雜子系統的存取，而**中介者**則是在子系統內部的物件之間建立通訊。

---

## 程式碼範例 (Code Examples)

### PHP 範例

#### 概念範例

```php
<?php

namespace RefactoringGuru\Mediator\Conceptual;

/**
 * 中介者 (Mediator) 介面宣告了一個由元件用來通知中介者各種事件的方法。
 * 中介者可以對這些事件做出反應，並將執行任務委派給其他元件。
 */
interface Mediator
{
    public function notify(object $sender, string $event): void;
}

/**
 * 具體中介者 (Concrete Mediators) 透過協調多個元件來實作協作行為。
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
        if ($event === "A") {
            echo "Mediator 對 A 做出反應並觸發以下操作：\n";
            $this->component2->doC();
        }

        if ($event === "D") {
            echo "Mediator 對 D 做出反應並觸發以下操作：\n";
            $this->component1->doB();
            $this->component2->doC();
        }
    }
}

/**
 * 基礎元件 (Base Component) 提供在中介者物件內部儲存中介者實例的基本功能。
 */
class BaseComponent
{
    protected $mediator;

    public function __construct(Mediator $mediator = null)
    {
        $this->mediator = $mediator;
    }

    public function setMediator(Mediator $mediator): void
    {
        $this->mediator = $mediator;
    }
}

/**
 * 具體元件 (Concrete Components) 實作各種功能。
 * 它們不依賴於其他元件，也不依賴於任何具體的中介者類別。
 */
class Component1 extends BaseComponent
{
    public function doA(): void
    {
        echo "Component 1 執行 A。\n";
        $this->mediator->notify($this, "A");
    }

    public function doB(): void
    {
        echo "Component 1 執行 B。\n";
        $this->mediator->notify($this, "B");
    }
}

class Component2 extends BaseComponent
{
    public function doC(): void
    {
        echo "Component 2 執行 C。\n";
        $this->mediator->notify($this, "C");
    }

    public function doD(): void
    {
        echo "Component 2 執行 D。\n";
        $this->mediator->notify($this, "D");
    }
}

/**
 * 用戶端程式碼。
 */
$c1 = new Component1();
$c2 = new Component2();
$mediator = new ConcreteMediator($c1, $c2);

echo "Client 觸發操作 A：\n";
$c1->doA();

echo "\n";
echo "Client 觸發操作 D：\n";
$c2->doD();
```

#### Output.txt: 執行結果

```text
Client 觸發操作 A：
Component 1 執行 A。
Mediator 對 A 做出反應並觸發以下操作：
Component 2 執行 C。

Client 觸發操作 D：
Component 2 執行 D。
Mediator 對 D 做出反應並觸發以下操作：
Component 1 執行 B。
Component 2 執行 C。
```

#### 實戰範例

此範例展示了如何使用中介者模式來管理複雜表單中各個元件（如選單、輸入框與提交按鈕）之間的交互邏輯。

```php
<?php

namespace RefactoringGuru\Mediator\RealWorld;

/**
 * 中介者介面。
 */
interface Mediator
{
    public function notify(object $sender, string $event): void;
}

/**
 * 具體中介者：登入表單。
 */
class AuthenticationMediator implements Mediator
{
    private $userType;
    private $submitButton;

    public function __construct(Select $userType, Button $submitButton)
    {
        $this->userType = $userType;
        $this->userType->setMediator($this);
        $this->submitButton = $submitButton;
        $this->submitButton->setMediator($this);
    }

    public function notify(object $sender, string $event): void
    {
        if ($sender === $this->userType && $event === "change") {
            echo "Mediator: 使用者類型改為 " . $this->userType->getValue() . "，更新提交按鈕文字。\n";
            $this->submitButton->setText($this->userType->getValue() === "admin" ? "管理員登入" : "一般登入");
        }
    }
}

/**
 * 元件基底類別。
 */
abstract class Component
{
    protected $mediator;
    public function setMediator(Mediator $mediator) { $this->mediator = $mediator; }
}

/**
 * 具體元件：下拉選單。
 */
class Select extends Component
{
    private $value;
    public function setValue($value) { $this->value = $value; $this->mediator->notify($this, "change"); }
    public function getValue() { return $this->value; }
}

/**
 * 具體元件：按鈕。
 */
class Button extends Component
{
    private $text;
    public function setText($text) { $this->text = $text; echo "Button: 文字已變更為「$text」。\n"; }
}

/**
 * 測試。
 */
$userType = new Select();
$submit = new Button();
$mediator = new AuthenticationMediator($userType, $submit);

echo "使用者選擇了 admin：\n";
$userType->setValue("admin");

echo "\n使用者選擇了 user：\n";
$userType->setValue("user");
```

#### Output.txt: 執行結果

```text
使用者選擇了 admin：
Mediator: 使用者類型改為 admin，更新提交按鈕文字。
Button: 文字已變更為「管理員登入」。

使用者選擇了 user：
Mediator: 使用者類型改為 user，更新提交按鈕文字。
Button: 文字已變更為「一般登入」。
```

### Python 範例

#### 概念範例

```python
from __future__ import annotations
from abc import ABC


class Mediator(ABC):
    """
    中介者 (Mediator) 介面。
    """

    def notify(self, sender: object, event: str) -> None:
        pass


class ConcreteMediator(Mediator):
    """
    具體中介者 (Concrete Mediators)。
    """

    def __init__(self, component1: Component1, component2: Component2) -> None:
        self._component1 = component1
        self._component1.mediator = self
        self._component2 = component2
        self._component2.mediator = self

    def notify(self, sender: object, event: str) -> None:
        if event == "A":
            print("Mediator 對 A 做出反應並觸發以下操作：")
            self._component2.do_c()

        if event == "D":
            print("Mediator 對 D 做出反應並觸發以下操作：")
            self._component1.do_b()
            self._component2.do_c()


class BaseComponent:
    """
    基礎元件 (Base Component)。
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
        print("Component 1 執行 A。")
        self.mediator.notify(self, "A")

    def do_b(self) -> None:
        print("Component 1 執行 B。")
        self.mediator.notify(self, "B")


class Component2(BaseComponent):
    def do_c(self) -> None:
        print("Component 2 執行 C。")
        self.mediator.notify(self, "C")

    def do_d(self) -> None:
        print("Component 2 執行 D。")
        self.mediator.notify(self, "D")


if __name__ == "__main__":
    c1 = Component1()
    c2 = Component2()
    mediator = ConcreteMediator(c1, c2)

    print("Client 觸發操作 A：")
    c1.do_a()

    print("\n")

    print("Client 觸發操作 D：")
    c2.do_d()
```

#### Output.txt: 執行結果

```text
Client 觸發操作 A：
Component 1 執行 A。
Mediator 對 A 做出反應並觸發以下操作：
Component 2 執行 C。

Client 觸發操作 D：
Component 2 執行 D。
Mediator 對 D 做出反應並觸發以下操作：
Component 1 執行 B。
Component 2 執行 C。
```
