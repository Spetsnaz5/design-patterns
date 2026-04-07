# 觀察者模式 (Observer)

![觀察者模式](https://refactoring.guru/images/patterns/content/observer/observer-2x.png)

## 意圖 (Intent)

**觀察者**是一種行為設計模式，允許你定義一種訂閱機制，可在物件事件發生時通知多個「觀察」該物件的其他物件。

---

## 問題 (Problem)

假設你有 `顧客` 和 `商店` 兩種類型的物件。顧客對某個特定品牌的新產品感興趣，該產品很快就會在商店上架。

顧客可以每天去商店查看產品是否到貨。但如果產品還沒到，這就是浪費時間。另一方面，商店可以每次到貨時都向所有顧客發送郵件。但這會騷擾到對該產品不感興趣的顧客。

我們需要一種方式，讓商店（發布者）僅在感興趣的顧客（觀察者）需要的時通知他們。

![問題示意圖](https://refactoring.guru/images/patterns/content/observer/observer-comic-1-en-1.5x.png)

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

在本範例中，**觀察者**模式讓文字編輯器物件可以將發生的事件通知給多個感興趣的訂閱者物件。

![觀察者模式虛擬碼範例](https://refactoring.guru/images/patterns/diagrams/observer/example.png)

當檔案發生變更時，編輯器會發送一個「保存」事件。訂閱了該事件的 `LoggingListener` 會將事件紀錄到日誌中，而 `EmailAlertListener` 則會發送電子郵件通知管理員。你可以隨時動態地添加或刪除訂閱者，而無需修改編輯器的程式碼。

```php
<?php

// 基礎發布者類別包含訂閱管理程式碼和通知方法。
class EventManager
{
    private array $listeners = [];

    public function subscribe(string $eventType, EventListener $listener): void
    {
        $this->listeners[$eventType][] = $listener;
    }

    public function unsubscribe(string $eventType, EventListener $listener): void
    {
        $this->listeners[$eventType] = array_filter(
            $this->listeners[$eventType] ?? [],
            fn($l) => $l !== $listener
        );
    }

    public function notify(string $eventType, string $data): void
    {
        foreach ($this->listeners[$eventType] ?? [] as $listener) {
            $listener->update($data);
        }
    }
}

// 具體發布者包含一些訂閱者感興趣的真實業務邏輯。
// 我們可以從基礎發布者派生此類別，但在實際情況中並不總是可行，
// 因為具體發布者可能已經是某個子類別。
// 在這種情況下，你可以通過組合來補充訂閱邏輯，就像我們在這裡做的那樣。
class Editor
{
    public EventManager $events;
    private File $file;

    public function __construct()
    {
        $this->events = new EventManager();
    }

    // 業務邏輯方法可以通知訂閱者有關更改的資訊。
    public function openFile(string $path): void
    {
        $this->file = new File($path);
        $this->events->notify("open", $this->file->name);
    }

    public function saveFile(): void
    {
        $this->file->write();
        $this->events->notify("save", $this->file->name);
    }

    // ...
}

// 以下是訂閱者介面。如果你的程式語言支援函數型別，
// 可以用一組函數替換整個訂閱者層次結構。
interface EventListener
{
    public function update(string $filename): void;
}

// 具體訂閱者對其所附屬發布者發出的更新做出反應。
class LoggingListener implements EventListener
{
    private File $log;
    private string $message;

    public function __construct(string $logFilename, string $message)
    {
        $this->log = new File($logFilename);
        $this->message = $message;
    }

    public function update(string $filename): void
    {
        $this->log->write(str_replace('%s', $filename, $this->message));
    }
}

class EmailAlertsListener implements EventListener
{
    private string $email;
    private string $message;

    public function __construct(string $email, string $message)
    {
        $this->email = $email;
        $this->message = $message;
    }

    public function update(string $filename): void
    {
        system_email($this->email, str_replace('%s', $filename, $this->message));
    }
}

// 應用程式可以在執行時設定發布者和訂閱者。
class Application
{
    public function config(): void
    {
        $editor = new Editor();

        $logger = new LoggingListener(
            "/path/to/log.txt",
            "Someone has opened the file: %s"
        );
        $editor->events->subscribe("open", $logger);

        $emailAlerts = new EmailAlertsListener(
            "admin@example.com",
            "Someone has changed the file: %s"
        );
        $editor->events->subscribe("save", $emailAlerts);
    }
}

// 使用範例
$app = new Application();
$app->config();
```

---

## 適用範圍 (Applicability)

*   **當一個物件狀態的改變需要改變其他物件，且實際物件集合是未知或動態變化時。**
*   **當應用程式中的一些物件必須觀察其他物件，但僅需在有限時間內或特定情況下進行觀察時。**

---

## 如何實現 (How to Implement)

1.  查看業務邏輯，將其拆分為兩個部分：獨立於其他代碼的核心功能將作為發布者；其他部分將轉化為一組觀察者類別。
2.  宣告訂閱者介面。該介面至少應包含一個 `update` 方法。
3.  宣告發布者介面，並定義新增訂閱者和刪除訂閱者的方法。
4.  決定在何處儲存實際的訂閱列表。
5.  建立具體發布者類別。
6.  在具體觀察者類別中實作更新通知方法。
7.  客戶端建立所有的發布者和觀察者，並將觀察者註冊到發布者的更新中。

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

---

## 程式碼範例 (Code Examples)

### PHP 範例

#### 概念範例

```php
<?php

namespace RefactoringGuru\Observer\Conceptual;

/**
 * 發布者介面：定義訂閱管理與通知的標準方法。
 * （PHP 8.4 起 SplSubject 已棄用，改用自定義介面）
 */
interface SubjectInterface
{
    public function attach(ObserverInterface $observer): void;
    public function detach(ObserverInterface $observer): void;
    public function notify(): void;
}

/**
 * 觀察者介面：定義接收通知的標準方法。
 * （PHP 8.4 起 SplObserver 已棄用，改用自定義介面）
 */
interface ObserverInterface
{
    public function update(SubjectInterface $subject): void;
}

/**
 * 具體發布者實作。
 */
class Subject implements SubjectInterface
{
    /**
     * @var int 為簡便起見，發布者的狀態（對所有觀察者都很重要）儲存在此變數中。
     */
    public $state;

    /**
     * @var ObserverInterface[] 儲存所有訂閱者列表。
     */
    private array $observers = [];

    /**
     * 管理訂閱的方法。
     */
    public function attach(ObserverInterface $observer): void
    {
        echo "Subject: 已附加一個觀察者。\n";
        $this->observers[spl_object_id($observer)] = $observer;
    }

    public function detach(ObserverInterface $observer): void
    {
        unset($this->observers[spl_object_id($observer)]);
        echo "Subject: 已卸載一個觀察者。\n";
    }

    /**
     * 向每個訂閱者發送更新。
     */
    public function notify(): void
    {
        echo "Subject: 正在通知觀察者...\n";
        foreach ($this->observers as $observer) {
            $observer->update($this);
        }
    }

    /**
     * 通常，發布者的業務邏輯會觸發通知方法。
     */
    public function someBusinessLogic(): void
    {
        echo "\nSubject: 我正在做重要的事情。\n";
        $this->state = rand(0, 10);

        echo "Subject: 我的狀態剛剛更改為：{$this->state}\n";
        $this->notify();
    }
}

/**
 * 具體觀察者 (Concrete Observers) 對發布者發送的更新做出反應。
 */
class ConcreteObserverA implements ObserverInterface
{
    public function update(SubjectInterface $subject): void
    {
        if ($subject->state < 3) {
            echo "ConcreteObserverA: 對事件做出了反應。\n";
        }
    }
}

class ConcreteObserverB implements ObserverInterface
{
    public function update(SubjectInterface $subject): void
    {
        if ($subject->state == 0 || $subject->state >= 2) {
            echo "ConcreteObserverB: 對事件做出了反應。\n";
        }
    }
}

/**
 * 用戶端程式碼。
 */
$subject = new Subject();

$o1 = new ConcreteObserverA();
$subject->attach($o1);

$o2 = new ConcreteObserverB();
$subject->attach($o2);

$subject->someBusinessLogic();
$subject->someBusinessLogic();

$subject->detach($o2);

$subject->someBusinessLogic();
```

#### Output.txt: 執行結果

```text
Subject: 已附加一個觀察者。
Subject: 已附加一個觀察者。

Subject: 我正在做重要的事情。
Subject: 我的狀態剛剛更改為：...
Subject: 正在通知觀察者...
ConcreteObserverB: 對事件做出了反應。

Subject: 我正在做重要的事情。
Subject: 我的狀態剛剛更改為：...
Subject: 正在通知觀察者...
ConcreteObserverA: 對事件做出了反應。
ConcreteObserverB: 對事件做出了反應。

Subject: 已卸載一個觀察者。

Subject: 我正在做重要的事情。
Subject: 我的狀態剛剛更改為：...
Subject: 正在通知觀察者...
```

#### 實戰範例

此範例展示了如何使用觀察者模式來實作一個事件管理系統，當用戶註冊時，會自動觸發發送歡迎郵件與記錄日誌的動作。

```php
<?php

namespace RefactoringGuru\Observer\RealWorld;

/**
 * 發布者介面（取代 PHP 8.4 已棄用的 \SplSubject）
 */
interface SubjectInterface
{
    public function attach(ObserverInterface $observer): void;
    public function detach(ObserverInterface $observer): void;
    public function notify(): void;
}

/**
 * 觀察者介面（取代 PHP 8.4 已棄用的 \SplObserver）
 */
interface ObserverInterface
{
    public function update(SubjectInterface $subject): void;
}

/**
 * 具體發布者：用戶庫。
 */
class UserRepository implements SubjectInterface
{
    /** @var ObserverInterface[] */
    private array $observers = [];
    private array $users = [];

    public function attach(ObserverInterface $observer): void { $this->observers[spl_object_id($observer)] = $observer; }
    public function detach(ObserverInterface $observer): void { unset($this->observers[spl_object_id($observer)]); }

    public function notify(): void
    {
        foreach ($this->observers as $observer) {
            $observer->update($this);
        }
    }

    public function createUser(string $email): void
    {
        $this->users[] = $email;
        echo "UserRepository: 已建立用戶 {$email}。\n";
        $this->notify();
    }
}

/**
 * 具體觀察者 A：發送郵件。
 */
class WelcomeEmailObserver implements ObserverInterface
{
    public function update(SubjectInterface $subject): void
    {
        echo "WelcomeEmailObserver: 已發送歡迎郵件。\n";
    }
}

/**
 * 具體觀察者 B：記錄日誌。
 */
class LoggerObserver implements ObserverInterface
{
    public function update(SubjectInterface $subject): void
    {
        echo "LoggerObserver: 已記錄用戶建立日誌。\n";
    }
}

/**
 * 測試。
 */
$repository = new UserRepository();
$repository->attach(new WelcomeEmailObserver());
$repository->attach(new LoggerObserver());

$repository->createUser("newuser@example.com");
```

#### Output.txt: 執行結果

```text
UserRepository: 已建立用戶 newuser@example.com。
WelcomeEmailObserver: 已發送歡迎郵件。
LoggerObserver: 已記錄用戶建立日誌。
```

### Python 範例

#### 概念範例

```python
from __future__ import annotations
from abc import ABC, abstractmethod
from random import randrange
from typing import List


class Subject(ABC):
    """
    發布者 (Subject) 介面。
    """

    @abstractmethod
    def attach(self, observer: Observer) -> None:
        pass

    @abstractmethod
    def detach(self, observer: Observer) -> None:
        pass

    @abstractmethod
    def notify(self) -> None:
        pass


class ConcreteSubject(Subject):
    """
    發布者實作。
    """

    _state: int = None
    _observers: List[Observer] = []

    def attach(self, observer: Observer) -> None:
        print("Subject: 已附加一個觀察者。")
        self._observers.append(observer)

    def detach(self, observer: Observer) -> None:
        self._observers.remove(observer)

    def notify(self) -> None:
        print("Subject: 正在通知觀察者...")
        for observer in self._observers:
            observer.update(self)

    def some_business_logic(self) -> None:
        print("\nSubject: 我正在做重要的事情。")
        self._state = randrange(0, 10)

        print(f"Subject: 我的狀態剛剛更改為：{self._state}")
        self.notify()


class Observer(ABC):
    """
    觀察者 (Observer) 介面。
    """

    @abstractmethod
    def update(self, subject: Subject) -> None:
        pass


class ConcreteObserverA(Observer):
    def update(self, subject: Subject) -> None:
        if subject._state < 3:
            print("ConcreteObserverA: 對事件做出了反應。")


class ConcreteObserverB(Observer):
    def update(self, subject: Subject) -> None:
        if subject._state == 0 or subject._state >= 2:
            print("ConcreteObserverB: 對事件做出了反應。")


if __name__ == "__main__":
    subject = ConcreteSubject()

    observer_a = ConcreteObserverA()
    subject.attach(observer_a)

    observer_b = ConcreteObserverB()
    subject.attach(observer_b)

    subject.some_business_logic()
    subject.some_business_logic()

    subject.detach(observer_a)

    subject.some_business_logic()
```

#### Output.txt: 執行結果

```text
Subject: 已附加一個觀察者。
Subject: 已附加一個觀察者。

Subject: 我正在做重要的事情。
Subject: 我的狀態剛剛更改為：...
Subject: 正在通知觀察者...
ConcreteObserverB: 對事件做出了反應。

Subject: 我正在做重要的事情。
Subject: 我的狀態剛剛更改為：...
Subject: 正在通知觀察者...
ConcreteObserverA: 對事件做出了反應。
ConcreteObserverB: 對事件做出了反應。

Subject: 我正在做重要的事情。
Subject: 我的狀態剛剛更改為：...
Subject: 正在通知觀察者...
```
