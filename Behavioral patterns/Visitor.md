# 訪問者模式 (Visitor)

![訪問者模式](https://refactoring.guru/images/patterns/content/visitor/visitor-2x.png)

## 意圖 (Intent)

**訪問者**是一種行為設計模式，它能將演算法與其所作用的物件隔離開來。

---

## 問題 (Problem)

假設你正在開發一款地理資訊系統（GIS），其核心物件是表示各種地理特徵的類別，如點、線、面等。

現在，你需要為這些類別新增一個功能：將其數據導出為 XML 格式。你計畫在每個類別中新增一個 `export` 方法。但這會導致核心類別被與其無關的「導出邏輯」污染。而且，如果你以後又想新增一個導出為 JSON 的功能，你必須再次修改所有類別。

![問題示意圖](https://refactoring.guru/images/patterns/diagrams/visitor/example.png)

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

此範例展示了如何使用訪問者模式，在不修改幾何圖形類別的情況下，為其添加導出為 XML 的功能。

```php
<?php

/**
 * 訪問者介面。
 */
interface Visitor
{
    public function visitDot(Dot $dot): void;
    public function visitCircle(Circle $circle): void;
    public function visitRectangle(Rectangle $rectangle): void;
}

/**
 * 元素介面。
 */
interface Shape
{
    public function move(int $x, int $y): void;
    public function draw(): void;
    public function accept(Visitor $visitor): void;
}

/**
 * 具體元素：點。
 */
class Dot implements Shape
{
    public function move(int $x, int $y): void { /* ... */ }
    public function draw(): void { /* ... */ }
    public function accept(Visitor $visitor): void
    {
        $visitor->visitDot($this);
    }
}

/**
 * 具體元素：圓形。
 */
class Circle implements Shape
{
    public function move(int $x, int $y): void { /* ... */ }
    public function draw(): void { /* ... */ }
    public function accept(Visitor $visitor): void
    {
        $visitor->visitCircle($this);
    }
}

/**
 * 具體訪問者：XML 導出。
 */
class XMLExportVisitor implements Visitor
{
    public function visitDot(Dot $dot): void
    {
        echo "正在導出點的 XML 資料...
";
    }

    public function visitCircle(Circle $circle): void
    {
        echo "正在導出圓形的 XML 資料...
";
    }

    public function visitRectangle(Rectangle $rectangle): void
    {
        echo "正在導出矩形的 XML 資料...
";
    }
}
```

---

## 適用範圍 (Applicability)

*   **當你需要對一個複雜物件結構（如物件樹）中的所有元素執行某些操作時。**
*   **當你想要清理輔助行為的業務邏輯時。**
    訪問者模式可以讓你在同一個類別中定義同一個演算法的多個版本，從而提高程式碼的專注度。
*   **當某個行為僅在類別層次結構中的某些類別中有意義，而在其他類別中無意義時。**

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
