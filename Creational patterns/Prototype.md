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

單例模式的結構包含以下主要元件：

1.  **原型介面 (Prototype)**：宣告克隆方法。在大多數情況下，這只是一個單一的 `clone` 方法。
2.  **具體原型 (Concrete Prototype)**：實作克隆方法。除了將原始物件的資料複製到新物件中外，該方法還可能處理克隆過程中的一些極端情況（例如克隆相關聯的物件、清理遞迴連接等）。
3.  **客戶端 (Client)**：可以複製任何實作了原型介面的物件。

---

## 虛擬碼 (Pseudocode)

此範例展示了如何使用原型模式來克隆幾何圖形物件，而無需將程式碼與具體圖形類別耦合。

![範例圖](https://refactoring.guru/images/patterns/diagrams/prototype/example.png)

```php
<?php

/**
 * 基礎原型類別。
 */
abstract class Shape
{
    public $x;
    public $y;
    public $color;

    /**
     * 正常的建構函數。
     */
    public function __construct() { }

    /**
     * 原型建構函數。一個現有物件被用作初始化新物件的來源。
     */
    public function __clone()
    {
        // 在 PHP 中，__clone 是內建的。
        // 當執行 $newObj = clone $oldObj 時，PHP 會執行淺拷貝。
        // 如果類別中有物件類型的屬性，你需要在這裡手動克隆它們。
    }

    /**
     * 抽象克隆方法。
     */
    abstract public function clone(): Shape;
}

/**
 * 具體原型。
 */
class Rectangle extends Shape
{
    public $width;
    public $height;

    public function clone(): Shape
    {
        // 使用 PHP 內建的 clone 關鍵字。
        return clone $this;
    }
}

class Circle extends Shape
{
    public $radius;

    public function clone(): Shape
    {
        return clone $this;
    }
}

/**
 * 用戶端程式碼。
 */
$shapes = [];

$circle = new Circle();
$circle->x = 10;
$circle->y = 10;
$circle->radius = 20;
$shapes[] = $circle;

// 建立克隆。
$anotherCircle = $circle->clone();
$shapes[] = $anotherCircle;

$rectangle = new Rectangle();
$rectangle->width = 10;
$rectangle->height = 20;
$shapes[] = $rectangle;

// 遍歷形狀列表並建立副本。
$shapesCopy = [];
foreach ($shapes as $shape) {
    $shapesCopy[] = $shape->clone();
}

echo "成功複製了 " . count($shapesCopy) . " 個形狀物件。\n";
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
