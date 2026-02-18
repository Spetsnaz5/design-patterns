# 觀察者模式 (Observer)

![觀察者模式](https://refactoring.guru/images/patterns/content/observer/observer-2x.png)

## 意圖 (Intent)

**觀察者**是一種行為設計模式，允許你定義一種訂閱機制，可在物件事件發生時通知多個「觀察」該物件的其他物件。

---

## 問題 (Problem)

假設你有 `顧客` 和 `商店` 兩種類型的物件。顧客對某個特定品牌的新產品感興趣，該產品很快就會在商店上架。

顧客可以每天去商店查看產品是否到貨。但如果產品還沒到，這就是浪費時間。另一方面，商店可以每次到貨時都向所有顧客發送郵件。但這會騷擾到對該產品不感興趣的顧客。

我們需要一種方式，讓商店（發布者）僅在感興趣的顧客（觀察者）需要的時通知他們。

![問題示意圖](https://refactoring.guru/images/patterns/diagrams/observer/example.png)

---

## 解決方案 (Solution)

觀察者模式建議為發布者類別添加訂閱機制。讓個別物件能訂閱或取消訂閱來自發布者的事件通知。

該機制的核心是：
1.  發布者維護一個觀察者清單。
2.  提供公有方法讓觀察者加入或離開清單。
3.  當發布者發生重要事件時，遍歷清單並呼叫觀察者的通知方法。

觀察者介面通常僅宣告一個 `update` 方法，該方法可包含多個參數，讓發布者在更新時傳遞具體細節。

---

## 結構 (Structure)

![結構圖](https://refactoring.guru/images/patterns/diagrams/observer/structure.png)

1.  **發布者 (Publisher / Subject)**：會向其他物件發送感興趣的事件。
2.  **訂閱機制**：發布者包含一組訂閱者物件，並提供新增或刪除訂閱者的方法。
3.  **訂閱者介面 (Subscriber / Observer)**：宣告了通知介面。在絕大多數情況下，它僅包含一個 `update` 方法。
4.  **具體訂閱者 (Concrete Subscribers)**：實作訂閱者介面，以執行對發布者發出的通知的反應。
5.  **用戶端 (Client)**：分別建立發布者和訂閱者物件，然後為訂閱者註冊發布者更新。

---

## 虛擬碼 (Pseudocode)

此範例展示了如何使用觀察者模式，讓文字編輯器在檔案發生變更時通知其他物件（如日誌記錄器、郵件通知器）。

```php
<?php

/**
 * 發布者：基礎事件管理。
 */
class EventManager
{
    private $listeners = [];

    public function subscribe(string $eventType, \SplObserver $listener): void
    {
        $this->listeners[$eventType][] = $listener;
    }

    public function unsubscribe(string $eventType, \SplObserver $listener): void
    {
        // 移除邏輯...
    }

    public function notify(string $eventType, $data): void
    {
        foreach ($this->listeners[$eventType] as $listener) {
            $listener->update($this, $data);
        }
    }
}

/**
 * 具體發布者：文字編輯器。
 */
class Editor
{
    public $events;
    private $file;

    public function __construct() { $this->events = new EventManager(); }

    public function openFile(string $path): void
    {
        $this->file = $path;
        $this->events->notify("open", $this->file);
    }

    public function saveFile(): void
    {
        $this->events->notify("save", $this->file);
    }
}

/**
 * 訂閱者介面在 PHP 中通常使用內置的 SplObserver。
 */
class LoggingListener implements \SplObserver
{
    public function update(\SplSubject $subject, $data = null): void
    {
        echo "日誌：有人對檔案 $data 執行了操作。
";
    }
}

class EmailAlertListener implements \SplObserver
{
    private $email;
    public function __construct(string $email) { $this->email = $email; }

    public function update(\SplSubject $subject, $data = null): void
    {
        echo "郵件至 $this->email：檔案 $data 已變更。
";
    }
}
```

---

## 適用範圍 (Applicability)

*   **當一個物件狀態的改變需要改變其他物件，且實際物件集合是未知或動態變化時。**
*   **當應用程式中的一些物件必須觀察其他物件，但僅需在有限時間內或特定情況下進行觀察時。**

---

## 優缺點 (Pros and Cons)

| 優點 | 缺點 |
| :--- | :--- |
| ✓ **開閉原則**。你可以在不修改發布者程式碼的情況下新增訂閱者。 | ✗ 訂閱者的通知順序通常是隨機的。 |
| ✓ 你可以在運行時建立物件之間的聯繫。 | |

---

## 與其他模式的關係 (Relations with Other Patterns)

*   **責任鏈**、**命令**、**中介者**和**觀察者**用於處理請求發送者和接收者之間的不同連接方式。
*   **中介者**和**觀察者**的區別往往很模糊。在中介者模式中，中介者物件封裝了多個物件之間的互動；而在觀察者模式中，發布者僅僅是將通知發送給它的觀察者。
*   **觀察者模式**通常與**中介者模式**結合使用。在此情況下，中介者物件充當發布者，而其他元件則是訂閱者。
