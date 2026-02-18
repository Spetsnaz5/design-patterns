# 範本方法模式 (Template Method)

![範本方法模式](https://refactoring.guru/images/patterns/content/template-method/template-method-2x.png)

## 意圖 (Intent)

**範本方法**是一種行為設計模式，它在超類別中定義了一個演算法的框架，允許子類別在不修改結構的情況下重寫演算法的特定步驟。

---

## 問題 (Problem)

假設你正在開發一款分析公司文件的應用程式。使用者可以上傳不同格式的文件（如 PDF、DOC、CSV），而你的程式碼需要從中提取有意義的數據。

你發現，無論文件格式如何，處理流程都非常相似：
1.  開啟檔案。
2.  讀取原始數據。
3.  解析數據。
4.  產生報告。
5.  關閉檔案。

雖然「解析數據」的步驟在不同格式下完全不同，但其餘步驟幾乎是一樣的。如果你為每種格式都建立一個完整的類別，程式碼中會充斥著大量的重複內容。

![問題示意圖](https://refactoring.guru/images/patterns/diagrams/template-method/example.png)

---

## 解決方案 (Solution)

範本方法模式建議將演算法分解為一系列步驟，然後將這些步驟轉換為方法，最後在單一的**範本方法**中呼叫這些方法。

演算法的結構（步驟的順序）被定義在超類別中。對於那些在子類別中可能有所不同的步驟，超類別將其宣告為抽象方法。

子類別可以重寫這些抽象方法，但不能修改範本方法本身。這確保了演算法的整體結構保持不變，同時允許子類別客製化特定的行為。

---

## 結構 (Structure)

![結構圖](https://refactoring.guru/images/patterns/diagrams/template-method/structure.png)

1.  **抽象類別 (Abstract Class)**：宣告了作為演算法步驟的方法，以及按特定順序呼叫這些方法的範本方法。範本方法通常被宣告為 `final` 以防止子類別重寫。
2.  **具體類別 (Concrete Classes)**：可以重寫所有步驟，但不能重寫範本方法本身。

---

## 虛擬碼 (Pseudocode)

此範例展示了如何使用範本方法模式，為不同類型的網路遊戲開發者提供一個演算法框架。

```php
<?php

/**
 * 抽象類別定義了演算法的骨架。
 */
abstract class GameAI
{
    /**
     * 範本方法。
     */
    final public function turn(): void
    {
        $this->collectResources();
        $this->buildStructures();
        $this->buildUnits();
        $this->attack();
    }

    /**
     * 某些步驟已經有了預設實作。
     */
    protected function collectResources(): void
    {
        echo "正在收集地圖上的資源。
";
    }

    /**
     * 某些步驟必須在子類別中實作。
     */
    abstract protected function buildStructures(): void;
    abstract protected function buildUnits(): void;

    /**
     * 某些步驟可以在子類別中重寫（鉤子 Hooks）。
     */
    protected function attack(): void
    {
        echo "正在攻擊敵方基地。
";
    }
}

/**
 * 具體類別：獸人 AI。
 */
class OrcsAI extends GameAI
{
    protected function buildStructures(): void
    {
        echo "正在建造獸人兵營。
";
    }

    protected function buildUnits(): void
    {
        echo "正在訓練獸人戰士。
";
    }

    protected function attack(): void
    {
        parent::attack();
        echo "發動獸人衝鋒！
";
    }
}

/**
 * 具體類別：人類 AI。
 */
class MonstersAI extends GameAI
{
    protected function buildStructures(): void { /* ... */ }
    protected function buildUnits(): void { /* ... */ }
}
```

---

## 適用範圍 (Applicability)

*   **當你只希望客戶端擴展某個特定演算法步驟，而不是整個演算法或其結構時。**
*   **當多個類別的演算法除一些細微不同之外幾乎完全一樣時。**

---

## 優缺點 (Pros and Cons)

| 優點 | 缺點 |
| :--- | :--- |
| ✓ 你可以只重寫大演算法中的特定部分，從而減少演算法其他部分修改所帶來的影響。 | ✗ 部分客戶端可能會受到範本方法框架的限制。 |
| ✓ 你可以將重複的程式碼提取到超類別中。 | ✗ 透過子類別實作演算法可能會違反里氏替換原則。 |
| | ✗ 範本方法中的步驟越多，其維護工作就越困難。 |

---

## 與其他模式的關係 (Relations with Other Patterns)

*   **工廠方法 (Factory Method)** 是範本方法模式的一個特殊形式。同時，工廠方法可以作為大型範本方法中的一個步驟。
*   **範本方法**基於繼承機制：它讓你在子類別中擴展演算法的部分內容。**策略模式 (Strategy)** 基於組合機制：你可以透過提供不同的策略來改變物件的部分行為。
