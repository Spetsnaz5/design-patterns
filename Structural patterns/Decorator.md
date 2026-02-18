# 裝飾模式 (Decorator)

![裝飾模式](https://refactoring.guru/images/patterns/content/decorator/decorator.png)

## 意圖 (Intent)

**裝飾**是一種結構型設計模式，允許你透過將物件放入包含行為的特殊封裝物件中來為原物件綁定新的行為。

---

## 問題 (Problem)

假設你正在開發一個通知庫，最初只有基礎的郵件通知功能。隨著需求增加，使用者希望支援簡訊、微信、QQ 等通知方式。

如果你使用繼承，為了實現各種通知組合（如「郵件+簡訊」、「簡訊+微信」等），子類別的數量會呈爆炸式增長，導致程式碼難以維護。此外，繼承是靜態的，你無法在運行時更改已有物件的行為。

![問題示意圖](https://refactoring.guru/images/patterns/diagrams/decorator/problem1-en.png)

---

## 解決方案 (Solution)

裝飾模式建議使用**封裝器 (Wrapper)**。封裝器是一個能與其他「目標」物件連接的物件。封裝器包含與目標物件相同的一系列方法，並將所有接收到的請求委派給目標物件。但封裝器可以在將請求委派給目標之前或之後對其進行處理，從而動態地改變最終結果。

![解決方案示意圖](https://refactoring.guru/images/patterns/diagrams/decorator/solution1-en.png)

這就像穿衣服：如果你冷，可以穿上毛衣。如果還冷，可以再穿上外套。如果下雨，還可以穿上雨衣。所有這些衣物都「擴展」了你的基本行為，但它們並不是你的一部分，你可以隨時脫掉。

---

## 結構 (Structure)

![結構圖](https://refactoring.guru/images/patterns/diagrams/decorator/structure.png)

1.  **元件 (Component)**：宣告了封裝器和被封裝物件的通用介面。
2.  **具體元件 (Concrete Component)**：是被封裝物件的類別，它定義了基礎行為。
3.  **基礎裝飾器 (Base Decorator)**：擁有一個指向元件物件的引用欄位。
4.  **具體裝飾器 (Concrete Decorators)**：定義了可動態添加到元件的額外行為。

---

## 虛擬碼 (Pseudocode)

此範例展示了如何使用裝飾模式，在不修改原始資料來源類別的情況下，為其添加加密和壓縮功能。

```php
<?php

/**
 * 元件介面定義了裝飾器可以修改的操作。
 */
interface DataSource
{
    public function writeData(string $data): void;
    public function readData(): string;
}

/**
 * 具體元件提供了操作的預設實作。
 */
class FileDataSource implements DataSource
{
    private $filename;

    public function __construct(string $filename) { $this->filename = $filename; }

    public function writeData(string $data): void { /* 將數據寫入檔案 */ }
    public function readData(): string { /* 從檔案讀取數據 */ return "data"; }
}

/**
 * 裝飾器基底類別和其他元件遵循相同的介面。
 */
class DataSourceDecorator implements DataSource
{
    protected $wrappee;

    public function __construct(DataSource $ds) { $this->wrappee = $ds; }

    public function writeData(string $data): void { $this->wrappee->writeData($data); }
    public function readData(): string { return $this->wrappee->readData(); }
}

/**
 * 具體裝飾器：加密。
 */
class EncryptionDecorator extends DataSourceDecorator
{
    public function writeData(string $data): void
    {
        // 1. 加密傳入數據
        // 2. 呼叫封裝物件的 writeData
        parent::writeData("encrypted_" . $data);
    }

    public function readData(): string
    {
        // 1. 呼叫封裝物件的 readData
        // 2. 如果結果被加密，則進行解密
        return "decrypted_" . parent::readData();
    }
}

/**
 * 具體裝飾器：壓縮。
 */
class CompressionDecorator extends DataSourceDecorator
{
    public function writeData(string $data): void { parent::writeData("compressed_" . $data); }
    public function readData(): string { return "decompressed_" . parent::readData(); }
}

/**
 * 用戶端程式碼。
 */
$source = new FileDataSource("salary.dat");
$source = new EncryptionDecorator($source);
$source = new CompressionDecorator($source);

$source->writeData("salary_data");
```

---

## 適用範圍 (Applicability)

*   **如果你希望在無需修改程式碼的情況下，動態地為物件添加額外職責。**
*   **如果你無法透過繼承來擴展物件行為（例如類別被標記為 `final`）。**

---

## 優缺點 (Pros and Cons)

| 優點 | 缺點 |
| :--- | :--- |
| ✓ 無需建立新子類別即可擴展物件行為。 | ✗ 在封裝器棧中刪除特定的封裝器比較困難。 |
| ✓ 可以在運行時添加或刪除功能。 | ✗ 實作裝飾器時，使其行為不依賴於裝飾棧中的順序通常比較困難。 |
| ✓ 可以用多個裝飾器組合多種行為。 | ✗ 初始配置程式碼（層層嵌套）可能會比較複雜。 |
| ✓ **單一職責原則**。 | |

---

## 與其他模式的關係 (Relations with Other Patterns)

*   **適配器 (Adapter)** 改變現有物件的介面，而**裝飾**增強物件功能但保持介面不變。
*   **裝飾**可視為只有一個子元件的**組合模式 (Composite)**。
*   **代理模式 (Proxy)** 通常自行管理服務物件的生命週期，而**裝飾**的組合總是由用戶端控制。
