# Factory Method 設計模式

## 1. Intent (意圖)
![factory-method](../images/factory-method.png)
工廠方法模式 (Factory Method) 是一種創建型設計模式，它在父類別中提供一個建立物件的介面，但允許子類別決定要實例化的物件類型。

## 2. Problem (問題)
當應用程式最初只處理特定物件類型（例如物流中的卡車），之後需要整合新的、類似的物件類型（例如船隻）時，問題便會出現。直接添加新類別並修改現有程式碼會導致緊密耦合、程式碼庫中大量修改，以及管理不同物件行為的條件語句激增。這會產生混亂、難以維護的程式碼，並違反開放/封閉原則。

## 3. 如何實作 (How to Implement)
1.  為所有產品定義一個共同的介面。
2.  在創建者類別中添加一個空的工廠方法，其返回類型應與產品介面匹配。
3.  將創建者程式碼中直接的產品建構函式呼叫替換為工廠方法的呼叫，並將創建邏輯移至該方法中。
4.  為每種產品類型創建具體的創建者子類別，覆寫工廠方法以返回特定產品。
5.  如果提取後基礎工廠方法變為空，則將其設為抽象；否則，它可以作為方法的預設行為。

## 4. Structure (物件結構)

```text
+-----------------------+           +-----------------------+
|   Creator (abstract)  |           | <<interface>> Product |
+-----------------------+           +-----------------------+
| + someOperation()     |           | + doStuff()           |
| + factoryMethod()     |           +-----------+-----------+
+-----------+-----------+                       ^
            ^                                   |
            |                       +-----------+-----------+
+-----------+-----------+           |    ConcreteProduct    |
|    ConcreteCreator    |           +-----------------------+
+-----------------------+           | + doStuff()           |
| + factoryMethod()     |           +-----------------------+
+-----------------------+
```

**詳細解說：**
1.  **Product (產品)**：宣告介面，對於所有由創建者及其子類別建立的物件，此介面都是通用的。
2.  **Concrete Products (具體產品)**：產品介面的不同實作。
3.  **Creator (創建者)**：宣告回傳產品物件的工廠方法。該方法的型別必須與產品介面一致。你可以將工廠方法宣告為抽象方法，強制子類別實作；或是提供預設實作。
4.  **Concrete Creators (具體創建者)**：覆寫基礎工廠方法，使其回傳不同類型的產品。

## 5. Applicability (適用性)
當您事先不知道程式碼應處理的物件確切類型和依賴關係，允許獨立擴展產品建構。您希望為函式庫或框架的使用者提供一種方法，透過覆寫工廠方法來返回自訂產品類型，以擴展其內部組件。您需要透過重複使用現有的、資源密集型物件（例如資料庫連接）而不是每次都創建新物件來節省系統資源，因為工廠方法可以管理物件池。

### 使用場景範例 (PHP)

**場景一：日誌記錄系統 (Logging System)**
系統可以將日誌寫入不同的地方，如檔案、資料庫或遠端伺服器。

```php
interface Logger {
    public function log(string $message): void;
}

class FileLogger implements Logger {
    public function log(string $message): void { echo "Logging to a file: $message\n"; }
}

class DatabaseLogger implements Logger {
    public function log(string $message): void { echo "Logging to the database: $message\n"; }
}

abstract class LoggerFactory {
    abstract public function createLogger(): Logger;
    public function sendMessage(string $message) {
        $logger = $this->createLogger();
        $logger->log($message);
    }
}

class FileLoggerFactory extends LoggerFactory {
    public function createLogger(): Logger { return new FileLogger(); }
}

class DatabaseLoggerFactory extends LoggerFactory {
    public function createLogger(): Logger { return new DatabaseLogger(); }
}
```

## 6. Pseudocode (範例)

### PHP 範例

