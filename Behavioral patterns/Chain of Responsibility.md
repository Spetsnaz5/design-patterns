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

在此範例中，**責任鏈**模式負責為活動中的 GUI 元件顯示上下文輔助資訊。

![責任鏈虛擬碼範例](https://refactoring.guru/images/patterns/diagrams/chain-of-responsibility/example-en.png)

GUI 通常按物件樹結構進行組織。例如，包含按鈕的面板位於應用程式視窗的內部。如果你的滑鼠停留在按鈕上並按下 `F1` 鍵，該按鈕就會處理該請求並顯示輔助資訊。如果按鈕沒有輔助資訊，請求就會傳遞給面板，以此類推，直到找到能夠處理請求的元件或到達視窗物件為止。

```php
<?php

/**
 * 處理者介面：宣告顯示上下文幫助的方法。
 */
interface ComponentWithContextualHelp
{
    public function showHelp(): void;
}

/**
 * 簡單元件的基底類別。
 */
abstract class Component implements ComponentWithContextualHelp
{
    protected $tooltipText;
    public $container; // 容器作為責任鏈中的「下一個」處理者。

    public function __construct(?string $tooltipText = null)
    {
        $this->tooltipText = $tooltipText;
    }

    public function showHelp(): void
    {
        if ($this->tooltipText !== null) {
            // 顯示元件的提示文字。
            echo "顯示提示：{$this->tooltipText}\n";
        } else {
            // 若無提示，將請求往上傳遞給容器。
            $this->container->showHelp();
        }
    }
}

/**
 * 容器可以包含簡單元件和其他容器作為子項目。
 * 責任鏈關係在此建立：子項目的容器設為自身。
 */
abstract class Container extends Component
{
    protected $children = [];

    public function add(Component $child): void
    {
        $this->children[] = $child;
        $child->container = $this;
    }
}

/**
 * 簡單元件（按鈕）：使用預設的幫助實作，
 * 若有提示文字則顯示，否則往上傳遞給容器。
 */
class Button extends Component
{
    private $text;

    public function __construct(string $text, ?string $tooltipText = null)
    {
        parent::__construct($tooltipText);
        $this->text = $text;
    }
}

/**
 * 容器（面板）：可覆寫預設實作，顯示模態幫助視窗。
 */
class Panel extends Container
{
    private $modalHelpText;

    public function __construct(?string $modalHelpText = null)
    {
        parent::__construct();
        $this->modalHelpText = $modalHelpText;
    }

    public function showHelp(): void
    {
        if ($this->modalHelpText !== null) {
            // 顯示模態視窗幫助訊息。
            echo "顯示模態視窗幫助：{$this->modalHelpText}\n";
        } else {
            parent::showHelp();
        }
    }
}

/**
 * 容器（對話方塊）：可覆寫預設實作，開啟 Wiki 說明頁面。
 */
class Dialog extends Container
{
    private $wikiPageURL;

    public function __construct(string $title, ?string $wikiPageURL = null)
    {
        parent::__construct();
        $this->wikiPageURL = $wikiPageURL;
    }

    public function showHelp(): void
    {
        if ($this->wikiPageURL !== null) {
            // 開啟 Wiki 說明頁面。
            echo "開啟 Wiki 說明頁面：{$this->wikiPageURL}\n";
        } else {
            parent::showHelp();
        }
    }
}

/**
 * 用戶端程式碼：組裝 GUI 元件樹，並模擬按下 F1 時的行為。
 */
$dialog = new Dialog("預算報告", "https://example.com/wiki/BudgetReport");
$panel = new Panel("此面板包含預算報告設定，請依需求填寫。");
$okButton = new Button("確定", "點擊以確認並儲存操作。");
$cancelButton = new Button("取消"); // 無提示文字，會往上傳遞

$panel->add($okButton);
$panel->add($cancelButton);
$dialog->add($panel);

// 模擬使用者對各元件按下 F1
echo "按下 F1 於『確定』按鈕（有提示文字）：\n";
$okButton->showHelp();

echo "\n按下 F1 於『取消』按鈕（無提示，傳遞給面板）：\n";
$cancelButton->showHelp();
```

---

## 適用範圍 (Applicability)

*   **當程式需要使用不同方式處理不同種類請求，而且請求類型和順序預先未知時。**
*   **當必須按特定順序執行多個處理者時。**
*   **如果處理者列表及其順序必須在執行時動態更改。**

---

## 如何實現 (How to Implement)

1.  宣告處理者介面，並在其中定義處理請求的方法。
2.  考慮在基礎處理者類別中實作「將請求傳遞給下一個處理者」的重複程式碼。該類別應有一個成員變數用於儲存對鏈中下一個處理者的引用。
3.  依次建立具體處理者子類別並實作其處理方法。每個處理者在接收到請求後都應做出兩個決定：
    *   是否處理該請求。
    *   是否將請求沿著鏈條傳遞。
4.  客戶端可以自行組裝鏈，也可以從其他物件處獲取預先組裝好的鏈。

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

---

## 程式碼範例 (Code Examples)

### PHP 範例

#### 概念範例

```php
<?php

namespace RefactoringGuru\ChainOfResponsibility\Conceptual;

/**
 * 處理者介面 (Handler Interface) 宣告了一個用於建立處理者鏈的方法。
 * 它還宣告了一個執行請求的方法。
 */
interface Handler
{
    public function setNext(Handler $handler): Handler;

    public function handle(string $request): ?string;
}

/**
 * 預設處理行為可以在基礎處理者類別 (Base Handler) 中實作。
 */
abstract class AbstractHandler implements Handler
{
    /**
     * @var Handler
     */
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
 * 具體處理者 (Concrete Handlers) 處理它們負責的請求。
 */
class MonkeyHandler extends AbstractHandler
{
    public function handle(string $request): ?string
    {
        if ($request === "Banana") {
            return "Monkey: 我要吃 " . $request . "。\n";
        } else {
            return parent::handle($request);
        }
    }
}

class SquirrelHandler extends AbstractHandler
{
    public function handle(string $request): ?string
    {
        if ($request === "Nut") {
            return "Squirrel: 我要吃 " . $request . "。\n";
        } else {
            return parent::handle($request);
        }
    }
}

class DogHandler extends AbstractHandler
{
    public function handle(string $request): ?string
    {
        if ($request === "MeatBall") {
            return "Dog: 我要吃 " . $request . "。\n";
        } else {
            return parent::handle($request);
        }
    }
}

/**
 * 用戶端程式碼通常用於處理單個處理者。在大多數情況下，
 * 它甚至不知道處理者是一個鏈。
 */
function clientCode(Handler $handler)
{
    foreach (["Nut", "Banana", "Cup of coffee"] as $food) {
        echo "Client: 誰想吃 " . $food . "？\n";
        $result = $handler->handle($food);
        if ($result) {
            echo "  " . $result;
        } else {
            echo "  " . $food . " 沒人要吃。\n";
        }
    }
}

/**
 * 用戶端可以組裝鏈。
 */
$monkey = new MonkeyHandler();
$squirrel = new SquirrelHandler();
$dog = new DogHandler();

$monkey->setNext($squirrel)->setNext($dog);

/**
 * 用戶端應能將請求發送給鏈中的任何處理者，而不僅僅是第一個。
 */
echo "Chain: Monkey > Squirrel > Dog\n\n";
clientCode($monkey);
echo "\n";

echo "Subchain: Squirrel > Dog\n\n";
clientCode($squirrel);
```

#### Output.txt: 執行結果

```text
Chain: Monkey > Squirrel > Dog

Client: 誰想吃 Nut？
  Squirrel: 我要吃 Nut。
Client: 誰想吃 Banana？
  Monkey: 我要吃 Banana。
Client: 誰想吃 Cup of coffee？
  Cup of coffee 沒人要吃。

Subchain: Squirrel > Dog

Client: 誰想吃 Nut？
  Squirrel: 我要吃 Nut。
Client: 誰想吃 Banana？
  Banana 沒人要吃。
Client: 誰想吃 Cup of coffee？
  Cup of coffee 沒人要吃。
```

#### 實戰範例

此範例展示了如何使用責任鏈模式來實作一系列的 HTTP 請求過濾器（中介軟體），例如驗證、記錄日誌與快取。

```php
<?php

namespace RefactoringGuru\ChainOfResponsibility\RealWorld;

/**
 * 基礎處理者：中介軟體。
 */
abstract class Middleware
{
    private $next;

    public function linkWith(Middleware $next): Middleware
    {
        $this->next = $next;
        return $next;
    }

    public function check(string $email, string $password): bool
    {
        if (!$this->next) {
            return true;
        }

        return $this->next->check($email, $password);
    }
}

/**
 * 具體處理者：使用者權限驗證。
 */
class UserExistsMiddleware extends Middleware
{
    private $server;

    public function __construct($server) { $this->server = $server; }

    public function check(string $email, string $password): bool
    {
        if (!$this->server->hasEmail($email)) {
            echo "UserExistsMiddleware: 找不到此 Email 帳號。\n";
            return false;
        }

        return parent::check($email, $password);
    }
}

/**
 * 具體處理者：密碼檢查。
 */
class RoleCheckMiddleware extends Middleware
{
    public function check(string $email, string $password): bool
    {
        if ($email === "admin@example.com") {
            echo "RoleCheckMiddleware: 您好，管理員！\n";
            return true;
        }
        echo "RoleCheckMiddleware: 一般使用者。\n";
        return parent::check($email, $password);
    }
}

/**
 * 模擬伺服器。
 */
class Server
{
    private $users = [];
    private $middleware;

    public function setMiddleware(Middleware $middleware): void { $this->middleware = $middleware; }

    public function logIn(string $email, string $password): bool
    {
        if ($this->middleware->check($email, $password)) {
            echo "Server: 登入成功！\n";
            return true;
        }
        return false;
    }

    public function hasEmail(string $email): bool { return $email === "admin@example.com"; }
}

/**
 * 測試。
 */
$server = new Server();
$middleware = new UserExistsMiddleware($server);
$middleware->linkWith(new RoleCheckMiddleware());

$server->setMiddleware($middleware);

echo "嘗試登入 admin@example.com：\n";
$server->logIn("admin@example.com", "123456");

echo "\n嘗試登入 user@example.com：\n";
$server->logIn("user@example.com", "123456");
```

#### Output.txt: 執行結果

```text
嘗試登入 admin@example.com：
RoleCheckMiddleware: 您好，管理員！
Server: 登入成功！

嘗試登入 user@example.com：
UserExistsMiddleware: 找不到此 Email 帳號。
```

### Python 範例

#### 概念範例

```python
from __future__ import annotations
from abc import ABC, abstractmethod
from typing import Any, Optional


class Handler(ABC):
    """
    處理者介面 (Handler Interface)。
    """

    @abstractmethod
    def set_next(self, handler: Handler) -> Handler:
        pass

    @abstractmethod
    def handle(self, request) -> Optional[str]:
        pass


class AbstractHandler(Handler):
    """
    預設處理行為。
    """

    _next_handler: Handler = None

    def set_next(self, handler: Handler) -> Handler:
        self._next_handler = handler
        return handler

    @abstractmethod
    def handle(self, request: Any) -> str:
        if self._next_handler:
            return self._next_handler.handle(request)

        return None


class MonkeyHandler(AbstractHandler):
    def handle(self, request: Any) -> str:
        if request == "Banana":
            return f"Monkey: 我要吃 {request}。"
        else:
            return super().handle(request)


class SquirrelHandler(AbstractHandler):
    def handle(self, request: Any) -> str:
        if request == "Nut":
            return f"Squirrel: 我要吃 {request}。"
        else:
            return super().handle(request)


class DogHandler(AbstractHandler):
    def handle(self, request: Any) -> str:
        if request == "MeatBall":
            return f"Dog: 我要吃 {request}。"
        else:
            return super().handle(request)


def client_code(handler: Handler) -> None:
    for food in ["Nut", "Banana", "Cup of coffee"]:
        print(f"\nClient: 誰想吃 {food}？")
        result = handler.handle(food)
        if result:
            print(f"  {result}", end="")
        else:
            print(f"  {food} 沒人要吃。", end="")


if __name__ == "__main__":
    monkey = MonkeyHandler()
    squirrel = SquirrelHandler()
    dog = DogHandler()

    monkey.set_next(squirrel).set_next(dog)

    print("Chain: Monkey > Squirrel > Dog")
    client_code(monkey)
    print("\n")

    print("Subchain: Squirrel > Dog")
    client_code(squirrel)
```

#### Output.txt: 執行結果

```text
Chain: Monkey > Squirrel > Dog

Client: 誰想吃 Nut？
  Squirrel: 我要吃 Nut。
Client: 誰想吃 Banana？
  Monkey: 我要吃 Banana。
Client: 誰想吃 Cup of coffee？
  Cup of coffee 沒人要吃。

Subchain: Squirrel > Dog

Client: 誰想吃 Nut？
  Squirrel: 我要吃 Nut。
Client: 誰想吃 Banana？
  Banana 沒人要吃。
Client: 誰想吃 Cup of coffee？
  Cup of coffee 沒人要吃。
```
