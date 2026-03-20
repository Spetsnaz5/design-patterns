# 組合模式 (Composite)

![組合模式](https://refactoring.guru/images/patterns/content/composite/composite.png)

## 意圖 (Intent)

**組合**是一種結構型設計模式，你可以使用它將物件組合成樹狀結構，並且能像使用獨立物件一樣使用它們。

---

## 問題 (Problem)

如果應用程式的核心模型可以用樹狀結構表示，在這種情況下使用組合模式會非常有用。

例如，假設你有兩種類型的物件：`Products` (商品) 和 `Boxes` (盒子)。一個盒子中可以包含多個商品以及幾個較小的盒子。這些小盒子中同樣可以包含一些商品或更小的盒子，依此類推。

假設你希望在這些盒子的基礎上開發一個訂單系統。訂單中包含沒有包裝的簡單商品，也包含裝滿商品的盒子……以及其他盒子。此時，你該如何計算訂單的總價格呢？

![問題示意圖](https://refactoring.guru/images/patterns/diagrams/composite/problem-en.png)

直接方法是：打開所有盒子，計算所有商品的總價格，然後再加上盒子的價格。但這在程式中很難實現，因為你必須事先知道盒子和商品的類別、盒子的層次結構等。這會導致程式碼與具體類別緊密耦合。

---

## 解決方案 (Solution)

組合模式建議介由一個通用的介面來與商品和盒子進行互動，該介面宣告了一個計算價格的方法。

那麼該方法如何運作呢？對於商品，它直接返回商品價格。對於盒子，它遍歷盒子中的所有項目，詢問每個項目的價格（如果項目是小盒子，則遞迴呼叫其計算價格方法），最後返回總和。

![解決方案示意圖](https://refactoring.guru/images/patterns/content/composite/composite-comic-1-en-1.5x.png)

這種方式最大的優點在於，你無需關心樹中項目的具體類別。你不必了解項目是簡單的商品還是複雜的盒子。你只需透過通用介面呼叫方法即可。當呼叫方法時，物件會沿著樹結構傳遞請求。

---

## 結構 (Structure)

![結構圖](https://refactoring.guru/images/patterns/diagrams/composite/structure-en.png)

1.  **元件 (Component)**：介面描述了樹中簡單項目和複雜項目的共有操作。
2.  **葉節點 (Leaf)**：是樹的基本元素，不包含子項目。通常，葉節點會完成大部分實際工作，因為它們沒有人可以委派任務。
3.  **容器 (Container / Composite)**：是包含子項目（葉節點或其他容器）的元件。容器不知道其子項目的具體類別，它僅透過元件介面與子項目互動。
4.  **用戶端 (Client)**：透過元件介面與所有項目互動。因此，用戶端能以相同方式與樹中簡單或複雜的項目進行通訊。

---

## 虛擬碼 (Pseudocode)

此範例展示了如何使用**組合**模式來開發一個幾何圖形編輯器，其中包含簡單形狀以及多個形狀組成的複合形狀。

![組合模式虛擬碼範例](https://refactoring.guru/images/patterns/diagrams/composite/example.png)

所有的圖形元件都遵循一個通用的繪製介面。客戶端程式碼可以像操作簡單的點或圓一樣，來操作包含多個子元件的複合圖形。由於複合圖形類別會遞迴地將繪製請求傳遞給其所有子元件，整個圖形樹都能以統一的方式被渲染。

```php
<?php

// 元件介面宣告組合中所有簡單和複雜物件的共同操作。
interface Graphic
{
    public function move(int $x, int $y): void;
    public function draw(): void;
}

// 葉節點類別代表組合中的末端物件。
// 葉節點物件不能有子物件。
// 通常，葉節點執行實際工作，而複合物件只委派給子元件。
class Dot implements Graphic
{
    protected int $x;
    protected int $y;

    public function __construct(int $x, int $y)
    {
        $this->x = $x;
        $this->y = $y;
    }

    public function move(int $x, int $y): void
    {
        $this->x += $x;
        $this->y += $y;
    }

    public function draw(): void
    {
        // 在 X、Y 座標繪製一個點。
    }
}

// 所有元件類別都可以繼承其他元件。
class Circle extends Dot
{
    private int $radius;

    public function __construct(int $x, int $y, int $radius)
    {
        parent::__construct($x, $y);
        $this->radius = $radius;
    }

    public function draw(): void
    {
        // 在 X、Y 座標以半徑 R 繪製一個圓形。
    }
}

// 複合類別代表可能有子元件的複雜元件。
// 複合物件通常將實際工作委派給其子元件，然後「匯總」結果。
class CompoundGraphic implements Graphic
{
    private array $children = [];

    // 複合物件可以向其子列表中添加或刪除其他元件（簡單或複雜）。
    public function add(Graphic $child): void
    {
        // 將子元件加入子陣列。
        $this->children[] = $child;
    }

    public function remove(Graphic $child): void
    {
        // 從子陣列中移除子元件。
        $this->children = array_filter(
            $this->children,
            fn($c) => $c !== $child
        );
    }

    public function move(int $x, int $y): void
    {
        foreach ($this->children as $child) {
            $child->move($x, $y);
        }
    }

    // 複合元件以特定方式執行主要邏輯。
    // 它遞迴遍歷所有子元件，收集並匯總其結果。
    // 由於複合元件的子元件也會將這些呼叫傳遞給自己的子元件，
    // 最終整個物件樹都會被遍歷。
    public function draw(): void
    {
        // 1. 對每個子元件：
        //    - 繪製元件。
        //    - 更新邊界矩形。
        // 2. 使用邊界座標繪製虛線矩形。
    }
}

// 客戶端程式碼透過基礎介面與所有元件互動。
// 這樣，客戶端程式碼既能支援簡單的葉節點，也能支援複雜的複合物件。
class ImageEditor
{
    private CompoundGraphic $all;

    public function load(): void
    {
        $this->all = new CompoundGraphic();
        $this->all->add(new Dot(1, 2));
        $this->all->add(new Circle(5, 3, 10));
        // ...
    }

    // 將選取的元件合併為一個複合元件。
    public function groupSelected(array $components): void
    {
        $group = new CompoundGraphic();
        foreach ($components as $component) {
            $group->add($component);
            $this->all->remove($component);
        }
        $this->all->add($group);
        // 所有元件都將被繪製。
        $this->all->draw();
    }
}

// 使用範例
$editor = new ImageEditor();
$editor->load();
```

---

## 適用範圍 (Applicability)

*   **如果你需要實現樹狀物件結構。**
    組合模式為你提供了兩種基本的元件類型（簡單項目和容器），它們共享相同的介面。這讓你可以遞迴地組合容器，從而構建出樹狀結構。
*   **如果你希望用戶端代碼以相同方式處理簡單項目和容器。**
    透過通用介面，用戶端無需了解正在處理的是單個物件還是整個樹結構。

---

## 如何實現 (How to Implement)

1.  確保應用程式的核心模型能以樹狀結構表示。
2.  宣告元件介面，並在其中定義一系列對簡單和複雜物件都有意義的操作。
3.  建立葉節點類別來表示基本元素。
4.  建立容器類別來表示複雜元素。
5.  在容器類別中定義管理子項目的方法（如 `add`、`remove`）。

---

## 優缺點 (Pros and Cons)

| 優點 | 缺點 |
| :--- | :--- |
| ✓ 你可以利用多型和遞迴機制更方便地使用複雜樹結構。 | ✗ 對於功能差異較大的類別，提供公共介面可能會比較困難。在某些情況下，你需要過度泛化元件介面，使其變得難以理解。 |
| ✓ **開閉原則**。你可以在不修改現有程式碼的情況下，向應用程式中加入新的元件類型。 | |

---

## 與其他模式的關係 (Relations with Other Patterns)

*   你可以使用**生成器 (Builder)** 來構建**組合**樹，因為其構造步驟可以遞迴執行。
*   **責任鏈模式 (Chain of Responsibility)** 通常與**組合**模式結合使用。在這種情況下，葉元件接收到請求後，可能會將其沿著包含它的容器鏈一直傳遞到樹的根部。
*   你可以使用**疊代器 (Iterator)** 來遍歷**組合**樹。
*   你可以使用**訪問者 (Visitor)** 對整個**組合**樹執行操作。
*   你可以使用**享元模式 (Flyweight)** 來實作**組合**樹的共享葉節點以節省記憶體。
*   **組合**和**裝飾模式 (Decorator)** 的結構圖非常相似，因為兩者都依賴遞迴組合來組織無限數量的物件。
    *   **裝飾**就像是只有一個子元件的組合。
    *   **裝飾**為被封裝物件添加了額外職責，而**組合**僅「加總」其子項目的結果。
    *   模式也可以相互配合：你可以使用**裝飾**來更改**組合**樹中特定項目的行為。

---

## 程式碼範例 (Code Examples)

### PHP 範例

#### 概念範例

```php
<?php

namespace RefactoringGuru\Composite\Conceptual;

/**
 * 基礎元件 (Component) 類別宣告了組合中簡單和複雜物件的共通操作。
 */
abstract class Component
{
    /**
     * @var Component
     */
    protected $parent;

    /**
     * 選配：基礎元件可以宣告一個介面，用於在樹結構中設定和獲取元件的父項目。
     */
    public function setParent(Component $parent)
    {
        $this->parent = $parent;
    }

    public function getParent(): Component
    {
        return $this->parent;
    }

    /**
     * 在某些情況下，在基礎元件類別中定義管理子項目的操作會很有幫助。
     * 這樣，你就不需要向用戶端程式碼暴露任何具體的元件類別。
     */
    public function add(Component $component): void { }

    public function remove(Component $component): void { }

    /**
     * 你可以定義一個方法來檢查元件是否可以包含子項目。
     */
    public function isComposite(): bool
    {
        return false;
    }

    /**
     * 基礎元件可以實作一些預設行為，或將其留給具體類別。
     */
    abstract public function operation(): string;
}

/**
 * 葉節點 (Leaf) 代表組合的終端物件。葉節點不能有子節點。
 */
class Leaf extends Component
{
    public function operation(): string
    {
        return "Leaf";
    }
}

/**
 * 複合物 (Composite) 代表可能有子節點的複雜元件。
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

    /**
     * 複合物以特定方式實作其主要邏輯。它遞迴地遍歷所有子項目。
     */
    public function operation(): string
    {
        $results = [];
        foreach ($this->children as $child) {
            $results[] = $child->operation();
        }

        return "Branch(" . implode("+", $results) . ")";
    }
}

/**
 * 用戶端程式碼透過基礎介面與所有元件互動。
 */
function clientCode(Component $component)
{
    // ...
    echo "RESULT: " . $component->operation();
    // ...
}

/**
 * 用戶端可以處理簡單的葉節點...
 */
$simple = new Leaf();
echo "Client: 我得到了一個簡單的元件：\n";
clientCode($simple);
echo "\n\n";

/**
 * ...也可以處理複雜的組合。
 */
$tree = new Composite();
$branch1 = new Composite();
$branch1->add(new Leaf());
$branch1->add(new Leaf());
$branch2 = new Composite();
$branch2->add(new Leaf());
$tree->add($branch1);
$tree->add($branch2);
echo "Client: 現在我得到了一個複雜的樹：\n";
clientCode($tree);
echo "\n\n";

/**
 * 由於管理子項目的操作是在基礎類別中宣告的，用戶端可以處理任何元件。
 */
function clientCode2(Component $component1, Component $component2)
{
    if ($component1->isComposite()) {
        $component1->add($component2);
    }
    echo "RESULT: " . $component1->operation();
}

echo "Client: 我不需要檢查元件類別，即使在添加新元件時也是如此：\n";
clientCode2($tree, $simple);
echo "\n";
```

#### Output.txt: 執行結果

```text
Client: 我得到了一個簡單的元件：
RESULT: Leaf

Client: 現在我得到了一個複雜的樹：
RESULT: Branch(Branch(Leaf+Leaf)+Branch(Leaf))

Client: 我不需要檢查元件類別，即使在添加新元件時也是如此：
RESULT: Branch(Branch(Leaf+Leaf)+Branch(Leaf)+Leaf)
```

#### 實戰範例

此範例展示了如何使用組合模式來建立一個複雜的 HTML 表單，其中包含多個嵌套的表單元素（輸入框、群組、按鈕）。

```php
<?php

namespace RefactoringGuru\Composite\RealWorld;

/**
 * 元件介面：表單元素。
 */
abstract class FormElement
{
    protected $name;
    protected $title;

    public function __construct(string $name, string $title)
    {
        $this->name = $name;
        $this->title = $title;
    }

    abstract public function render(): string;
}

/**
 * 葉節點：輸入框。
 */
class Input extends FormElement
{
    public function render(): string
    {
        return "  <label for=\"$this->name\">$this->title</label>\n" .
            "  <input type=\"text\" name=\"$this->name\" id=\"$this->name\">\n";
    }
}

/**
 * 複合物：表單。
 */
class Form extends FormElement
{
    protected $fields = [];

    public function addField(FormElement $field): void
    {
        $this->fields[] = $field;
    }

    public function render(): string
    {
        $output = "<form name=\"$this->name\">\n" .
            "  <h3>$this->title</h3>\n";

        foreach ($this->fields as $field) {
            $output .= $field->render();
        }

        $output .= "</form>\n";

        return $output;
    }
}

/**
 * 複合物：欄位集 (Fieldset)。
 */
class Fieldset extends Form
{
    public function render(): string
    {
        $output = "  <fieldset name=\"$this->name\">\n" .
            "    <legend>$this->title</legend>\n";

        foreach ($this->fields as $field) {
            $output .= "    " . $field->render();
        }

        $output .= "  </fieldset>\n";

        return $output;
    }
}

/**
 * 測試。
 */
$form = new Form("order", "產品訂單表單");
$form->addField(new Input("name", "姓名"));
$form->addField(new Input("email", "Email"));

$address = new Fieldset("address", "地址資料");
$address->addField(new Input("street", "街道"));
$address->addField(new Input("city", "城市"));

$form->addField($address);

echo "表單渲染結果：\n";
echo $form->render();
```

#### Output.txt: 執行結果

```text
表單渲染結果：
<form name="order">
  <h3>產品訂單表單</h3>
  <label for="name">姓名</label>
  <input type="text" name="name" id="name">
  <label for="email">Email</label>
  <input type="text" name="email" id="email">
  <fieldset name="address">
    <legend>地址資料</legend>
    <label for="street">街道</label>
    <input type="text" name="street" id="street">
    <label for="city">城市</label>
    <input type="text" name="city" id="city">
  </fieldset>
</form>
```

### Python 範例

#### 概念範例

```python
from __future__ import annotations
from abc import ABC, abstractmethod
from typing import List


class Component(ABC):
    """
    基礎元件 (Component) 類別宣告了組合中簡單和複雜物件的共通操作。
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
    """
    葉節點 (Leaf) 代表組合的終端物件。
    """

    def operation(self) -> str:
        return "Leaf"


class Composite(Component):
    """
    複合物 (Composite) 代表可能有子節點的複雜元件。
    """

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


def client_code2(component1: Component, component2: Component) -> None:
    if component1.is_composite():
        component1.add(component2)

    print(f"RESULT: {component1.operation()}", end="")


if __name__ == "__main__":
    simple = Leaf()
    print("Client: 我得到了一個簡單的元件：")
    client_code(simple)
    print("\n")

    tree = Composite()
    branch1 = Composite()
    branch1.add(Leaf())
    branch1.add(Leaf())
    branch2 = Composite()
    branch2.add(Leaf())
    tree.add(branch1)
    tree.add(branch2)
    print("Client: 現在我得到了一個複雜的樹：")
    client_code(tree)
    print("\n")

    print("Client: 我不需要檢查元件類別，即使在添加新元件時也是如此：")
    client_code2(tree, simple)
```

#### Output.txt: 執行結果

```text
Client: 我得到了一個簡單的元件：
RESULT: Leaf

Client: 現在我得到了一個複雜的樹：
RESULT: Branch(Branch(Leaf+Leaf)+Branch(Leaf))

Client: 我不需要檢查元件類別，即使在添加新元件時也是如此：
RESULT: Branch(Branch(Leaf+Leaf)+Branch(Leaf)+Leaf)
```