```php
<?php

namespace RefactoringGuru\FactoryMethod\Conceptual;

/**
 * The Creator class declares the factory method that is supposed to return an
 * object of a Product class. The Creator's subclasses usually provide the
 * implementation of this method.
 * 
 * 創建者類別宣告了應回傳產品類別物件的工廠方法。創建者的子類別通常提供此方法的實作。
 */
abstract class Creator
{
    /**
     * Note that the Creator may also provide some default implementation of the
     * factory method.
     * 
     * 請注意，創建者也可以提供工廠方法的一些預設實作。
     */
    abstract public function factoryMethod(): Product;

    /**
     * Also note that, despite its name, the Creator's primary responsibility is
     * not creating products. Usually, it contains some core business logic that
     * relies on Product objects, returned by the factory method. Subclasses can
     * indirectly change that business logic by overriding the factory method
     * and returning a different type of product from it.
     * 
     * 還要請注意，儘管名為創建者，但其主要職責並不是建立產品。
     * 通常，它包含一些依賴於工廠方法回傳的產品物件的核心商業邏輯。
     */
    public function someOperation(): string
    {
        // Call the factory method to create a Product object.
        $product = $this->factoryMethod();
        // Now, use the product.
        $result = "Creator: The same creator's code has just worked with " .
            $product->operation();

        return $result;
    }
}

/**
 * Concrete Creators override the factory method in order to change the
 * resulting product's type.
 * 
 * 具體創建者覆寫工廠方法以更改產出的產品類型。
 */
class ConcreteCreator1 extends Creator
{
    /**
     * Note that the signature of the method still uses the abstract product
     * type, even though the concrete product is actually returned from the
     * method. This way the Creator can stay independent of concrete product
     * classes.
     */
    public function factoryMethod(): Product
    {
        return new ConcreteProduct1();
    }
}

class ConcreteCreator2 extends Creator
{
    public function factoryMethod(): Product
    {
        return new ConcreteProduct2();
    }
}

/**
 * The Product interface declares the operations that all concrete products must
 * implement.
 * 
 * 產品介面宣告了所有具體產品必須實作的操作。
 */
interface Product
{
    public function operation(): string;
}

/**
 * Concrete Products provide various implementations of the Product interface.
 * 
 * 具體產品提供產品介面的各種實作。
 */
class ConcreteProduct1 implements Product
{
    public function operation(): string
    {
        return "{Result of the ConcreteProduct1}";
    }
}

class ConcreteProduct2 implements Product
{
    public function operation(): string
    {
        return "{Result of the ConcreteProduct2}";
    }
}

/**
 * The client code works with an instance of a concrete creator, albeit through
 * its base interface. As long as the client keeps working with the creator via
 * the base interface, you can pass it any creator's subclass.
 * 
 * 客戶端程式碼與具體創建者的實體配合工作，儘管是透過其基礎介面。
 */
function clientCode(Creator $creator)
{
    // ...
    echo "Client: I'm not aware of the creator's class, but it still works.\n"
        . $creator->someOperation();
    // ...
}

/**
 * The Application passes a creator's type depending on the configuration or
 * environment.
 */
echo "App: Launched with the ConcreteCreator1.\n";
clientCode(new ConcreteCreator1());
echo "\n\n";

echo "App: Launched with the ConcreteCreator2.\n";
clientCode(new ConcreteCreator2());
```

### Python 範例

```python
from __future__ import annotations
from abc import ABC, abstractmethod


class Creator(ABC):
    """
    The Creator class declares the factory method that is supposed to return an
    object of a Product class. The Creator's subclasses usually provide the
    implementation of this method.
    
    創建者類別宣告了應回傳產品類別物件的工廠方法。
    """

    @abstractmethod
    def factory_method(self):
        """
        Note that the Creator may also provide some default implementation of
        the factory method.
        """
        pass

    def some_operation(self) -> str:
        """
        Also note that, despite its name, the Creator's primary responsibility
        is not creating products. Usually, it contains some core business logic
        that relies on Product objects, returned by the factory method.
        """

        # Call the factory method to create a Product object.
        product = self.factory_method()

        # Now, use the product.
        result = f"Creator: The same creator's code has just worked with {product.operation()}"

        return result


class ConcreteCreator1(Creator):
    """
    Concrete Creators override the factory method in order to change the
    resulting product's type.
    
    具體創建者覆寫工廠方法以更改產出的產品類型。
    """

    def factory_method(self) -> Product:
        return ConcreteProduct1()


class ConcreteCreator2(Creator):
    def factory_method(self) -> Product:
        return ConcreteProduct2()


class Product(ABC):
    """
    The Product interface declares the operations that all concrete products
    must implement.
    
    產品介面宣告了所有具體產品必須實作的操作。
    """

    @abstractmethod
    def operation(self) -> str:
        pass


"""
Concrete Products provide various implementations of the Product interface.

具體產品提供產品介面的各種實作。
"""


class ConcreteProduct1(Product):
    def operation(self) -> str:
        return "{Result of the ConcreteProduct1}"


class ConcreteProduct2(Product):
    def operation(self) -> str:
        return "{Result of the ConcreteProduct2}"


def client_code(creator: Creator) -> None:
    """
    The client code works with an instance of a concrete creator, albeit through
    its base interface. As long as the client keeps working with the creator via
    the base interface, you can pass it any creator's subclass.
    
    客戶端程式碼與具體創建者的實體配合工作。
    """

    print(f"Client: I'm not aware of the creator's class, but it still works.\n"
          f"{creator.some_operation()}", end="")


if __name__ == "__main__":
    print("App: Launched with the ConcreteCreator1.")
    client_code(ConcreteCreator1())
    print("\n")

    print("App: Launched with the ConcreteCreator2.")
    client_code(ConcreteCreator2())
```

## 7. Pros and Cons (優點和缺點)

**優點：**
*   你可以避免創建者和具體產品之間的緊密耦合。
*   單一職責原則：你可以將產品建立程式碼提取到一個地方，使得程式碼更容易維護。
*   開閉原則：你可以在不修改現有客戶端程式碼的情況下引入新的產品類型。

**缺點：**
*   由於該模式需要引入許多新的子類別，程式碼可能會變得更加複雜。最理想的情況是將該模式引入建立者類別的現有層次結構中。
