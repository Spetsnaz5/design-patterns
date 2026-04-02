# 命令模式 (Command)

![命令模式](https://refactoring.guru/images/patterns/content/command/command-en.png)

## 意圖 (Intent)

**命令**是一種行為設計模式，它可將請求轉換為一個包含與請求相關的所有資訊的獨立物件。該轉換讓你能夠根據不同的請求將方法參數化、延遲請求執行或將其放入佇列中，且能實作可撤銷的操作。

---

## 問題 (Problem)

假設你正在開發一個文字編輯器。你建立了一個按鈕元件，可用於執行各種操作。雖然按鈕看起來都一樣，但點擊它們後執行的操作卻各不相同：有的儲存文件，有的列印文件，有的則是剪下文字。

如果你為每個按鈕都建立一個子類別（如 `SaveButton`、`PrintButton`），類別的數量會迅速膨脹。而且，如果你想在其他地方（如選單或快速鍵）複用這些功能，你必須再次重複這些邏輯。

![問題示意圖](https://refactoring.guru/images/patterns/diagrams/command/problem1-1.5x.png)

![問題示意圖](https://refactoring.guru/images/patterns/diagrams/command/problem2-1.5x.png)

---

## 解決方案 (Solution)

命令模式建議不再直接在按鈕中實作業務邏輯，而是將請求的所有細節抽取到一個名為**命令**的獨立類別中。

按鈕物件不應知道請求是如何處理的，它只需觸發命令即可。命令物件則充當按鈕（發送者）和實際執行邏輯的業務物件（接收者）之間的中介。

如此一來，你可以讓多個發送者（按鈕、選單、快速鍵）指向同一個命令物件，從而避免程式碼重複。

---

## 結構 (Structure)

![結構圖](https://refactoring.guru/images/patterns/diagrams/command/structure.png)

1.  **發送者 (Invoker)**：負責觸發命令。它包含一個用於儲存命令物件的引用欄位。
2.  **命令 (Command)**：介面通常僅宣告一個 `execute` 方法。
3.  **具體命令 (Concrete Command)**：實作各種請求。它不應自行完成工作，而是將呼叫傳遞給一個業務邏輯物件（接收者）。
4.  **接收者 (Receiver)**：包含實際的業務邏輯。任何類別都可作為接收者。
5.  **用戶端 (Client)**：建立並配置具體命令物件，並將其關聯到發送者。

---

## 虛擬碼 (Pseudocode)

在本範例中，**命令**模式會紀錄已執行的操作歷史記錄，並讓你在需要時撤銷操作。

![命令模式虛擬碼範例](https://refactoring.guru/images/patterns/diagrams/command/example.png)

有些操作（例如「複製」）不需要儲存歷史記錄，也不會被推入歷史記錄棧中。而那些會改變編輯器狀態的操作（例如「剪下」或「貼上」），則會在執行前保存編輯器的狀態快照。當點擊「撤銷」時，程式會從歷史記錄中取出最後一個命令，並執行其復原方法。

```php
<?php

// 命令基礎類別定義所有具體命令的通用介面。
abstract class Command
{
    protected Application $app;
    protected Editor $editor;
    protected string $backup = "";

    public function __construct(Application $app, Editor $editor)
    {
        $this->app = $app;
        $this->editor = $editor;
    }

    // 備份編輯器的狀態。
    public function saveBackup(): void
    {
        $this->backup = $this->editor->text;
    }

    // 恢復編輯器的狀態。
    public function undo(): void
    {
        $this->editor->text = $this->backup;
    }

    // 執行方法被宣告為抽象，強制所有具體命令提供各自的實作。
    // 該方法必須根據命令是否更改編輯器狀態，回傳 true 或 false。
    abstract public function execute(): bool;
}

// 具體命令在此定義。
class CopyCommand extends Command
{
    // 複製命令不會儲存到歷史記錄，因為它不改變編輯器的狀態。
    public function execute(): bool
    {
        $this->app->clipboard = $this->editor->getSelection();
        return false;
    }
}

class CutCommand extends Command
{
    // 剪切命令確實改變了編輯器的狀態，
    // 因此必須儲存到歷史記錄中。
    // 只要該方法回傳 true，它就會被儲存。
    public function execute(): bool
    {
        $this->saveBackup();
        $this->app->clipboard = $this->editor->getSelection();
        $this->editor->deleteSelection();
        return true;
    }
}

class PasteCommand extends Command
{
    public function execute(): bool
    {
        $this->saveBackup();
        $this->editor->replaceSelection($this->app->clipboard);
        return true;
    }
}

// 撤銷操作也是一個命令。
class UndoCommand extends Command
{
    public function execute(): bool
    {
        $this->app->undo();
        return false;
    }
}

// 全域命令歷史記錄只是一個堆疊。
class CommandHistory
{
    private array $history = [];

    // 後進...
    public function push(Command $c): void
    {
        // 將命令推入歷史陣列末尾。
        $this->history[] = $c;
    }

    // ...先出
    public function pop(): ?Command
    {
        // 從歷史記錄取得最近的命令。
        return array_pop($this->history);
    }
}

// 編輯器類別擁有實際的文字編輯操作。
// 它扮演接收者的角色：所有命令最終都委派給編輯器的方法執行。
class Editor
{
    public string $text = "";

    public function getSelection(): string
    {
        // 回傳選取的文字。
    }

    public function deleteSelection(): void
    {
        // 刪除選取的文字。
    }

    public function replaceSelection(string $text): void
    {
        // 在當前位置插入剪貼板的內容。
    }
}

// 應用程式類別設定物件關係。它充當發送者：
// 當需要完成某事時，它建立一個命令物件並執行它。
class Application
{
    public string $clipboard = "";
    public array $editors = [];
    public Editor $activeEditor;
    public CommandHistory $history;

    // 將命令指派給 UI 物件的程式碼可能如下所示。
    public function createUI(): void
    {
        // ...
        $copy = function () {
            $this->executeCommand(new CopyCommand($this, $this->activeEditor));
        };
        // $copyButton->setCommand($copy);
        // $shortcuts->onKeyPress("Ctrl+C", $copy);

        $cut = function () {
            $this->executeCommand(new CutCommand($this, $this->activeEditor));
        };
        // $cutButton->setCommand($cut);
        // $shortcuts->onKeyPress("Ctrl+X", $cut);

        $paste = function () {
            $this->executeCommand(new PasteCommand($this, $this->activeEditor));
        };
        // $pasteButton->setCommand($paste);
        // $shortcuts->onKeyPress("Ctrl+V", $paste);

        $undo = function () {
            $this->executeCommand(new UndoCommand($this, $this->activeEditor));
        };
        // $undoButton->setCommand($undo);
        // $shortcuts->onKeyPress("Ctrl+Z", $undo);
    }

    // 執行命令，並檢查是否需要將其加入歷史記錄。
    public function executeCommand(Command $command): void
    {
        if ($command->execute()) {
            $this->history->push($command);
        }
    }

    // 從歷史記錄取得最近的命令，並執行其撤銷方法。
    // 注意：我們不知道該命令的類別，但不必知道，
    // 因為命令本身知道如何撤銷自己的操作。
    public function undo(): void
    {
        $command = $this->history->pop();
        if ($command !== null) {
            $command->undo();
        }
    }
}

// 使用範例
$app = new Application();
$app->createUI();
```

---

## 適用範圍 (Applicability)

*   **當你想透過操作來參數化物件時。**
    你可以將命令物件放入按鈕或選單中，讓它們執行特定的行為。
*   **當你想將操作放入佇列、排程執行或遠端執行時。**
*   **當你想實作可撤銷的操作（Undo/Redo）時。**
    命令物件可以儲存狀態備份，讓你能在需要時恢復物件的原始狀態。

---

## 如何實現 (How to Implement)

1.  宣告僅有一個執行方法的命令介面。
2.  將請求抽取到實作了命令介面的具體命令類別中。每個類別必須有一組成員變數用於儲存請求參數，以及一個指向實際接收者物件的引用。所有這些數值都必須透過命令的構造函數進行初始化。
3.  找到擔任**發送者**職責的類別。在這些類別中添加儲存命令的成員變數。發送者觸發命令，而不應直接發送請求。
4.  修改發送者，使其執行連結的命令物件。
5.  客戶端應按以下順序初始化物件：
    *   建立接收者。
    *   建立命令，並將其與接收者關聯。
    *   建立發送者，並將其與命令關聯。

---

## 優缺點 (Pros and Cons)

| 優點 | 缺點 |
| :--- | :--- |
| ✓ **單一職責原則**。解耦了觸發操作和執行操作的類別。 | ✗ 由於在發送者和接收者之間引入了全新的層級，程式碼可能會變得複雜。 |
| ✓ **開閉原則**。你可以在不修改現有用戶端程式碼的情況下新增命令。 | |
| ✓ 你可以實作撤銷/重做功能。 | |
| ✓ 你可以實作操作的延遲執行。 | |

---

## 與其他模式的關係 (Relations with Other Patterns)

*   **責任鏈**、**命令**、**中介者**和**觀察者**用於處理請求發送者和接收者之間的不同連接方式。
*   **責任鏈**可以與**命令**結合使用。在此情況下，你可以將請求封裝為命令物件，並沿著處理者鏈進行發送。
*   你可以將**命令**與**備忘錄模式 (Memento)** 結合使用。命令負責執行操作，而備忘錄則負責儲存該操作之前的狀態快照。
*   **命令**和**策略模式 (Strategy)** 看起来很像，但它們的意圖不同。你可以使用命令將任何操作轉換為物件，而策略則通常用於描述完成某件事的不同演算法時。

---

## 程式碼範例 (Code Examples)

### PHP 範例

#### 概念範例

```php
<?php

namespace RefactoringGuru\Command\Conceptual;

/**
 * 命令介面 (Command Interface) 宣告了一個執行命令的方法。
 */
interface Command
{
    public function execute(): void;
}

/**
 * 簡單命令 (Simple Command) 可以直接實作一些簡單的操作。
 */
class SimpleCommand implements Command
{
    private $payload;

    public function __construct(string $payload)
    {
        $this->payload = $payload;
    }

    public function execute(): void
    {
        echo "SimpleCommand: 顯示簡單資訊 (" . $this->payload . ")\n";
    }
}

/**
 * 複雜命令 (Complex Command) 會將操作委派給接收者 (Receiver) 物件。
 */
class ComplexCommand implements Command
{
    /**
     * @var Receiver
     */
    private $receiver;

    /**
     * 命令可以持有其參數所需的狀態。
     */
    private $a;
    private $b;

    public function __construct(Receiver $receiver, string $a, string $b)
    {
        $this->receiver = $receiver;
        $this->a = $a;
        $this->b = $b;
    }

    public function execute(): void
    {
        echo "ComplexCommand: 複雜任務應由接收者處理：\n";
        $this->receiver->doSomething($this->a);
        $this->receiver->doSomethingElse($this->b);
    }
}

/**
 * 接收者 (Receiver) 類別包含實際的業務邏輯。
 */
class Receiver
{
    public function doSomething(string $a): void
    {
        echo "Receiver: 正在處理 (" . $a . ")\n";
    }

    public function doSomethingElse(string $b): void
    {
        echo "Receiver: 同時處理 (" . $b . ")\n";
    }
}

/**
 * 發送者 (Invoker) 與一個或多個命令相關聯。它將請求發送給命令。
 */
class Invoker
{
    /**
     * @var Command
     */
    private $onStart;

    /**
     * @var Command
     */
    private $onFinish;

    public function setOnStart(Command $command): void
    {
        $this->onStart = $command;
    }

    public function setOnFinish(Command $command): void
    {
        $this->onFinish = $command;
    }

    /**
     * 發送者不依賴於具體的命令或接收者類別。
     */
    public function doSomethingImportant(): void
    {
        echo "Invoker: 在開始之前我需要執行某些操作嗎？\n";
        if ($this->onStart instanceof Command) {
            $this->onStart->execute();
        }

        echo "Invoker: 正在執行重要任務...\n";

        echo "Invoker: 在完成之後我需要執行某些操作嗎？\n";
        if ($this->onFinish instanceof Command) {
            $this->onFinish->execute();
        }
    }
}

/**
 * 用戶端程式碼可以將發送者與任何命令關聯起來。
 */
$invoker = new Invoker();
$invoker->setOnStart(new SimpleCommand("你好！"));
$receiver = new Receiver();
$invoker->setOnFinish(new ComplexCommand($receiver, "發送報告", "儲存日誌"));

$invoker->doSomethingImportant();
```

#### Output.txt: 執行結果

```text
Invoker: 在開始之前我需要執行某些操作嗎？
SimpleCommand: 顯示簡單資訊 (你好！)
Invoker: 正在執行重要任務...
Invoker: 在完成之後我需要執行某些操作嗎？
ComplexCommand: 複雜任務應由接收者處理：
Receiver: 正在處理 (發送報告)
Receiver: 同時處理 (儲存日誌)
```

#### 實戰範例

此範例展示了如何使用命令模式來將資料庫操作封裝為物件，以便將它們放入佇列中延後執行或記錄日誌。

```php
<?php

namespace RefactoringGuru\Command\RealWorld;

/**
 * 命令介面。
 */
interface Command
{
    public function execute(): void;
}

/**
 * 具體命令：新增使用者。
 */
class AddUserCommand implements Command
{
    private $email;

    public function __construct(string $email) { $this->email = $email; }

    public function execute(): void
    {
        echo "Database: 已將使用者 $this->email 新增至資料庫。\n";
    }
}

/**
 * 具體命令：發送歡迎郵件。
 */
class SendEmailCommand implements Command
{
    private $email;

    public function __construct(string $email) { $this->email = $email; }

    public function execute(): void
    {
        echo "EmailService: 已向 $this->email 發送歡迎郵件。\n";
    }
}

/**
 * 發送者：命令佇列。
 */
class CommandQueue
{
    private $commands = [];

    public function addCommand(Command $command): void
    {
        $this->commands[] = $command;
    }

    public function run(): void
    {
        foreach ($this->commands as $command) {
            $command->execute();
        }
    }
}

/**
 * 測試。
 */
$queue = new CommandQueue();
$queue->addCommand(new AddUserCommand("john@example.com"));
$queue->addCommand(new SendEmailCommand("john@example.com"));

echo "啟動命令佇列任務：\n";
$queue->run();
```

#### Output.txt: 執行結果

```text
啟動命令佇列任務：
Database: 已將使用者 john@example.com 新增至資料庫。
EmailService: 已向 john@example.com 發送歡迎郵件。
```

### Python 範例

#### 概念範例

```python
from __future__ import annotations
from abc import ABC, abstractmethod


class Command(ABC):
    """
    命令介面 (Command Interface)。
    """

    @abstractmethod
    def execute(self) -> None:
        pass


class SimpleCommand(Command):
    """
    簡單命令 (Simple Command)。
    """

    def __init__(self, payload: str) -> None:
        self._payload = payload

    def execute(self) -> None:
        print(f"SimpleCommand: 顯示簡單資訊 ({self._payload})")


class ComplexCommand(Command):
    """
    複雜命令 (Complex Command)。
    """

    def __init__(self, receiver: Receiver, a: str, b: str) -> None:
        self._receiver = receiver
        self._a = a
        self._b = b

    def execute(self) -> None:
        print("ComplexCommand: 複雜任務應由接收者處理：")
        self._receiver.do_something(self._a)
        self._receiver.do_something_else(self._b)


class Receiver:
    """
    接收者 (Receiver) 類別包含實際的業務邏輯。
    """

    def do_something(self, a: str) -> None:
        print(f"Receiver: 正在處理 ({a})")

    def do_something_else(self, b: str) -> None:
        print(f"Receiver: 同時處理 ({b})")


class Invoker:
    """
    發送者 (Invoker) 類別。
    """

    _on_start = None
    _on_finish = None

    def set_on_start(self, command: Command):
        self._on_start = command

    def set_on_finish(self, command: Command):
        self._on_finish = command

    def do_something_important(self) -> None:
        print("Invoker: 在開始之前我需要執行某些操作嗎？")
        if isinstance(self._on_start, Command):
            self._on_start.execute()

        print("Invoker: 正在執行重要任務...")

        print("Invoker: 在完成之後我需要執行某些操作嗎？")
        if isinstance(self._on_finish, Command):
            self._on_finish.execute()


if __name__ == "__main__":
    invoker = Invoker()
    invoker.set_on_start(SimpleCommand("你好！"))
    receiver = Receiver()
    invoker.set_on_finish(ComplexCommand(receiver, "發送報告", "儲存日誌"))

    invoker.do_something_important()
```

#### Output.txt: 執行結果

```text
Invoker: 在開始之前我需要執行某些操作嗎？
SimpleCommand: 顯示簡單資訊 (你好！)
Invoker: 正在執行重要任務...
Invoker: 在完成之後我需要執行某些操作嗎？
ComplexCommand: 複雜任務應由接收者處理：
Receiver: 正在處理 (發送報告)
Receiver: 同時處理 (儲存日誌)
```
