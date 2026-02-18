# Visitor 設計模式

## 1. Intent (意圖)
![visitor](../images/visitor.png)
訪問者模式 (Visitor) 是一種行為設計模式，它能將演算法與其所作用的物件隔離開來。

## 2. Problem (問題)
當需要為現有複雜物件結構（如地理資訊圖）添加新行為（例如匯出為 XML）時，若不修改這些物件的核心類別，會面臨挑戰。修改現有類別可能引入錯誤、違反單一職責原則，並因頻繁的需求變更而導致不斷修改。對於大量物件類型，直接的方法重載或使用 `instanceof` 進行類型檢查會變得笨重且難以管理。

## 3. 如何實作 (How to Implement)
1. **宣告造訪者介面：** 為程式中每個具體元素類別宣告一個包含「造訪 (visiting)」方法的 `Visitor` 介面。
2. **宣告元素介面：** 在基礎 `Element` 介面（或現有層次結構的基礎類別）中添加一個抽象的 `accept` 方法，該方法接受一個 `Visitor` 物件作為參數。
3. **實作具體元素：** 在每個具體元素類別中實作 `accept` 方法。此方法應簡單地將呼叫重新導向到傳入的 `Visitor` 物件中與當前元素類別相符的造訪方法，並將 `this`（當前元素）作為參數傳遞。
4. **實作具體造訪者：** 對於每個新行為，建立一個具體的 `Visitor` 類別並實作 `Visitor` 介面中定義的所有造訪方法。
5. **客戶端：** 客戶端建立 `Visitor` 物件，並透過元素的 `accept` 方法將其傳遞給元素。
6. **存取私有成員：** 如果造訪者需要存取元素的私有成員，可以考慮將這些成員設為公開（違反封裝），或者如果程式語言支援巢狀類別，則將造訪者類別巢狀於元素類別中。

## 4. Structure (物件結構)

```text
+-----------------------+           +-----------------------+
|<<interface>>Visitor   |           |<<interface>>Element   |
+-----------------------+           +-----------------------+
| + visitA(ElementA)    |           | + accept(v: Visitor)  |
| + visitB(ElementB)    |           +-----------+-----------+
+-----------+-----------+                       ^
            ^                                   |
            |                       +-----------+-----------+
+-----------+-----------+           |    ConcreteElement    |
|    ConcreteVisitor    |           +-----------------------+
+-----------------------+           | + accept(v: Visitor)  |
| + visitA(ElementA)    |           +-----------+-----------+
| + visitB(ElementB)    |
+-----------------------+
```

**詳細解說：**
1.  **Visitor (造訪者介面)**：宣告了一系列以物件結構中具體元素為參數的造訪方法。
2.  **Concrete Visitor (具體造訪者)**：為不同的具體元素類別實作了相同的行為的多個版本。
3.  **Element (元素介面)**：宣告了一個「接收 (accept)」造訪者的方法。
4.  **Concrete Element (具體元素)**：實作接收方法。該方法的目的是根據當前元素類別，將呼叫委派給相應的造訪者方法。
5.  **Client (客戶端)**：通常表示一個集合或一些複雜物件。

## 5. Applicability (適用性)
在以下情況使用造訪者模式：
1. 需要對具有不同類別的複雜物件結構（例如樹或圖）中的所有元素執行操作。
2. 希望將輔助行為從主要類別的核心業務邏輯中分離出來，使主要類別更專注於其主要職責。
3. 某個行為僅對類別層次結構中的部分類別有意義，允許您只實作必要的造訪方法，而將其他方法留空。

### 使用場景範例 (PHP)

**場景一：地圖匯出工具**
節點：城市、工業區。造訪者：XML 匯出、JSON 匯出。

```php
interface Visitor { public function visitCity(City $c); public function visitIndustry(Industry $i); }
interface Entity { public function accept(Visitor $v); }

class City implements Entity { public function accept(Visitor $v) { $v->visitCity($this); } }
class Industry implements Entity { public function accept(Visitor $v) { $v->visitIndustry($this); } }
```

## 6. Pseudocode (範例)

### PHP 範例

```php
<?php

namespace RefactoringGuru\Visitor\Conceptual;

/**
 * The Component interface declares an `accept` method that should take the base
 * visitor interface as an argument.
 */
interface Component
{
    public function accept(Visitor $visitor): void;
}

class ConcreteComponentA implements Component
{
    public function accept(Visitor $visitor): void { $visitor->visitConcreteComponentA($this); }
    public function exclusiveMethodOfConcreteComponentA(): string { return "A"; }
}

class ConcreteComponentB implements Component
{
    public function accept(Visitor $visitor): void { $visitor->visitConcreteComponentB($this); }
    public function specialMethodOfConcreteComponentB(): string { return "B"; }
}

interface Visitor
{
    public function visitConcreteComponentA(ConcreteComponentA $element): void;
    public function visitConcreteComponentB(ConcreteComponentB $element): void;
}

class ConcreteVisitor1 implements Visitor
{
    public function visitConcreteComponentA(ConcreteComponentA $element): void { echo $element->exclusiveMethodOfConcreteComponentA() . " + Visitor1\n"; }
    public function visitConcreteComponentB(ConcreteComponentB $element): void { echo $element->specialMethodOfConcreteComponentB() . " + Visitor1\n"; }
}

$components = [new ConcreteComponentA(), new ConcreteComponentB()];
$visitor = new ConcreteVisitor1();
foreach ($components as $c) $c->accept($visitor);
```

### Python 範例

```python
from __future__ import annotations
from abc import ABC, abstractmethod
from typing import List


class Component(ABC):
    @abstractmethod
    def accept(self, visitor: Visitor) -> None:
        pass


class ConcreteComponentA(Component):
    def accept(self, visitor: Visitor) -> None: visitor.visit_concrete_component_a(self)
    def exclusive_method_of_concrete_component_a(self) -> str: return "A"


class ConcreteComponentB(Component):
    def accept(self, visitor: Visitor): visitor.visit_concrete_component_b(self)
    def special_method_of_concrete_component_b(self) -> str: return "B"


class Visitor(ABC):
    @abstractmethod
    def visit_concrete_component_a(self, element: ConcreteComponentA) -> None: pass
    @abstractmethod
    def visit_concrete_component_b(self, element: ConcreteComponentB) -> None: pass


class ConcreteVisitor1(Visitor):
    def visit_concrete_component_a(self, element: ConcreteComponentA) -> None:
        print(f"{element.exclusive_method_of_concrete_component_a()} + Visitor1")
    def visit_concrete_component_b(self, element: ConcreteComponentB) -> None:
        print(f"{element.special_method_of_concrete_component_b()} + Visitor1")


if __name__ == "__main__":
    components = [ConcreteComponentA(), ConcreteComponentB()]
    visitor = ConcreteVisitor1()
    for component in components:
        component.accept(visitor)
```

## 7. Pros and Cons (優點和缺點)

**優點：**
*   開閉原則：你可以引入在不同類別的物件上執行的行為，且無需修改這些類別。
*   單一職責原則：你可以將同一行為的多個版本移到同一個類別中。
*   造訪者物件可以在與各種物件互動時收集一些有用的資訊。

**缺點：**
*   每次在元素層次結構中新增或移除一個類別時，你都要更新所有的造訪者。
*   在造訪者同各個元素互動時，它們可能沒有存取元素私有成員的必要權限。
