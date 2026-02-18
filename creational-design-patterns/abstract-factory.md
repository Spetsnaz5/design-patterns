# Abstract Factory 設計模式

## 1. Intent (意圖)
![abstract-factory](../images/abstract-factory.png)
抽象工廠模式 (Abstract Factory) 是一種創建型設計模式，它能讓你產生一系列相關或相互依賴的物件，而無需指定它們具體的類別。

## 2. Problem (問題)
![abstract-factory-problem](../images/abstract-factory-problem.png)
在建立如家具店模擬器時，需要處理多種相關產品系列（如椅子、沙發、咖啡桌）及其多個風格變體（如現代、維多利亞、裝飾風藝術）。你必須確保同一系列風格的產品彼此匹配，且在不修改現有核心程式碼的情況下，能輕鬆擴展新的產品或產品系列。

## 3. 如何實作 (How to Implement)
1. **繪製產品矩陣**：明確所有產品類型與其不同變體（風格）之間的對應關係。
2. **宣告抽象產品介面**：為矩陣中每種產品類型宣告抽象介面，並讓所有具體產品類別實作這些介面。
3. **宣告抽象工廠介面**：宣告一個包含所有抽象產品建立方法的抽象工廠介面。
4. **實作具體工廠**：為每個產品變體（風格）實作一個具體工廠類別。
5. **初始化工廠**：在應用程式中根據配置或執行環境實例化特定的具體工廠。
6. **取代建構呼叫**：將程式碼中所有直接使用 `new` 建立產品的地方，替換為呼叫工廠物件對應的建立方法。

## 4. Structure (物件結構)

```text
+-----------------------+           +-----------------------+
|<<interface>>          |<----------|<<interface>>          |
|   AbstractProductA    |           |    AbstractFactory    |
+-----------------------+           +-----------------------+
| + operationA()        |           | + createProductA()    |
+-----------+-----------+           | + createProductB()    |
            ^                       +-----------+-----------+
            |                                   ^
+-----------+-----------+           +-----------+-----------+
|    ConcreteProductA1  |           |    ConcreteFactory1   |
+-----------------------+           +-----------------------+
| + operationA()        |           | + createProductA()    |
+-----------------------+           | + createProductB()    |
                                    +-----------------------+
```

**詳細解說：**
1.  **Abstract Products (抽象產品)**：為一系列相關但不同的產品宣告介面。
2.  **Concrete Products (具體產品)**：抽象產品的各種實作，按變體分組。每個抽象產品都必須在所有的變體中實作。
3.  **Abstract Factory (抽象工廠)**：宣告一組用於建立各個抽象產品的方法。
4.  **Concrete Factories (具體工廠)**：實作抽象工廠的建立方法。每個具體工廠對應一個特定的產品變體，且僅建立該變體的產品。
5.  **Client (客戶端)**：雖然客戶端使用的是具體工廠提供的實作，但它僅透過抽象工廠和抽象產品介面與工廠及產品物件進行互動。

## 5. Applicability (適用性)
當您的程式碼需要處理多個相關產品系列，但又不希望依賴其具體類別時，應使用抽象工廠模式，特別是當這些類別可能事先未知或為了未來的擴展性。此外，若某個類別的工廠方法過多，模糊了其主要職責，也適合將產品建立邏輯提取至專用的工廠中。

### 使用場景範例 (PHP)

**場景一：跨平台 UI 元件庫**
假設你要開發一個支援 Windows 和 Mac 的 UI 元件庫。Windows 有自己的按鈕 (Button) 和核取方塊 (Checkbox)，Mac 也有自己的版本。

```php
interface Button { public function paint(): void; }
interface Checkbox { public function paint(): void; }

class WinButton implements Button { public function paint(): void { echo "Windows Button.\n"; } }
class MacButton implements Button { public function paint(): void { echo "Mac Button.\n"; } }

interface GUIFactory {
    public function createButton(): Button;
    public function createCheckbox(): Checkbox;
}

class WinFactory implements GUIFactory {
    public function createButton(): Button { return new WinButton(); }
    public function createCheckbox(): Checkbox { return new WinCheckbox(); }
}
```

