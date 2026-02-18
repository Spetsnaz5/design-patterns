# 責任鏈模式 (Chain of Responsibility)

![責任鏈模式](https://refactoring.guru/images/patterns/content/chain-of-responsibility/chain-of-responsibility-2x.png)

## 意圖 (Intent)

**責任鏈**是一種行為設計模式，允許你將請求沿著處理者鏈進行發送。收到請求後，每個處理者均可對請求進行處理，或將其傳遞給鏈上的下個處理者。

---

## 問題 (Problem)

假設你正在開發一個線上訂餐系統。你希望對進入系統的請求執行一系列檢查：
1.  **身分驗證**：確保使用者已登入。
2.  **權限檢查**：確保使用者有權下單。
3.  **數據驗證**：確保請求包含有效的餐點資訊。

如果將所有檢查邏輯都寫在一個龐大的類別中，程式碼會變得難以維護。而且，如果你以後想在檢查流程中加入「快取」或「垃圾郵件過濾」，你必須修改整個類別。

---

## 解決方案 (Solution)

責任鏈模式建議將每個檢查步驟轉換為獨立的類別，稱為**處理者 (Handler)**。

處理者可以決定是否處理該請求，或將其傳遞給鏈中的下一個處理者。請求會沿著鏈條傳遞，直到某個處理者決定處理它，或者鏈條結束。

關鍵點在於，處理者可以決定**停止**傳遞請求。例如，如果身分驗證失敗，處理者可以直接返回錯誤，而不再執行後續的權限和數據驗證。

---

## 結構 (Structure)

![結構圖](https://refactoring.guru/images/patterns/diagrams/chain-of-responsibility/structure.png)

1.  **處理者 (Handler)**：宣告了所有具體處理者的通用介面。該介面通常僅包含一個處理請求的方法，以及一個設定下一個處理者的方法。
2.  **基礎處理者 (Base Handler)**：是一個選用的類別，你可以將所有處理者共有的模板程式碼（如儲存下一個處理者的引用）放在其中。
3.  **具體處理者 (Concrete Handlers)**：包含處理請求的實際程式碼。
4.  **用戶端 (Client)**：可根據應用程式邏輯一次性組裝鏈條，也可以隨時動態地改變鏈條。

---

## 虛擬碼 (Pseudocode)

此範例展示了如何使用責任鏈模式來處理不同類型的食物請求。

```php
<?php

/**
 * 處理者介面。
 */
interface Handler
{
    public function setNext(Handler $handler): Handler;
    public function handle(string $request): ?string;
}

/**
 * 基礎處理者類別。
 */
abstract class AbstractHandler implements Handler
{
    private $nextHandler;

    public function setNext(Handler $handler): Handler
    {
        $this->nextHandler = $handler;
        return $handler;
    }

    public function handle(string $request): ?string
    {
        if ($this->nextHandler) {
            return $this->nextHandler->handle($request);
        }
        return null;
    }
}

/**
 * 具體處理者 A：猴子。
 */
class MonkeyHandler extends AbstractHandler
{
    public function handle(string $request): ?string
    {
        if ($request === "Banana") {
            return "猴子：我要吃 " . $request . "。
";
        }
        return parent::handle($request);
    }
}

/**
 * 具體處理者 B：松鼠。
 */
class SquirrelHandler extends AbstractHandler
{
    public function handle(string $request): ?string
    {
        if ($request === "Nut") {
            return "松鼠：我要吃 " . $request . "。
";
        }
        return parent::handle($request);
    }
}

/**
 * 具體處理者 C：狗。
 */
class DogHandler extends AbstractHandler
{
    public function handle(string $request): ?string
    {
        if ($request === "MeatBall") {
            return "小狗：我要吃 " . $request . "。
";
        }
        return parent::handle($request);
    }
}

/**
 * 用戶端程式碼。
 */
$monkey = new MonkeyHandler();
$squirrel = new SquirrelHandler();
$dog = new DogHandler();

// 組裝責任鏈
$monkey->setNext($squirrel)->setNext($dog);

// 發送請求
foreach (["Nut", "Banana", "MeatBall", "Coffee"] as $food) {
    echo "誰想吃 " . $food . "？
";
    $result = $monkey->handle($food);
    if ($result) {
        echo "  " . $result;
    } else {
        echo "  " . $food . " 沒人要吃。
";
    }
}
```

---

## 適用範圍 (Applicability)

*   **當程式需要使用不同方式處理不同種類請求，而且請求類型和順序預先未知時。**
*   **當必須按特定順序執行多個處理者時。**
*   **如果處理者列表及其順序必須在執行時動態更改。**

---

## 優缺點 (Pros and Cons)

| 優點 | 缺點 |
| :--- | :--- |
| ✓ 你可以控制請求處理的順序。 | ✗ 部分請求可能未被處理。 |
| ✓ **單一職責原則**。解耦了發起操作和執行操作的類別。 | |
| ✓ **開閉原則**。你可以在不修改現有程式碼的情況下新增處理者。 | |

---

## 與其他模式的關係 (Relations with Other Patterns)

*   **責任鏈**通常與**組合模式 (Composite)** 結合使用。在這種情況下，葉元件接收到請求後，可能會將其沿著包含它的容器鏈一直傳遞到樹的根部。
*   **責任鏈**、**命令模式 (Command)**、**中介者模式 (Mediator)** 和**觀察者模式 (Observer)** 用於處理請求發送者和接收者之間的不同連接方式。
*   **責任鏈**的管理者可以獨立執行操作，而**裝飾模式 (Decorator)** 則是在基礎行為上疊加行為。
