# Chain of Responsibility 設計模式

## 1. Intent (意圖)
![chain-of-responsibility](../images/chain-of-responsibility.png)
責任鏈模式 (Chain of Responsibility) 是一種行為設計模式，它能讓你將請求沿著處理者鏈進行傳遞。收到請求後，每個處理者均可對請求進行處理，或將其傳遞給鏈中的下一個處理者。

## 2. Problem (問題)
![chain-of-responsibility-problem](../images/chain-of-responsibility-problem.png)
當應用程式需要對請求執行一系列依序檢查時，例如身份驗證、資料驗證和快取，問題就會出現。隨著檢查的增加，程式碼變得越來越複雜且難以維護。一個檢查的更改可能會影響其他檢查，並且在不同組件之間重用檢查通常會導致程式碼重複。這使得系統難以理解且維護成本高昂。

## 3. 如何實作 (How to Implement)
1. **宣告處理器介面：** 定義一個處理器介面，其中包含一個處理請求的方法。
2. **請求資料：** 決定如何傳遞請求資料（例如，作為物件參數）。
3. **抽象基礎處理器（可選）：** 建立一個抽象基礎類別以減少樣板程式碼。它應該儲存對鏈中下一個處理器的引用，並可以提供預設的處理行為（轉發請求）。
4. **具體處理器：** 為每個特定處理器實作子類別。每個處理器決定是否處理請求以及是否將其沿鏈傳遞。
5. **客戶端組裝：** 客戶端可以直接組裝鏈，或從工廠物件接收預先建立的鏈。
6. **動態鏈：** 請注意，鏈可以是動態的，可能導致單鏈或未處理的請求。

## 4. Structure (物件結構)

```text
+-----------------------+           +-----------------------+
|<<interface>> Handler  |           |    ConcreteHandler    |
+-----------------------+           +-----------------------+
| - next: Handler       |           | + handle(request)     |
+-----------------------+<----------+-----------+-----------+
| + setNext(handler)    |                       |
| + handle(request)     |-----------------------+
+-----------+-----------+
```

**詳細解說：**
1.  **Handler (處理者介面)**：宣告了一個所有具體處理者通用的介面。
2.  **Base Handler (基礎處理者)**：這是一個選填類別，你可以將所有處理者類別共有的樣板程式碼放在其中。
3.  **Concrete Handlers (具體處理者)**：包含了處理請求的實際程式碼。
4.  **Client (客戶端)**：可以根據應用程式的邏輯一次性組裝鏈。

## 5. Applicability (適用性)
責任鏈模式適用於以下情況：程式需要以各種方式處理不同類型的請求，但事先不知道確切的請求類型和順序。必須按照特定順序執行多個處理器，因為該模式允許精確地排序鏈中的處理器。處理器集合及其順序可能在運行時更改。

### 使用場景範例 (PHP)

**場景一：使用者權限檢查系統**
黑名單檢查 -> 格式驗證 -> 密碼驗證。

```php
abstract class AbstractHandler {
    private $nextHandler;
    public function setNext(AbstractHandler $handler) { $this->nextHandler = $handler; return $handler; }
    public function handle(string $request) { if ($this->nextHandler) return $this->nextHandler->handle($request); }
}
```

## 6. Pseudocode (範例)

### PHP 範例

```php
<?php

namespace RefactoringGuru\ChainOfResponsibility\Conceptual;

/**
 * The Handler interface declares a method for building the chain of handlers.
 * It also declares a method for executing a request.
 * 
 * Handler 介面宣告了建立處理者鏈的方法。它還宣告了執行請求的方法。
 */
interface Handler
{
    public function setNext(Handler $handler): Handler;

    public function handle(string $request): ?string;
}

/**
 * The default chaining behavior can be implemented inside a base handler class.
 * 
 * 預設的鏈接行為可以在基礎處理者類別中實作。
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

        // Returning a handler from here will let us link handlers in a
        // convenient way like this:
        // $monkey->setNext($squirrel)->setNext($dog);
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
 * All Concrete Handlers either handle a request or pass it to the next handler
 * in the chain.
 * 
 * 所有具體處理者要嘛處理請求，要嘛將其傳遞給鏈中的下一個處理者。
 */
class MonkeyHandler extends AbstractHandler
{
    public function handle(string $request): ?string
    {
        if ($request === "Banana") {
            return "Monkey: I'll eat the " . $request . ".\n";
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
            return "Squirrel: I'll eat the " . $request . ".\n";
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
            return "Dog: I'll eat the " . $request . ".\n";
        } else {
            return parent::handle($request);
        }
    }
}

function clientCode(Handler $handler)
{
    foreach (["Nut", "Banana", "Cup of coffee"] as $food) {
        echo "Client: Who wants a " . $food . "?\n";
        $result = $handler->handle($food);
        if ($result) {
            echo "  " . $result;
        } else {
            echo "  " . $food . " was left untouched.\n";
        }
    }
}

$monkey = new MonkeyHandler();
$squirrel = new SquirrelHandler();
$dog = new DogHandler();
$monkey->setNext($squirrel)->setNext($dog);

clientCode($monkey);
```

### Python 範例

```python
from __future__ import annotations
from abc import ABC, abstractmethod
from typing import Any, Optional


class Handler(ABC):
    """
    The Handler interface declares a method for building the chain of handlers.
    It also declares a method for executing a request.
    """

    @abstractmethod
    def set_next(self, handler: Handler) -> Handler:
        pass

    @abstractmethod
    def handle(self, request) -> Optional[str]:
        pass


class AbstractHandler(Handler):
    """
    The default chaining behavior can be implemented inside a base handler
    class.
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
            return f"Monkey: I'll eat the {request}"
        else:
            return super().handle(request)


class SquirrelHandler(AbstractHandler):
    def handle(self, request: Any) -> str:
        if request == "Nut":
            return f"Squirrel: I'll eat the {request}"
        else:
            return super().handle(request)


class DogHandler(AbstractHandler):
    def handle(self, request: Any) -> str:
        if request == "MeatBall":
            return f"Dog: I'll eat the {request}"
        else:
            return super().handle(request)


def client_code(handler: Handler) -> None:
    for food in ["Nut", "Banana", "Cup of coffee"]:
        print(f"\nClient: Who wants a {food}?")
        result = handler.handle(food)
        if result:
            print(f"  {result}", end="")
        else:
            print(f"  {food} was left untouched.", end="")


if __name__ == "__main__":
    monkey = MonkeyHandler()
    squirrel = SquirrelHandler()
    dog = DogHandler()
    monkey.set_next(squirrel).set_next(dog)
    client_code(monkey)
```

## 7. Pros and Cons (優點和缺點)

**優點：**
*   你可以控制請求處理的順序。
*   單一職責原則：你可以將發起操作和執行操作的類別解耦。
*   開閉原則：你可以在不修改現有程式碼的情況下在程式中引入新的處理者。

**缺點：**
*   部分請求可能未被處理。