## 6. Pseudocode (範例)

### PHP 範例

```php
<?php

namespace RefactoringGuru\AbstractFactory\Conceptual;

/**
 * The Abstract Factory interface declares a set of methods that return
 * different abstract products. These products are called a family and are
 * related by a high-level theme or concept. Products of one family are usually
 * able to collaborate among themselves. A family of products may have several
 * variants, but the products of one variant are incompatible with products of
 * another.
 * 
 * 抽象工廠介面宣告了一組回傳不同抽象產品的方法。這些產品被稱為一個系列，
 * 並由高階主題或概念相關聯。一個系列的產品通常能夠相互協作。
 * 一個系列的產品可以有多個變體，但一個變體的產品與另一個變體的產品不相容。
 */
interface AbstractFactory
{
    public function createProductA(): AbstractProductA;

    public function createProductB(): AbstractProductB;
}

/**
 * Concrete Factories produce a family of products that belong to a single
 * variant. The factory guarantees that resulting products are compatible. Note
 * that signatures of the Concrete Factory's methods return an abstract product,
 * while inside the method a concrete product is instantiated.
 * 
 * 具體工廠生產屬於單一變體的系列產品。工廠保證產出的產品是相容的。
 * 請注意，具體工廠方法的簽章回傳抽象產品，而在方法內部則實例化具體產品。
 */
class ConcreteFactory1 implements AbstractFactory
{
    public function createProductA(): AbstractProductA
    {
        return new ConcreteProductA1();
    }

    public function createProductB(): AbstractProductB
    {
        return new ConcreteProductB1();
    }
}

/**
 * Each Concrete Factory has a corresponding product variant.
 * 
 * 每個具體工廠都有對應的產品變體。
 */
class ConcreteFactory2 implements AbstractFactory
{
    public function createProductA(): AbstractProductA
    {
        return new ConcreteProductA2();
    }

    public function createProductB(): AbstractProductB
    {
        return new ConcreteProductB2();
    }
}

/**
 * Each distinct product of a product family should have a base interface. All
 * variants of the product must implement this interface.
 * 
 * 產品系列的每個不同產品都應有一個基礎介面。產品的所有變體都必須實作此介面。
 */
interface AbstractProductA
{
    public function usefulFunctionA(): string;
}

/**
 * Concrete Products are created by corresponding Concrete Factories.
 * 
 * 具體產品由對應的具體工廠建立。
 */
class ConcreteProductA1 implements AbstractProductA
{
    public function usefulFunctionA(): string
    {
        return "The result of the product A1.";
    }
}

class ConcreteProductA2 implements AbstractProductA
{
    public function usefulFunctionA(): string
    {
        return "The result of the product A2.";
    }
}

/**
 * Here's the the base interface of another product. All products can
 * interact with each other, but proper interaction is possible only between
 * products of the same concrete variant.
 * 
 * 這是另一個產品的基礎介面。所有產品都可以相互互動，
 * 但只有相同具體變體的產品之間才能進行正確的互動。
 */
interface AbstractProductB
{
    /**
     * Product B is able to do its own thing...
     * 
     * 產品 B 能夠做自己的事情...
     */
    public function usefulFunctionB(): string;

    /**
     * ...but it also can collaborate with the ProductA.
     *
     * The Abstract Factory makes sure that all products it creates are of the
     * same variant and thus, compatible.
     * 
     * ...但它也可以與產品 A 協作。
     * 抽象工廠確保它建立的所有產品都屬於相同的變體，因此是相容的。
     */
    public function anotherUsefulFunctionB(AbstractProductA $collaborator): string;
}

/**
 * Concrete Products are created by corresponding Concrete Factories.
 * 
 * 具體產品由對應的具體工廠建立。
 */
class ConcreteProductB1 implements AbstractProductB
{
    public function usefulFunctionB(): string
    {
        return "The result of the product B1.";
    }

    /**
     * The variant, Product B1, is only able to work correctly with the variant,
     * Product A1. Nevertheless, it accepts any instance of AbstractProductA as
     * an argument.
     * 
     * 變體產品 B1 僅能與變體產品 A1 正確配合。儘管如此，它接受 AbstractProductA 
     * 的任何實例作為參數。
     */
    public function anotherUsefulFunctionB(AbstractProductA $collaborator): string
    {
        $result = $collaborator->usefulFunctionA();

        return "The result of the B1 collaborating with the ({$result})";
    }
}

class ConcreteProductB2 implements AbstractProductB
{
    public function usefulFunctionB(): string
    {
        return "The result of the product B2.";
    }

    /**
     * The variant, Product B2, is only able to work correctly with the variant,
     * Product A2. Nevertheless, it accepts any instance of AbstractProductA as
     * an argument.
     * 
     * 變體產品 B2 僅能與變體產品 A2 正確配合。儘管如此，它接受 AbstractProductA 
     * 的任何實例作為參數。
     */
    public function anotherUsefulFunctionB(AbstractProductA $collaborator): string
    {
        $result = $collaborator->usefulFunctionA();

        return "The result of the B2 collaborating with the ({$result})";
    }
}

/**
 * The client code works with factories and products only through abstract
 * types: AbstractFactory and AbstractProduct. This lets you pass any factory or
 * product subclass to the client code without breaking it.
 * 
 * 客戶端程式碼僅透過抽象類型（AbstractFactory 和 AbstractProduct）與工廠和產品配合工作。
 * 這讓你可以將任何工廠或產品子類別傳遞給客戶端程式碼而不會使其損壞。
 */
function clientCode(AbstractFactory $factory)
{
    $productA = $factory->createProductA();
    $productB = $factory->createProductB();

    echo $productB->usefulFunctionB() . "\n";
    echo $productB->anotherUsefulFunctionB($productA) . "\n";
}

/**
 * The client code can work with any concrete factory class.
 * 
 * 客戶端程式碼可以與任何具體工廠類別配合工作。
 */
echo "Client: Testing client code with the first factory type:\n";
clientCode(new ConcreteFactory1());

echo "\n";

echo "Client: Testing the same client code with the second factory type:\n";
clientCode(new ConcreteFactory2());
```

