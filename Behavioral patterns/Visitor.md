# 訪問者模式 (Visitor)

![訪問者模式](https://refactoring.guru/images/patterns/content/visitor/visitor-2x.png)

## 意圖 (Intent)

**訪問者**是一種行為設計模式，它能將演算法與其所作用的物件隔離開來。

---

## 問題 (Problem)

假設你正在開發一款地理資訊系統（GIS），其核心物件是表示各種地理特徵的類別，如點、線、面等。

現在，你需要為這些類別新增一個功能：將其數據導出為 XML 格式。你計畫在每個類別中新增一個 `export` 方法。但這會導致核心類別被與其無關的「導出邏輯」污染。而且，如果你以後又想新增一個導出為 JSON 的功能，你必須再次修改所有類別。

![問題示意圖](https://refactoring.guru/images/patterns/diagrams/visitor/problem1-1.5x.png)

---

## 解決方案 (Solution)

訪問者模式建議將新行為放入一個名為**訪問者**的獨立類別中，而不是試圖將其整合到現有的類別中。

原始物件（稱為**元素 Element**）現在僅需實作一個 `accept` 方法，該方法接收一個訪問者物件作為參數。在 `accept` 方法內部，元素會呼叫訪問者對應於該元素類別的方法。

這使用了**雙分派 (Double Dispatch)** 技術：
1.  用戶端呼叫元素物件的 `accept(visitor)`。
2.  元素物件呼叫訪問者的 `visitConcreteElement(this)`。
3.  訪問者根據 `this` 的具體類別執行對應的邏輯。

---

## 結構 (Structure)

![結構圖](https://refactoring.guru/images/patterns/diagrams/visitor/structure-en.png)

1.  **訪問者 (Visitor)**：介面宣告了一組訪問方法，這些方法分別對應於物件結構中的各個具體元素類別。
2.  **具體訪問者 (Concrete Visitors)**：為不同的具體元素類別實作演算法。
3.  **元素 (Element)**：介面宣告了一個 `accept` 方法，用於接受訪問者。
4.  **具體元素 (Concrete Elements)**：實作 `accept` 方法。

---

## 虛擬碼 (Pseudocode)

在本範例中，**訪問者**模式為幾何圖形層次結構添加了 XML 導出功能。

![訪問者模式虛擬碼範例](https://refactoring.guru/images/patterns/diagrams/visitor/example.png)

與其在每個圖形類別中直接實作導出邏輯，我們建立了一個專門負責導出的訪問者類別。當需要導出整個圖形列表時，我們只需將該訪問者傳遞給每個圖形。每個圖形會呼叫訪問者對應於其類別的方法（例如，圓形會呼叫「訪問圓形」方法），從而執行正確的導出行為。

```php
<?php

// 元素介面宣告了一個 `accept` 方法，
// 該方法接受基礎訪問者介面作為參數。
interface Shape
{
    public function move(int $x, int $y): void;
    public function draw(): void;
    public function accept(Visitor $v): void;
}

// 每個具體元素類別必須實作 `accept` 方法，
// 以便呼叫訪問者中對應於元素類別的方法。
class Dot implements Shape
{
    // ...

    // 注意，我們呼叫 `visitDot`，與當前類別名稱相對應。
    // 這樣，訪問者就能知道它所處理的元素類別。
    public function accept(Visitor $v): void
    {
        $v->visitDot($this);
    }
}

class Circle implements Shape
{
    // ...

    public function accept(Visitor $v): void
    {
        $v->visitCircle($this);
    }
}

class Rectangle implements Shape
{
    // ...

    public function accept(Visitor $v): void
    {
        $v->visitRectangle($this);
    }
}

class CompoundShape implements Shape
{
    // ...

    public function accept(Visitor $v): void
    {
        $v->visitCompoundShape($this);
    }
}

// 訪問者介面宣告了一組與元素類別對應的訪問方法。
// 訪問方法的簽名讓訪問者能識別它正在處理的元素的確切類別。
interface Visitor
{
    public function visitDot(Dot $d): void;
    public function visitCircle(Circle $c): void;
    public function visitRectangle(Rectangle $r): void;
    public function visitCompoundShape(CompoundShape $cs): void;
}

// 具體訪問者實作了相同演算法的多個版本，
// 可以與所有具體元素類別搭配使用。
//
// 當與組合模式（Composite tree）等複雜物件結構配合使用時，
// 你能從訪問者模式中獲得最大收益。
// 在這種情況下，在對結構中的各種物件執行訪問者方法時，
// 儲存演算法的一些中間狀態可能會有所幫助。
class XMLExportVisitor implements Visitor
{
    public function visitDot(Dot $d): void
    {
        // 匯出點的 ID 和中心座標。
    }

    public function visitCircle(Circle $c): void
    {
        // 匯出圓形的 ID、中心座標和半徑。
    }

    public function visitRectangle(Rectangle $r): void
    {
        // 匯出矩形的 ID、左上角座標、寬度和高度。
    }

    public function visitCompoundShape(CompoundShape $cs): void
    {
        // 匯出形狀的 ID 以及其子元素的 ID 列表。
    }
}

// 客戶端程式碼可以在任何元素集合上執行訪問者操作，
// 而無需了解它們的具體類別。
// accept 操作將呼叫導向訪問者物件中的適當操作。
class Application
{
    private array $allShapes = [];

    public function export(): void
    {
        $exportVisitor = new XMLExportVisitor();

        foreach ($this->allShapes as $shape) {
            $shape->accept($exportVisitor);
        }
    }
}

// 使用範例
$app = new Application();
$app->export();
```

---

## 適用範圍 (Applicability)

*   **當你需要對一個複雜物件結構（如物件樹）中的所有元素執行某些操作時。**
*   **當你想要清理輔助行為的業務邏輯時。**
    訪問者模式可以讓你在同一個類別中定義同一個演算法的多個版本，從而提高程式碼的專注度。
*   **當某個行為僅在類別層次結構中的某些類別中有意義，而在其他類別中無意義時。**

---

## 如何實現 (How to Implement)

1.  在訪問者介面中宣告一組「訪問」方法，每個方法對應一個程式中已有的具體元素類別。
2.  宣告元素介面。如果你正在處理一個已有的類別層次結構，可在該層次結構的基礎類別中添加抽象的「接受」方法。
3.  在所有具體元素類別中實作接受方法。這些方法必須將呼叫委派給訪問者物件中與當前類別對應的方法。
4.  元素類別應僅透過訪問者介面與其互動。
5.  針對每種無法在元素層次結構內實作的行為，建立一個具體訪問者類別並實作所有的訪問方法。
6.  客戶端建立訪問者物件，並透過接受方法將其傳遞給元素。

---

## 優缺點 (Pros and Cons)

| 優點 | 缺點 |
| :--- | :--- |
| ✓ **開閉原則**。你可以新增一個能與不同類別物件搭配工作的行為，而無需修改這些類別。 | ✗ 每次在元素層次結構中新增或刪除一個類別時，你都需要更新所有的訪問者。 |
| ✓ **單一職責原則**。可以將同一行為的多個版本集中到同一個類別中。 | ✗ 訪問者可能無法存取他們擬與之互動之元素的私有成員。 |
| ✓ 訪問者物件可以在與各種物件互動時收集一些有用的資訊。 | |

---

## 與其他模式的關係 (Relations with Other Patterns)

*   你可以將**訪問者**視為**命令模式 (Command)** 的加強版本，其演算法可對不同類別的多個物件執行。
*   你可以使用**訪問者**對整個**組合模式 (Composite)** 樹執行操作。
*   **訪問者**可以與**疊代器模式 (Iterator)** 配合使用，以遍歷複雜的數據結構並對其中的元素執行操作，即使這些元素具有不同的類別。

---

## 程式碼範例 (Code Examples)

### PHP 範例

#### 概念範例

```php
<?php

namespace RefactoringGuru\Visitor\Conceptual;

/**
 * 元件 (Component) 介面宣告了一個 `accept` 方法，該方法應將訪問者介面作為參數。
 */
interface Component
{
    public function accept(Visitor $visitor): void;
}

/**
 * 具體元件 (Concrete Components) 實作 `accept` 方法，該方法會呼叫與元件類別相對應的訪問者方法。
 */
class ConcreteComponentA implements Component
{
    /**
     * 注意，我們正在呼叫 `visitConcreteComponentA`，這與當前類別名稱相對應。
     * 這樣訪問者就能知道它正在與哪個元件類別合作。
     */
    public function accept(Visitor $visitor): void
    {
        $visitor->visitConcreteComponentA($this);
    }

    /**
     * 具體元件可能具有其基礎介面中不存在的特殊方法。
     * 訪問者仍然可以使用這些方法，因為它知道元件的具體類別。
     */
    public function exclusiveMethodOfConcreteComponentA(): string
    {
        return "A";
    }
}

class ConcreteComponentB implements Component
{
    /**
     * 同樣地：visitConcreteComponentB => ConcreteComponentB
     */
    public function accept(Visitor $visitor): void
    {
        $visitor->visitConcreteComponentB($this);
    }

    public function specialMethodOfConcreteComponentB(): string
    {
        return "B";
    }
}

/**
 * 訪問者 (Visitor) 介面宣告了一組訪問方法，這些方法與元件類別相對應。
 * 訪問方法的簽名允許訪問者確定它正在處理的元件的具體類別。
 */
interface Visitor
{
    public function visitConcreteComponentA(ConcreteComponentA $element): void;

    public function visitConcreteComponentB(ConcreteComponentB $element): void;
}

/**
 * 具體訪問者 (Concrete Visitors) 實作同一演算法的多個版本，並在所有具體元件類別上運作。
 */
class ConcreteVisitor1 implements Visitor
{
    public function visitConcreteComponentA(ConcreteComponentA $element): void
    {
        echo $element->exclusiveMethodOfConcreteComponentA() . " + ConcreteVisitor1\n";
    }

    public function visitConcreteComponentB(ConcreteComponentB $element): void
    {
        echo $element->specialMethodOfConcreteComponentB() . " + ConcreteVisitor1\n";
    }
}

class ConcreteVisitor2 implements Visitor
{
    public function visitConcreteComponentA(ConcreteComponentA $element): void
    {
        echo $element->exclusiveMethodOfConcreteComponentA() . " + ConcreteVisitor2\n";
    }

    public function visitConcreteComponentB(ConcreteComponentB $element): void
    {
        echo $element->specialMethodOfConcreteComponentB() . " + ConcreteVisitor2\n";
    }
}

/**
 * 用戶端程式碼可以在任何一組元件上運行任何訪問者，而無需了解它們的具體類別。
 */
function clientCode(array $components, Visitor $visitor)
{
    // ...
    foreach ($components as $component) {
        $component->accept($visitor);
    }
    // ...
}

$components = [
    new ConcreteComponentA(),
    new ConcreteComponentB(),
];

echo "Client: 透過相同的訪問者介面，可以使用所有的訪問者：\n";
$visitor1 = new ConcreteVisitor1();
clientCode($components, $visitor1);

echo "\n";

echo "Client: 它允許相同的用戶端程式碼與不同的訪問者類別一起工作：\n";
$visitor2 = new ConcreteVisitor2();
clientCode($components, $visitor2);
```

#### Output.txt: 執行結果

```text
Client: 透過相同的訪問者介面，可以使用所有的訪問者：
A + ConcreteVisitor1
B + ConcreteVisitor1

Client: 它允許相同的用戶端程式碼與不同的訪問者類別一起工作：
A + ConcreteVisitor2
B + ConcreteVisitor2
```

#### 實戰範例

此範例展示了如何使用訪問者模式來實作一個複雜的報表系統，該系統可以對不同類型的建築物（公司、住宅）進行各種分析（稅務分析、保險估價），而無需修改建築物類別。

```php
<?php

namespace RefactoringGuru\Visitor\RealWorld;

/**
 * 元件介面：建築物。
 */
interface Entity
{
    public function accept(Visitor $visitor): void;
}

/**
 * 具體元件：公司。
 */
class Company implements Entity
{
    private $employees;
    public function __construct(int $employees) { $this->employees = $employees; }
    public function getEmployees() { return $this->employees; }
    public function accept(Visitor $visitor): void { $visitor->visitCompany($this); }
}

/**
 * 具體元件：住宅。
 */
class Residential implements Entity
{
    private $residents;
    public function __construct(int $residents) { $this->residents = $residents; }
    public function getResidents() { return $this->residents; }
    public function accept(Visitor $visitor): void { $visitor->visitResidential($this); }
}

/**
 * 訪問者介面。
 */
interface Visitor
{
    public function visitCompany(Company $company): void;
    public function visitResidential(Residential $res): void;
}

/**
 * 具體訪問者：保險估價。
 */
class InsuranceVisitor implements Visitor
{
    public function visitCompany(Company $company): void { echo "公司保險報價：每位員工 100 元，共 " . ($company->getEmployees() * 100) . " 元。\n"; }
    public function visitResidential(Residential $res): void { echo "住宅保險報價：每位居民 50 元，共 " . ($res->getResidents() * 50) . " 元。\n"; }
}

/**
 * 測試。
 */
$entities = [
    new Company(100),
    new Residential(4)
];

$insurance = new InsuranceVisitor();

echo "保險報價報表：\n";
foreach ($entities as $entity) {
    $entity->accept($insurance);
}
```

#### Output.txt: 執行結果

```text
保險報價報表：
公司保險報價：每位員工 100 元，共 10000 元。
住宅保險報價：每位居民 50 元，共 200 元。
```

### Python 範例

#### 概念範例

```python
from __future__ import annotations
from abc import ABC, abstractmethod
from typing import List


class Component(ABC):
    """
    元件 (Component) 介面。
    """

    @abstractmethod
    def accept(self, visitor: Visitor) -> None:
        pass


class ConcreteComponentA(Component):
    """
    具體元件 A。
    """

    def accept(self, visitor: Visitor) -> None:
        visitor.visit_concrete_component_a(self)

    def exclusive_method_of_concrete_component_a(self) -> str:
        return "A"


class ConcreteComponentB(Component):
    """
    具體元件 B。
    """

    def accept(self, visitor: Visitor) -> None:
        visitor.visit_concrete_component_b(self)

    def special_method_of_concrete_component_b(self) -> str:
        return "B"


class Visitor(ABC):
    """
    訪問者 (Visitor) 介面。
    """

    @abstractmethod
    def visit_concrete_component_a(self, element: ConcreteComponentA) -> None:
        pass

    @abstractmethod
    def visit_concrete_component_b(self, element: ConcreteComponentB) -> None:
        pass


class ConcreteVisitor1(Visitor):
    def visit_concrete_component_a(self, element: ConcreteComponentA) -> None:
        print(f"{element.exclusive_method_of_concrete_component_a()} + ConcreteVisitor1")

    def visit_concrete_component_b(self, element: ConcreteComponentB) -> None:
        print(f"{element.special_method_of_concrete_component_b()} + ConcreteVisitor1")


class ConcreteVisitor2(Visitor):
    def visit_concrete_component_a(self, element: ConcreteComponentA) -> None:
        print(f"{element.exclusive_method_of_concrete_component_a()} + ConcreteVisitor2")

    def visit_concrete_component_b(self, element: ConcreteComponentB) -> None:
        print(f"{element.special_method_of_concrete_component_b()} + ConcreteVisitor2")


def client_code(components: List[Component], visitor: Visitor) -> None:
    for component in components:
        component.accept(visitor)


if __name__ == "__main__":
    components = [ConcreteComponentA(), ConcreteComponentB()]

    print("Client: 透過相同的訪問者介面，可以使用所有的訪問者：")
    visitor1 = ConcreteVisitor1()
    client_code(components, visitor1)

    print("\n")

    print("Client: 它允許相同的用戶端程式碼與不同的訪問者類別一起工作：")
    visitor2 = ConcreteVisitor2()
    client_code(components, visitor2)
```

#### Output.txt: 執行結果

```text
Client: 透過相同的訪問者介面，可以使用所有的訪問者：
A + ConcreteVisitor1
B + ConcreteVisitor1

Client: 它允許相同的用戶端程式碼與不同的訪問者類別一起工作：
A + ConcreteVisitor2
B + ConcreteVisitor2
```
