# Composite 設計模式

## 1. Intent (意圖)
組合模式 (Composite) 是一種結構型設計模式，你可以將物件組合成樹狀結構，並且能像使用獨立物件一樣使用它們。

## 2. Problem (問題)
![composite-problem](../images/composite-problem.png)
當應用程式的核心模型可以表示為樹狀結構時，使用複合模式才有意義。例如，一個訂單可能包含多個產品和箱子，箱子裡又可以有產品或其他箱子，形成一個複雜的巢狀結構。直接計算這種訂單的總價會非常複雜，因為需要處理不同類型的物件、巢狀層級等細節，使得直接方法難以實作。

## 3. 如何實作 (How to Implement)
1.  確保應用程式的核心模型能以樹狀結構表示，並將其分解為簡單元素和容器。容器必須能包含簡單元素和其他容器。
2.  宣告一個組件介面，其中包含對簡單和複雜組件都有意義的方法。
3.  建立一個葉子類別來表示簡單元素，程式中可以有多個不同的葉子類別。
4.  建立一個容器類別來表示複雜元素，並在其中提供一個陣列欄位，用於儲存子元素的引用。該陣列必須能儲存葉子和容器，因此應宣告為組件介面類型。
5.  實作組件介面中的方法時，容器應將大部分工作委派給其子元素。
6.  最後，在容器中定義新增和移除子元素的方法。

## 4. Structure (物件結構)

```text
+-----------------------+
|  Component (abstract) |
+-----------------------+
| + execute()           |
+-----------+-----------+
            ^
            |
    +-------+-------+
    |               |
+-----------+   +-----------+
|   Leaf    |   | Composite |
+-----------+   +-----------+
| + execute()|  | - children|
+-----------+   +-----------+
                | + add()   |
                | + remove()|
                | + execute()|
                +-----------+
```

**詳細解說：**
1.  **Component (組件介面)**：描述了樹中簡單項目和複雜項目共有的操作。
2.  **Leaf (葉子)**：是樹的基本元素，不包含子項目。
3.  **Composite (組合/容器)**：是包含子項目（葉子或其他組合）的項目。組合物件不知道其子項目的具體類別，它僅透過組件介面與子項目互動。
4.  **Client (客戶端)**：透過組件介面與所有項目互動。

## 5. Applicability (適用性)
當您需要實作樹狀物件結構時，可以使用組合模式。它提供了兩種基本元素類型：簡單的葉子節點和複雜的容器節點，它們共享一個共同的介面。容器可以包含葉子節點和其他容器，從而建構出巢狀的遞迴物件結構。當你希望客戶端程式碼能夠統一處理簡單和複雜元素時，也適用此模式。

### 使用場景範例 (PHP)

**場景一：檔案系統**
檔案 (Leaf) 與目錄 (Composite) 共享大小計算方法。

```php
interface FileSystem { public function getSize(): int; }
class File implements FileSystem { public function getSize(): int { return 100; } }
class Folder implements FileSystem {
    private $children = [];
    public function add(FileSystem $f) { $this->children[] = $f; }
    public function getSize(): int {
        $total = 0;
        foreach ($this->children as $child) $total += $child->getSize();
        return $total;
    }
}
```

## 6. Pseudocode (範例)

### PHP 範例

```php
<?php

namespace RefactoringGuru\Composite\Conceptual;

/**
 * The base Component class declares common operations for both simple and
 * complex objects of a composition.
 * 
 * 基礎組件類別為組合中的簡單和複雜物件宣告通用操作。
 */
abstract class Component
{
    /**
     * @var Component
     */
    protected $parent;

    public function setParent(Component $parent)
    {
        $this->parent = $parent;
    }

    public function getParent(): Component
    {
        return $this->parent;
    }

    public function add(Component $component): void { }

    public function remove(Component $component): void { }

    public function isComposite(): bool
    {
        return false;
    }

    abstract public function operation(): string;
}

/**
 * The Leaf class represents the end objects of a composition. A leaf can't have
 * any children.
 * 
 * Leaf 類別代表組合的終端物件。葉子不能有任何子項。
 */
class Leaf extends Component
{
    public function operation(): string
    {
        return "Leaf";
    }
}

/**
 * The Composite class represents the complex components that may have children.
 * 
 * Composite 類別代表可能有子項的複雜組件。
 */
class Composite extends Component
{
    /**
     * @var \SplObjectStorage
     */
    protected $children;

    public function __construct()
    {
        $this->children = new \SplObjectStorage();
    }

    public function add(Component $component): void
    {
        $this->children->attach($component);
        $component->setParent($this);
    }

    public function remove(Component $component): void
    {
        $this->children->detach($component);
        $component->setParent(null);
    }

    public function isComposite(): bool
    {
        return true;
    }

    public function operation(): string
    {
        $results = [];
        foreach ($this->children as $child) {
            $results[] = $child->operation();
        }

        return "Branch(" . implode("+", $results) . ")";
    }
}

function clientCode(Component $component)
{
    echo "RESULT: " . $component->operation();
}

$simple = new Leaf();
$tree = new Composite();
$branch1 = new Composite();
$branch1->add(new Leaf());
$branch1->add(new Leaf());
$tree->add($branch1);
clientCode($tree);
```

### Python 範例

```python
from __future__ import annotations
from abc import ABC, abstractmethod
from typing import List


class Component(ABC):
    """
    The base Component class declares common operations for both simple and
    complex objects of a composition.
    """

    @property
    def parent(self) -> Component:
        return self._parent

    @parent.setter
    def parent(self, parent: Component):
        self._parent = parent

    def add(self, component: Component) -> None:
        pass

    def remove(self, component: Component) -> None:
        pass

    def is_composite(self) -> bool:
        return False

    @abstractmethod
    def operation(self) -> str:
        pass


class Leaf(Component):
    def operation(self) -> str:
        return "Leaf"


class Composite(Component):
    def __init__(self) -> None:
        self._children: List[Component] = []

    def add(self, component: Component) -> None:
        self._children.append(component)
        component.parent = self

    def remove(self, component: Component) -> None:
        self._children.remove(component)
        component.parent = None

    def is_composite(self) -> bool:
        return True

    def operation(self) -> str:
        results = []
        for child in self._children:
            results.append(child.operation())
        return f"Branch({'+'.join(results)})"


def client_code(component: Component) -> None:
    print(f"RESULT: {component.operation()}", end="")


if __name__ == "__main__":
    simple = Leaf()
    tree = Composite()
    branch1 = Composite()
    branch1.add(Leaf())
    branch1.add(Leaf())
    tree.add(branch1)
    client_code(tree)
```

## 7. Pros and Cons (優點和缺點)

**優點：**
*   你可以利用多型與遞迴機制更方便地使用複雜的樹狀結構。
*   開閉原則：你可以在不修改現有代碼的情況下，在程式中引入新類型的元素。

**缺點：**
*   對於功能差異較大的類別，提供通用介面可能會變得困難。
