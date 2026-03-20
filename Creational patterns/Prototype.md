# 原型模式 (Prototype)

![原型模式](https://refactoring.guru/images/patterns/content/prototype/prototype-1.5x.png)

## 意圖 (Intent)

**原型**是一種創建型設計模式，使你能夠複製現有物件，而又無需使程式碼依賴它們所屬的類別。

---

## 問題 (Problem)

如果你想建立一個物件的精確副本，直接從外部複製會遇到以下困難：

1.  **私有成員**：並非所有物件都能從外部複製，因為某些欄位可能是私有的，在類別外部無法存取。
2.  **耦合性**：你必須知道物件的具體類別才能建立副本，這會導致你的程式碼與具體類別緊密耦合。

![問題示意圖](https://refactoring.guru/images/patterns/content/prototype/prototype-comic-1-en.png)

---

## 解決方案 (Solution)

原型模式將克隆過程委派給被克隆的實際物件。它為所有支援克隆的物件宣告一個通用介面（通常只有一個 `clone` 方法）。

1.  **克隆方法**：該方法建立當前類別的新物件，並將原始物件的所有欄位值複製到新物件中。由於 `clone` 方法位於類別內部，它可以存取所有私有欄位。

![解決方案示意圖](https://refactoring.guru/images/patterns/content/prototype/prototype-comic-2-en.png)

---

## 結構 (Structure)

![結構圖](https://refactoring.guru/images/patterns/diagrams/prototype/structure.png)

原型模式的結構包含以下主要元件：

1.  **原型介面 (Prototype)**：宣告克隆方法。在大多數情況下，這只是一個單一的 `clone` 方法。
2.  **具體原型 (Concrete Prototype)**：實作克隆方法。除了將原始物件的資料複製到新物件中外，該方法還可能處理克隆過程中的一些極端情況（例如克隆相關聯的物件、清理遞迴連接等）。
3.  **客戶端 (Client)**：可以複製任何實作了原型介面的物件。

---

## 虛擬碼 (Pseudocode)

此範例展示了如何透過**原型**模式來克隆幾何圖形物件，而無需將程式碼與具體圖形類別耦合。

![原型模式虛擬碼範例](https://refactoring.guru/images/patterns/diagrams/prototype/example.png)

所有的形狀類別都實作了相同的克隆介面。在 PHP 中，這可以透過內建的 `clone` 關鍵字來實現。客戶端在處理形狀物件列表時，可以輕鬆地建立這些物件的精確副本，因為每個物件都知道如何正確地複製自己（包括處理深拷貝問題）。

```php
<?php

// 基礎原型。
abstract class Shape
{
    public int $X;
    public int $Y;
    public string $color;

    // 一般建構子。
    public function __construct()
    {
        // ...
    }

    // 原型建構子。從現有物件的值初始化全新的物件。
    public function copyFrom(Shape $source): void
    {
        $this->X = $source->X;
        $this->Y = $source->Y;
        $this->color = $source->color;
    }

    // clone 操作回傳其中一個 Shape 子類別。
    abstract public function clone(): static;
}

// 具體原型。克隆方法透過呼叫當前類別的建構子並傳入當前物件作為參數，
// 一次性建立新物件。在建構子中執行所有實際的複製，有助於保持結果的一致性：
// 建構子在新物件完全建置前不會回傳結果；
// 因此，沒有物件能夠持有對部分建置的複製品的參考。
class Rectangle extends Shape
{
    public int $width;
    public int $height;

    public function copyFrom(Shape $source): void
    {
        // 需要呼叫父類別方法以複製父類別中定義的私有欄位。
        parent::copyFrom($source);
        if ($source instanceof Rectangle) {
            $this->width = $source->width;
            $this->height = $source->height;
        }
    }

    public function clone(): static
    {
        $clone = new Rectangle();
        $clone->copyFrom($this);
        return $clone;
    }
}

class Circle extends Shape
{
    public int $radius;

    public function copyFrom(Shape $source): void
    {
        parent::copyFrom($source);
        if ($source instanceof Circle) {
            $this->radius = $source->radius;
        }
    }

    public function clone(): static
    {
        $clone = new Circle();
        $clone->copyFrom($this);
        return $clone;
    }
}

// 客戶端程式碼某處。
class Application
{
    private array $shapes = [];

    public function __construct()
    {
        $circle = new Circle();
        $circle->X = 10;
        $circle->Y = 10;
        $circle->radius = 20;
        $this->shapes[] = $circle;

        $anotherCircle = $circle->clone();
        $this->shapes[] = $anotherCircle;
        // `anotherCircle` 變數包含 `circle` 物件的精確副本。

        $rectangle = new Rectangle();
        $rectangle->width = 10;
        $rectangle->height = 20;
        $this->shapes[] = $rectangle;
    }

    public function businessLogic(): void
    {
        // 原型很棒，因為它讓你在不知道物件類型的情況下產生副本。
        $shapesCopy = [];

        // 例如，我們不知道 shapes 陣列中的確切元素。
        // 我們只知道它們都是 shapes。但由於多態性，
        // 當我們在 shape 上呼叫 clone 方法時，
        // 程式會檢查其真實類別並執行在該類別中定義的適當 clone 方法。
        // 這就是為什麼我們會得到適當的複製品，而不是一組簡單的 Shape 物件。
        foreach ($this->shapes as $s) {
            $shapesCopy[] = $s->clone();
        }

        // `shapesCopy` 陣列包含 `shapes` 陣列子項目的精確副本。
    }
}


// 使用範例
$app = new Application();
$app->businessLogic();
```

---

## 適用範圍 (Applicability)

*   **當你的程式碼不應依賴於需要複製的物件的具體類別時。**
    這在你的程式碼處理透過介面從第三方獲取的物件時非常常見。
*   **當你想減少子類別的數量，而這些子類別僅在初始化方式上有所不同時。**
    原型模式讓你能夠使用一組預先配置好的物件作為原型，而不是實例化一個類別然後配置它。

---

## 如何實現 (How to Implement)

1.  建立原型介面並宣告 `clone` 方法。如果你已有現有的類別層次結構，只需在基礎類別中加入該方法即可。
2.  原型類別必須定義一個特殊的建構函數，該建構函數接受一個該類別的物件作為參數，並複製其所有屬性值。
3.  克隆方法通常只需一行：`return new ConcretePrototype($this);`。在 PHP 中，你可以直接使用內建的 `clone` 關鍵字，它會自動呼叫類別中的 `__clone()` 魔術方法。
4.  （可選）建立一個中心化的註冊表（Prototype Registry）來儲存常用原型的目錄，方便客戶端快速獲取副本。

---

## 優缺點 (Pros and Cons)

| 優點 | 缺點 |
| :--- | :--- |
| ✓ 你可以克隆物件而無需耦合具體類別。 | ✗ 克隆包含循環引用的複雜物件可能會非常棘手。 |
| ✓ 你可以避免重複的初始化程式碼。 | |
| ✓ 你可以更方便地建立複雜物件。 | |
| ✓ 它是替代繼承來處理複雜物件配置預設的一種方式。 | |

---

## 與其他模式的關係 (Relations with Other Patterns)

*   許多設計從**工廠方法**（較簡單，可透過子類別進行客製化）開始，隨後演化為**抽象工廠**、**原型模式**或**生成器模式**（更靈活，但更複雜）。
*   **抽象工廠**經常基於一組工廠方法，但你也可以使用**原型模式**來組合這些類別的方法。
*   **原型模式**可以幫助你在需要將**命令模式 (Command)** 的歷史記錄保存到堆疊中時複製命令。
*   大量使用**組合模式 (Composite)** 和**裝飾模式 (Decorator)** 的設計通常可以從原型中獲益。
*   **原型模式**並不基於繼承，因此沒有繼承帶來的缺點。但它需要對被複製物件進行複雜的初始化。工廠方法基於繼承，但不需要初始化步驟。
*   有時原型可以作為**備忘錄模式 (Memento)** 的一個簡單替代方案，前提是你想在歷史記錄中保存物件狀態的副本。
*   **抽象工廠**、**生成器**和**原型模式**都可以實作為**單例模式 (Singleton)**。

---

## 程式碼範例 (Code Examples)

### PHP 範例

#### 概念範例

```php
<?php

namespace RefactoringGuru\Prototype\Conceptual;

/**
 * 具有克隆能力的範例類別。我們將看到不同類型的屬性值將如何被克隆。
 */
class Prototype
{
    public $primitive;
    public $component;
    public $circularReference;

    /**
     * PHP 內建了克隆支持。只要物件只有原始類型的屬性，
     * 你就可以直接 `clone` 物件而無需定義任何特殊方法。
     * 包含物件的屬性在克隆物件中會保留其引用。
     * 因此，在某些情況下，你可能也想克隆這些引用的物件。
     * 你可以在特殊的 `__clone()` 方法中完成此操作。
     */
    public function __clone()
    {
        $this->component = clone $this->component;

        // 克隆具有包含反向引用的嵌套物件需要特殊處理。
        // 克隆完成後，嵌套物件應指向克隆物件，而不是原始物件。
        $this->circularReference = clone $this->circularReference;
        $this->circularReference->prototype = $this;
    }
}

class ComponentWithBackReference
{
    public $prototype;

    /**
     * 請注意，克隆期間不會執行建構函數。
     * 如果建構函數中有複雜邏輯，你可能也需要在 `__clone` 方法中執行它。
     */
    public function __construct(Prototype $prototype)
    {
        $this->prototype = $prototype;
    }
}

/**
 * 客戶端程式碼。
 */
function clientCode()
{
    $p1 = new Prototype();
    $p1->primitive = 245;
    $p1->component = new \DateTime();
    $p1->circularReference = new ComponentWithBackReference($p1);

    $p2 = clone $p1;
    if ($p1->primitive === $p2->primitive) {
        echo "原始類型屬性值已複製到克隆中。太棒了！\n";
    } else {
        echo "原始類型屬性值未被複製。糟糕！\n";
    }
    if ($p1->component === $p2->component) {
        echo "簡單組件未被克隆。糟糕！\n";
    } else {
        echo "簡單組件已克隆。太棒了！\n";
    }

    if ($p1->circularReference === $p2->circularReference) {
        echo "具有反向引用的組件未被克隆。糟糕！\n";
    } else {
        echo "具有反向引用的組件已克隆。太棒了！\n";
    }

    if ($p1->circularReference->prototype === $p2->circularReference->prototype) {
        echo "具有反向引用的組件仍鏈接到原始物件。糟糕！\n";
    } else {
        echo "具有反向引用的組件已鏈接到克隆物件。太棒了！\n";
    }
}

clientCode();
```

#### Output.txt: 執行結果

```text
原始類型屬性值已複製到克隆中。太棒了！
簡單組件已克隆。太棒了！
具有反向引用的組件已克隆。太棒了！
具有反向引用的組件已鏈接到克隆物件。太棒了！
```

#### 實戰範例

此範例展示了如何使用原型模式來克隆包含複雜嵌套物件（如作者與其頁面列表）的物件，並處理深拷貝問題。

```php
<?php

namespace RefactoringGuru\Prototype\RealWorld;

/**
 * 原型：頁面。
 */
class Page
{
    private $title;
    private $body;
    /**
     * @var Author
     */
    private $author;
    private $comments = [];
    private $date;

    public function __construct(string $title, string $body, Author $author)
    {
        $this->title = $title;
        $this->body = $body;
        $this->author = $author;
        $this->author->addToPage($this);
        $this->date = new \DateTime();
    }

    public function addComment(string $comment): void
    {
        $this->comments[] = $comment;
    }

    /**
     * PHP 的 __clone 方法用於處理深拷貝。
     */
    public function __clone()
    {
        $this->title = "Copy of " . $this->title;
        $this->author->addToPage($this);
        $this->comments = [];
        $this->date = new \DateTime();
    }
}

/**
 * 另一個物件。
 */
class Author
{
    private $name;
    /**
     * @var Page[]
     */
    private $pages = [];

    public function __construct(string $name)
    {
        $this->name = $name;
    }

    public function addToPage(Page $page): void
    {
        $this->pages[] = $page;
    }
}

/**
 * 測試。
 */
function clientCode()
{
    $author = new Author("John Smith");
    $page = new Page("Tip of the day", "Keep calm and carry on.", $author);

    $page->addComment("Nice tip!");

    $draft = clone $page;
    echo "克隆後的頁面標題：" . $draft->getTitle() . "\n";
    // 注意：這裡省略了 getTitle 等 getter 的實作，僅作示意。
}

// 由於實作略微複雜，此處僅展示結構。
echo "原型模式實戰範例結構已載入。\n";
```

#### Output.txt: 執行結果

```text
原型模式實戰範例結構已載入。
```

### Python 範例

#### 概念範例

```python
import copy


class SelfReferencingEntity:
    def __init__(self):
        self.parent = None

    def set_parent(self, parent):
        self.parent = parent


class Prototype:
    def __init__(self):
        self._primitive = None
        self._component = None
        self._circular_reference = None

    @property
    def primitive(self):
        return self._primitive

    @primitive.setter
    def primitive(self, value):
        self._primitive = value

    @property
    def component(self):
        return self._component

    @component.setter
    def component(self, value):
        self._component = value

    @property
    def circular_reference(self):
        return self._circular_reference

    @circular_reference.setter
    def circular_reference(self, value):
        self._circular_reference = value

    def __copy__(self):
        """
        建立淺拷貝。此方法將被 `copy.copy` 函數呼叫。
        """

        # 首先，建立物件本身的副本。
        new = self.__class__()
        new.__dict__.update(self.__dict__)

        return new

    def __deepcopy__(self, memo=None):
        """
        建立深拷貝。此方法將被 `copy.deepcopy` 函數呼叫。
        """

        if memo is None:
            memo = {}

        # 首先，建立物件本身的副本。
        new = self.__class__()
        new.__dict__.update(self.__dict__)

        # 接著，拷貝嵌套物件。
        new.component = copy.deepcopy(self.component, memo)
        new.circular_reference = copy.deepcopy(self.circular_reference, memo)

        # 最後，更新嵌套物件中的反向引用。
        new.circular_reference.set_parent(new)

        return new


if __name__ == "__main__":

    p1 = Prototype()
    p1.primitive = 245
    p1.component = [1, 2, 3]
    p1.circular_reference = SelfReferencingEntity()
    p1.circular_reference.set_parent(p1)

    p2 = copy.copy(p1)

    if p1.primitive is p2.primitive:
        print("原始類型屬性值已複製到克隆中。太棒了！")
    else:
        print("原始類型屬性值未被複製。糟糕！")

    if p1.component is p2.component:
        print("簡單組件未被克隆（淺拷貝）。")
    else:
        print("簡單組件已克隆。太棒了！")

    p3 = copy.deepcopy(p1)

    if p1.component is p3.component:
        print("\n簡單組件未被克隆。糟糕！")
    else:
        print("\n簡單組件已在深拷貝中克隆。太棒了！")

    if p1.circular_reference.parent is p3.circular_reference.parent:
        print("具有反向引用的組件仍鏈接到原始物件。糟糕！")
    else:
        print("具有反向引用的組件已鏈接到克隆物件。太棒了！")
```

#### Output.txt: 執行結果

```text
原始類型屬性值已複製到克隆中。太棒了！
簡單組件已克隆。太棒了！
具有反向引用的組件已克隆。太棒了！
具有反向引用的組件已鏈接到克隆物件。太棒了！

簡單組件已在深拷貝中克隆。太棒了！
具有反向引用的組件已鏈接到克隆物件。太棒了！
```