### Python 範例

```python
from __future__ import annotations
from abc import ABC, abstractmethod


class AbstractFactory(ABC):
    """
    The Abstract Factory interface declares a set of methods that return
    different abstract products. These products are called a family and are
    related by a high-level theme or concept. Products of one family are usually
    able to collaborate among themselves. A family of products may have several
    variants, but the products of one variant are incompatible with products of
    another.
    
    抽象工廠介面宣告了一組回傳不同抽象產品的方法。這些產品被稱為一個系列，
    並由高階主題或概念相關聯。一個系列的產品通常能夠相互協作。
    """
    @abstractmethod
    def create_product_a(self) -> AbstractProductA:
        pass

    @abstractmethod
    def create_product_b(self) -> AbstractProductB:
        pass


class ConcreteFactory1(AbstractFactory):
    """
    Concrete Factories produce a family of products that belong to a single
    variant. The factory guarantees that resulting products are compatible. Note
    that signatures of the Concrete Factory's methods return an abstract product,
    while inside the method a concrete product is instantiated.
    
    具體工廠生產屬於單一變體的系列產品。工廠保證產出的產品是相容的。
    """

    def create_product_a(self) -> AbstractProductA:
        return ConcreteProductA1()

    def create_product_b(self) -> AbstractProductB:
        return ConcreteProductB1()


class ConcreteFactory2(AbstractFactory):
    """
    Each Concrete Factory has a corresponding product variant.
    
    每個具體工廠都有對應的產品變體。
    """

    def create_product_a(self) -> AbstractProductA:
        return ConcreteProductA2()

    def create_product_b(self) -> AbstractProductB:
        return ConcreteProductB2()


class AbstractProductA(ABC):
    """
    Each distinct product of a product family should have a base interface. All
    variants of the product must implement this interface.
    
    產品系列的每個不同產品都應有一個基礎介面。
    """

    @abstractmethod
    def useful_function_a(self) -> str:
        pass


"""
Concrete Products are created by corresponding Concrete Factories.

具體產品由對應的具體工廠建立。
"""


class ConcreteProductA1(AbstractProductA):
    def useful_function_a(self) -> str:
        return "The result of the product A1."


class ConcreteProductA2(AbstractProductA):
    def useful_function_a(self) -> str:
        return "The result of the product A2."


class AbstractProductB(ABC):
    """
    Here's the the base interface of another product. All products can
    interact with each other, but proper interaction is possible only between
    products of the same concrete variant.
    
    這是另一個產品的基礎介面。所有產品都可以相互互動。
    """
    @abstractmethod
    def useful_function_b(self) -> str:
        """
        Product B is able to do its own thing...
        """
        pass

    @abstractmethod
    def another_useful_function_b(self, collaborator: AbstractProductA) -> None:
        """
        ...but it also can collaborate with the ProductA.

        The Abstract Factory makes sure that all products it creates are of the
        same variant and thus, compatible.
        """
        pass


"""
Concrete Products are created by corresponding Concrete Factories.
"""


class ConcreteProductB1(AbstractProductB):
    def useful_function_b(self) -> str:
        return "The result of the product B1."

    """
    The variant, Product B1, is only able to work correctly with the variant,
    Product A1. Nevertheless, it accepts any instance of AbstractProductA as an
    argument.
    """

    def another_useful_function_b(self, collaborator: AbstractProductA):
        result = collaborator.useful_function_a()
        return f"The result of the B1 collaborating with the ({result})"


class ConcreteProductB2(AbstractProductB):
    def useful_function_b(self) -> str:
        return "The result of the product B2."

    def another_useful_function_b(self, collaborator: AbstractProductA):
        """
        The variant, Product B2, is only able to work correctly with the
        variant, Product A2. Nevertheless, it accepts any instance of
        AbstractProductA as an argument.
        """
        result = collaborator.useful_function_a()
        return f"The result of the B2 collaborating with the ({result})"


def client_code(factory: AbstractFactory) -> None:
    """
    The client code works with factories and products only through abstract
    types: AbstractFactory and AbstractProduct. This lets you pass any factory
    or product subclass to the client code without breaking it.
    
    客戶端程式碼僅透過抽象類型與工廠和產品配合工作。
    """
    product_a = factory.create_product_a()
    product_b = factory.create_product_b()

    print(f"{product_b.useful_function_b()}")
    print(f"{product_b.another_useful_function_b(product_a)}")


if __name__ == "__main__":
    """
    The client code can work with any concrete factory class.
    """
    print("Client: Testing client code with the first factory type:")
    client_code(ConcreteFactory1())

    print("\n")

    print("Client: Testing the same client code with the second factory type:")
    client_code(ConcreteFactory2())
```

## 7. Pros and Cons (優點和缺點)

**優點：**
*   你可以確保從工廠獲得的產品是彼此相容的。
*   你可以避免具體產品與客戶端程式碼之間的緊密耦合。
*   單一職責原則：你可以將產品建立程式碼提取到一個地方，使得程式碼更容易維護。
*   開閉原則：你可以在不修改現有客戶端程式碼的情況下引入新的產品系列。

**缺點：**
*   由於採用該模式需要引入許多新的介面和類別，程式碼可能會變得比以前更加複雜。
