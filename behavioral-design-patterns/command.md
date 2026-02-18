# Command 設計模式

## 1. Intent (意圖)
![command](../images/command.png)
命令模式 (Command) 是一種行為設計模式，它可將請求轉換為一個包含與請求相關的所有資訊的獨立物件。該轉換讓你可根據不同的請求將方法參數化、延遲請求執行或將其放入佇列中，且能實作可復原的操作。

## 2. Problem (問題)
在文字編輯器應用程式中，為工具列按鈕建立點擊處理器時，若為每個按鈕使用子類別，會導致子類別數量龐大，且 GUI 程式碼與業務邏輯緊密耦合。此外，像複製/貼上等操作可能需要從多個地方觸發（例如工具列、右鍵選單、鍵盤快捷鍵）。

## 3. 如何實作 (How to Implement)
1. 宣告一個包含單一執行方法的命令介面。
2. 將請求提取到實作命令介面的具體命令類別中，每個類別應包含儲存請求參數和接收者物件引用的欄位。
3. 識別將作為發送者的類別，並在其中添加儲存命令的欄位。
4. 修改發送者，使其執行命令而不是直接向接收者發送請求。
5. 客戶端應依序建立接收者、命令（並在需要時與接收者關聯）、發送者（並與特定命令關聯）。

## 4. Structure (物件結構)

```text
+-----------------------+           +-----------------------+
|        Invoker        |           |<<interface>>Command   |
+-----------------------+           +-----------------------+
| - command: Command    |---------->| + execute()           |
+-----------------------+           +-----------+-----------+
                                                ^
                                                |
+-----------------------+           +-----------+-----------+
|       Receiver        |           |    ConcreteCommand    |
+-----------------------+           +-----------------------+
| + action()            |<----------| - receiver: Receiver  |
+-----------------------+           | + execute()           |
                                    +-----------------------+
```

**詳細解說：**
1.  **Invoker (觸發者)**：負責對請求進行初始化。
2.  **Command (命令介面)**：通常僅宣告一個執行命令的方法。
3.  **Concrete Commands (具體命令)**：實作各種類型的請求。
4.  **Receiver (接收者)**：包含部分商業邏輯。幾乎任何物件都可以作為接收者。

## 5. Applicability (適用性)
當您需要將操作參數化為物件、排隊、排程或遠端執行操作（因為命令物件可以序列化），以及實作可復原的操作時，命令模式是常見的解決方案。

### 使用場景範例 (PHP)

**場景一：撤銷功能實作**
命令物件可以紀錄它所執行的變更，並提供撤銷方法。

```php
interface Command { public function execute(): void; public function undo(): void; }
class Database { public function insert($data) { echo "Inserted $data\n"; } public function deleteLast() { echo "Deleted last\n"; } }

class InsertCommand implements Command {
    private $db, $data;
    public function __construct($db, $data) { $this->db = $db; $this->data = $data; }
    public function execute(): void { $this->db->insert($this->data); }
    public function undo(): void { $this->db->deleteLast(); }
}
```

## 6. Pseudocode (範例)

### PHP 範例

```php
<?php

namespace RefactoringGuru\Command\Conceptual;

/**
 * The Command interface declares a method for executing a command.
 * 
 * 命令介面宣告了執行命令的方法。
 */
interface Command
{
    public function execute(): void;
}

/**
 * Some commands can implement simple operations on their own.
 * 
 * 某些命令可以自行實作簡單的操作。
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
        echo "SimpleCommand: See, I can do simple things like printing (" . $this->payload . ")\n";
    }
}

/**
 * However, some commands can delegate more complex operations to other
 * objects, called "receivers."
 * 
 * 然而，某些命令可以將更複雜的操作委派給稱為「接收者」的其他物件。
 */
class ComplexCommand implements Command
{
    private $receiver;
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
        echo "ComplexCommand: Complex stuff should be done by a receiver object.\n";
        $this->receiver->doSomething($this->a);
        $this->receiver->doSomethingElse($this->b);
    }
}

class Receiver
{
    public function doSomething(string $a): void { echo "Receiver: Working on (" . $a . ".)\n"; }
    public function doSomethingElse(string $b): void { echo "Receiver: Also working on (" . $b . ".)\n"; }
}

class Invoker
{
    private $onStart;
    private $onFinish;

    public function setOnStart(Command $command): void { $this->onStart = $command; }
    public function setOnFinish(Command $command): void { $this->onFinish = $command; }

    public function doSomethingImportant(): void
    {
        if ($this->onStart instanceof Command) $this->onStart->execute();
        echo "Invoker: ...doing something really important...\n";
        if ($this->onFinish instanceof Command) $this->onFinish->execute();
    }
}

$invoker = new Invoker();
$invoker->setOnStart(new SimpleCommand("Say Hi!"));
$receiver = new Receiver();
$invoker->setOnFinish(new ComplexCommand($receiver, "Send email", "Save report"));
$invoker->doSomethingImportant();
```

### Python 範例

```python
from __future__ import annotations
from abc import ABC, abstractmethod


class Command(ABC):
    """
    The Command interface declares a method for executing a command.
    """

    @abstractmethod
    def execute(self) -> None:
        pass


class SimpleCommand(Command):
    def __init__(self, payload: str) -> None:
        self._payload = payload

    def execute(self) -> None:
        print(f"SimpleCommand: See, I can do simple things like printing"
              f"({self._payload})")


class ComplexCommand(Command):
    def __init__(self, receiver: Receiver, a: str, b: str) -> None:
        self._receiver = receiver
        self._a = a
        self._b = b

    def execute(self) -> None:
        print("ComplexCommand: Complex stuff should be done by a receiver object", end="")
        self._receiver.do_something(self._a)
        self._receiver.do_something_else(self._b)


class Receiver:
    def do_something(self, a: str) -> None:
        print(f"\nReceiver: Working on ({a}.)", end="")

    def do_something_else(self, b: str) -> None:
        print(f"\nReceiver: Also working on ({b}.)", end="")


class Invoker:
    _on_start = None
    _on_finish = None

    def set_on_start(self, command: Command):
        self._on_start = command

    def set_on_finish(self, command: Command):
        self._on_finish = command

    def do_something_important(self) -> None:
        if isinstance(self._on_start, Command):
            self._on_start.execute()
        print("Invoker: ...doing something really important...")
        if isinstance(self._on_finish, Command):
            self._on_finish.execute()


if __name__ == "__main__":
    invoker = Invoker()
    invoker.set_on_start(SimpleCommand("Say Hi!"))
    receiver = Receiver()
    invoker.set_on_finish(ComplexCommand(receiver, "Send email", "Save report"))
    invoker.do_something_important()
```

## 7. Pros and Cons (優點和缺點)

**優點：**
*   單一職責原則：你可以將發起操作的類別與執行操作的類別解耦。
*   開閉原則：你可以在不修改現有客戶端程式碼的情況下在程式中引入新的命令。
*   你可以實作復原/重做功能。
*   你可以實作操作的延遲執行。

**缺點：**
*   由於在發送者和接收者之間引入了全新的層次，程式碼可能會變得更加複雜。
