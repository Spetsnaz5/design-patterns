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

此範例展示了如何使用中介者模式來協調 UI 元件（如按鈕、文字方塊）之間的互動。

```php
<?php

/**
 * 中介者介面。
 */
interface Mediator
{
    public function notify(object $sender, string $event): void;
}

/**
 * 具體中介者。
 */
class AuthenticationDialog implements Mediator
{
    private $title, $loginOrRegisterChkbx, $loginUsername, $loginPassword, $okBtn;

    public function __construct()
    {
        // 初始化所有元件，並將當前對話方塊作為中介者傳遞給它們。
    }

    /**
     * 當組件發生某些事件時，它會通知中介者。
     * 中介者根據事件決定如何操作其他元件。
     */
    public function notify(object $sender, string $event): void
    {
        if ($sender === $this->loginOrRegisterChkbx && $event === "check") {
            if ($this->loginOrRegisterChkbx->checked) {
                $this->title = "註冊";
                // 顯示註冊相關欄位...
            } else {
                $this->title = "登入";
                // 顯示登入相關欄位...
            }
        }

        if ($sender === $this->okBtn && $event === "click") {
            if ($this->loginOrRegisterChkbx->checked) {
                // 執行註冊邏輯...
            } else {
                // 執行登入邏輯...
            }
        }
    }
}

/**
 * 基礎元件。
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
 * 具體元件：按鈕。
 */
class Button extends BaseComponent
{
    public function click(): void
    {
        $this->mediator->notify($this, "click");
    }
}

/**
 * 具體元件：複選框。
 */
class Checkbox extends BaseComponent
{
    public $checked = false;

    public function check(): void
    {
        $this->checked = !$this->checked;
        $this->mediator->notify($this, "check");
    }
}
```

---

## 適用範圍 (Applicability)

*   **當一些類別由於與多個其他類別緊密耦合而難以修改時。**
*   **當你不能在不同組件中複用某個類別，因為它依賴於很多其他類別時。**
*   **如果為了能在不同情境下複用一些基本行為，導致你不得不建立大量的元件子類別時。**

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
