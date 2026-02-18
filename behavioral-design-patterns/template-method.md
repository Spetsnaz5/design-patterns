# Template Method 設計模式

## 1. Intent (意圖)
![template-method](../images/template-method.png)
範本方法模式 (Template Method) 是一種行為設計模式，它在父類別中定義了一個演算法的框架，但允許子類別在不修改結構的情況下重寫演算法的特定步驟。

## 2. Problem (問題)
當處理多種資料格式時，應用程式常會產生大量重複的資料處理與分析程式碼。此外，客戶端程式碼可能需要複雜的條件判斷來選擇正確的處理物件，這可以透過共同介面或基礎類別來簡化。

## 3. 如何實作 (How to Implement)
首先，將目標演算法分解為步驟，區分共同與獨特部分。接著，建立一個抽象基礎類別，定義模板方法和代表演算法步驟的抽象方法，並在模板方法中設定演算法結構。考慮加入「掛鉤」(hooks) 作為擴展點。最後，為每種演算法變體建立具體子類別，實作抽象步驟並可選擇性地覆寫其他步驟。

## 4. Structure (物件結構)

```text
+-----------------------+
|AbstractClass(abstract)|
+-----------------------+
| + templateMethod()    |
| # step1()             |
| # step2()             |
| # step3()             |
| # hook()              |
+-----------+-----------+
            ^
            |
+-----------+-----------+
|    ConcreteClass      |
+-----------------------+
| # step2()             |
| # step3()             |
+-----------------------+
```

**詳細解說：**
1.  **Abstract Class (抽象類別)**：宣告作為演算法步驟的方法，以及按特定順序呼叫這些方法的實際範本方法。步驟可以宣告為抽象類型，也可以提供一些預設實作。
2.  **Concrete Class (具體類別)**：可以重寫所有步驟，但不能重寫範本方法本身。

## 5. Applicability (適用性)
當您希望客戶端僅能擴展演算法的特定步驟而非整個演算法結構時，可使用此模式。它也適用於多個類別包含相似演算法但有細微差異的情況，有助於消除重複程式碼並將共同步驟提升至父類別。

### 使用場景範例 (PHP)

**場景一：資料探勘應用**
流程：開啟檔案 -> 萃取資料 -> 解析 -> 關閉檔案。

```php
abstract class DataMiner {
    public final function mine($path) {
        $this->openFile($path);
        $this->extractData();
        $this->parseData();
        $this->closeFile();
    }
    protected function openFile($path) { echo "Opening $path\n"; }
    abstract protected function extractData();
    abstract protected function parseData();
    protected function closeFile() { echo "Closing file\n"; }
}
```

## 6. Pseudocode (範例)

### PHP 範例

```php
<?php

namespace RefactoringGuru\TemplateMethod\Conceptual;

/**
 * The Abstract Class defines a template method that contains a skeleton of some
 * algorithm, composed of calls to (usually) abstract primitive operations.
 */
abstract class AbstractClass
{
    /**
     * The template method defines the skeleton of an algorithm.
     */
    public final function templateMethod(): void
    {
        $this->baseOperation1();
        $this->requiredOperations1();
        $this->baseOperation2();
        $this->hook1();
        $this->requiredOperation2();
        $this->baseOperation3();
        $this->hook2();
    }

    protected function baseOperation1(): void { echo "AbstractClass: work\n"; }
    protected function baseOperation2(): void { echo "AbstractClass: subclasses override\n"; }
    protected function baseOperation3(): void { echo "AbstractClass: core work\n"; }

    abstract protected function requiredOperations1(): void;
    abstract protected function requiredOperation2(): void;

    protected function hook1(): void { }
    protected function hook2(): void { }
}

class ConcreteClass1 extends AbstractClass
{
    protected function requiredOperations1(): void { echo "ConcreteClass1: Implemented 1\n"; }
    protected function requiredOperation2(): void { echo "ConcreteClass1: Implemented 2\n"; }
}

class ConcreteClass2 extends AbstractClass
{
    protected function requiredOperations1(): void { echo "ConcreteClass2: Implemented 1\n"; }
    protected function requiredOperation2(): void { echo "ConcreteClass2: Implemented 2\n"; }
    protected function hook1(): void { echo "ConcreteClass2: Overridden Hook1\n"; }
}

function clientCode(AbstractClass $class) { $class->templateMethod(); }

clientCode(new ConcreteClass1());
clientCode(new ConcreteClass2());
```

### Python 範例

```python
from abc import ABC, abstractmethod


class AbstractClass(ABC):
    def template_method(self) -> None:
        self.base_operation1()
        self.required_operations1()
        self.base_operation2()
        self.hook1()
        self.required_operations2()
        self.base_operation3()
        self.hook2()

    def base_operation1(self) -> None: print("AbstractClass: work")
    def base_operation2(self) -> None: print("AbstractClass: subclasses override")
    def base_operation3(self) -> None: print("AbstractClass: core work")

    @abstractmethod
    def required_operations1(self) -> None: pass

    @abstractmethod
    def required_operations2(self) -> None: pass

    def hook1(self) -> None: pass
    def hook2(self) -> None: pass


class ConcreteClass1(AbstractClass):
    def required_operations1(self) -> None: print("ConcreteClass1: Implemented 1")
    def required_operations2(self) -> None: print("ConcreteClass1: Implemented 2")


class ConcreteClass2(AbstractClass):
    def required_operations1(self) -> None: print("ConcreteClass2: Implemented 1")
    def required_operations2(self) -> None: print("ConcreteClass2: Implemented 2")
    def hook1(self) -> None: print("ConcreteClass2: Overridden Hook1")


if __name__ == "__main__":
    ConcreteClass1().template_method()
    print("")
    ConcreteClass2().template_method()
```

## 7. Pros and Cons (優點和缺點)

**優點：**
*   你可以讓客戶端僅重寫演算法中的特定部分，使得演算法的其他部分不受到影響。
*   你可以將重複的程式碼提取到父類別中。

**缺點：**
*   部分客戶端可能會受到演算法框架的限制。
*   透過子類別抑制預設步驟實作可能會違反里氏替換原則。
*   範本方法中的步驟越多，其維護工作就越困難。
