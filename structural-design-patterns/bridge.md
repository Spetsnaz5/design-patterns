# Bridge 設計模式

## 1. Intent (意圖)
橋接模式 (Bridge) 是一種結構型設計模式，它能將抽象部分與實作部分分離，使它們可以獨立地變化。

## 2. Problem (問題)
當一個類別需要沿著多個獨立維度（例如，形狀和顏色）進行擴展時，若僅使用繼承會導致子類別數量呈指數級增長，使得類別層次結構難以管理和擴展。

## 3. 如何實作 (How to Implement)
1.  **識別正交維度：** 找出獨立的概念，例如抽象/平台、領域/基礎設施、前端/後端或介面/實作。
2.  **定義抽象操作：** 確定客戶端所需的操作並在基礎抽象類別中定義它們。
3.  **定義實作介面：** 識別所有平台上可用的操作，並在通用實作介面中聲明抽象所需的操作。
4.  **創建具體實作：** 為每個平台創建遵循實作介面的具體實作類別。
5.  **在抽象中添加實作引用：** 在抽象類別中，為實作類型添加一個引用欄位，並將大部分工作委派給此引用物件。
6.  **創建精煉抽象（如果需要）：** 如果存在高層次邏輯的變體，則通過擴展基礎抽象類別來創建精煉抽象。
7.  **客戶端將抽象與實作關聯：** 客戶端程式碼將實作物件傳遞給抽象的建構函數以將它們連結起來，然後只與抽象物件互動。

## 4. Structure (物件結構)

```text
+-----------------------+           +-----------------------+
|      Abstraction      |           |<<interface>>          |
+-----------------------+           |    Implementation     |
| - imp: Implementation |---------->| + method1()           |
+-----------------------+           | + method2()           |
| + feature1()          |           +-----------+-----------+
| + feature2()          |                       ^
+-----------+-----------+                       |
            ^                       +-----------+-----------+
            |                       | ConcreteImplementation|
+-----------+-----------+           +-----------------------+
|  RefinedAbstraction   |           | + method1()           |
+-----------------------+           +-----------------------+
```

**詳細解說：**
1.  **Abstraction (抽象部分)**：提供高層控制邏輯，依賴於實作物件。
2.  **Implementation (實作部分)**：為所有具體實作宣告通用介面。抽象部分僅能透過這裡宣告的方法與實作物件通訊。
3.  **Concrete Implementations (具體實作)**：包含特定平台的程式碼。
4.  **Refined Abstractions (精煉抽象)**：提供控制邏輯的變體。

## 5. Applicability (適用性)
當大型類別擁有多種功能變體時，橋接模式有助於將其拆分為獨立的類別層次結構，從而簡化維護並減少錯誤。該模式允許在運行時通過簡單地為欄位賦予新值來替換抽象內部實作物件。

### 使用場景範例 (PHP)

**場景一：不同平台的遠端控制器**
控制器（抽象）與裝置（實作）分離。

```php
interface Device { public function enable(); public function setVolume(int $v); }
class Tv implements Device { public function enable() { echo "TV ON\n"; } public function setVolume(int $v) { } }

class Remote {
    protected $device;
    public function __construct(Device $d) { $this->device = $d; }
    public function toggle() { $this->device->enable(); }
}
```

## 6. Pseudocode (範例)

### PHP 範例

