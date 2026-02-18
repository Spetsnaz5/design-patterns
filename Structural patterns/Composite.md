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

![解決方案示意圖](https://refactoring.guru/images/patterns/diagrams/composite/example.png)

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

此範例展示了如何使用組合模式，在圖形編輯器中處理簡單幾何圖形和複雜組合圖形。

```php
<?php

/**
 * 元件介面宣告了簡單圖形和複雜圖形共有的操作。
 */
interface Graphic
{
    public function move(int $x, int $y): void;
    public function draw(): void;
}

/**
 * 葉節點：點。
 */
class Dot implements Graphic
{
    protected $x, $y;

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
        echo "在 ($this->x, $this->y) 繪製一個點。
";
    }
}

/**
 * 葉節點：圓形。
 */
class Circle extends Dot
{
    private $radius;

    public function __construct(int $x, int $y, int $radius)
    {
        parent::__construct($x, $y);
        $this->radius = $radius;
    }

    public function draw(): void
    {
        echo "在 ($this->x, $this->y) 繪製一個半徑為 $this->radius 的圓。
";
    }
}

/**
 * 組合類別：複合圖形。
 */
class CompoundGraphic implements Graphic
{
    private $children = [];

    public function add(Graphic $child): void
    {
        $this->children[] = $child;
    }

    public function remove(Graphic $child): void
    {
        // 實作移除邏輯...
    }

    public function move(int $x, int $y): void
    {
        foreach ($this->children as $child) {
            $child->move($x, $y);
        }
    }

    /**
     * 複合圖形以特定方式實作其主要邏輯：它遞迴地遍歷所有子項目，並收集結果。
     */
    public function draw(): void
    {
        echo "繪製複合圖形：
";
        foreach ($this->children as $child) {
            $child->draw();
        }
    }
}

/**
 * 用戶端程式碼。
 */
$group = new CompoundGraphic();
$group->add(new Dot(1, 2));
$group->add(new Circle(5, 3, 10));

$group->draw();
$group->move(10, 10);
$group->draw();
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