```php
<?php

namespace RefactoringGuru\Bridge\Conceptual;

/**
 * The Abstraction defines the interface for the "control" part of the two class
 * hierarchies. It maintains a reference to an object of the Implementation
 * hierarchy and delegates all of the real work to this object.
 * 
 * 抽象部分定義了兩個類別層次結構中「控制」部分的介面。它維護一個指向實作層次結構
 * 物件的引用，並將所有實際工作委派給該物件。
 */
class Abstraction
{
    /**
     * @var Implementation
     */
    protected $implementation;

    public function __construct(Implementation $implementation)
    {
        $this->implementation = $implementation;
    }

    public function operation(): string
    {
        return "Abstraction: Base operation with:\n" .
            $this->implementation->operationImplementation();
    }
}

/**
 * You can extend the Abstraction without changing the Implementation classes.
 * 
 * 你可以在不更改實作類別的情況下擴充抽象部分。
 */
class ExtendedAbstraction extends Abstraction
{
    public function operation(): string
    {
        return "ExtendedAbstraction: Extended operation with:\n" .
            $this->implementation->operationImplementation();
    }
}

/**
 * The Implementation defines the interface for all implementation classes. It
 * doesn't have to match the Abstraction's interface. In fact, the two
 * interfaces can be entirely different.
 * 
 * 實作部分為所有實作類別定義介面。
 */
interface Implementation
{
    public function operationImplementation(): string;
}

/**
 * Each Concrete Implementation corresponds to a specific platform and
 * implements the Implementation interface using that platform's API.
 * 
 * 每個具體實作都對應於特定平台。
 */
class ConcreteImplementationA implements Implementation
{
    public function operationImplementation(): string
    {
        return "ConcreteImplementationA: Here's the result on the platform A.\n";
    }
}

class ConcreteImplementationB implements Implementation
{
    public function operationImplementation(): string
    {
        return "ConcreteImplementationB: Here's the result on the platform B.\n";
    }
}

/**
 * The client code should be able to work with any pre-configured abstraction-
 * implementation combination.
 * 
 * 客戶端程式碼應能與任何預先配置的抽象-實作組合配合工作。
 */
function clientCode(Abstraction $abstraction)
{
    // ...
    echo $abstraction->operation();
    // ...
}

$implementation = new ConcreteImplementationA();
$abstraction = new Abstraction($implementation);
clientCode($abstraction);

echo "\n";

$implementation = new ConcreteImplementationB();
$abstraction = new ExtendedAbstraction($implementation);
clientCode($abstraction);
```

### Python 範例

```python
from __future__ import annotations
from abc import ABC, abstractmethod


class Abstraction:
    """
    The Abstraction defines the interface for the "control" part of the two
    class hierarchies.
    """

    def __init__(self, implementation: Implementation) -> None:
        self.implementation = implementation

    def operation(self) -> str:
        return (f"Abstraction: Base operation with:\n"
                f"{self.implementation.operation_implementation()}")


class ExtendedAbstraction(Abstraction):
    """
    You can extend the Abstraction without changing the Implementation classes.
    """

    def operation(self) -> str:
        return (f"ExtendedAbstraction: Extended operation with:\n"
                f"{self.implementation.operation_implementation()}")


class Implementation(ABC):
    """
    The Implementation defines the interface for all implementation classes.
    """

    @abstractmethod
    def operation_implementation(self) -> str:
        pass


class ConcreteImplementationA(Implementation):
    def operation_implementation(self) -> str:
        return "ConcreteImplementationA: Here's the result on the platform A."


class ConcreteImplementationB(Implementation):
    def operation_implementation(self) -> str:
        return "ConcreteImplementationB: Here's the result on the platform B."


def client_code(abstraction: Abstraction) -> None:
    """
    The client code should be able to work with any pre-configured abstraction-
    implementation combination.
    """

    # ...

    print(abstraction.operation(), end="")

    # ...


if __name__ == "__main__":
    implementation = ConcreteImplementationA()
    abstraction = Abstraction(implementation)
    client_code(abstraction)

    print("\n")

    implementation = ConcreteImplementationB()
    abstraction = ExtendedAbstraction(implementation)
    client_code(abstraction)
```

## 7. Pros and Cons (優點和缺點)

**優點：**
*   你可以建立與平台無關的類別與程式。
*   客戶端代碼僅與高層次的抽象部分進行互動，不會接觸到平台的詳細實作。
*   開閉原則：你可以獨立地新增抽象部分與實作部分。

**缺點：**
*   對高度內聚的類別使用該模式可能會讓程式碼變得更加複雜。
