# 裝飾模式 (Decorator)

![裝飾模式](https://refactoring.guru/images/patterns/content/decorator/decorator.png)

## 意圖 (Intent)

**裝飾**是一種結構型設計模式，允許你透過將物件放入包含行為的特殊封裝物件中來為原物件綁定新的行為。

---

## 問題 (Problem)

假設你正在開發一個通知庫，最初只有基礎的郵件通知功能。隨著需求增加，使用者希望支援簡訊、微信、QQ 等通知方式。

如果你使用繼承，為了實現各種通知組合（如「郵件+簡訊」、「簡訊+微信」等），子類別的數量會呈爆炸式增長，導致程式碼難以維護。此外，繼承是靜態的，你無法在運行時更改已有物件的行為。

![問題示意圖](https://refactoring.guru/images/patterns/diagrams/decorator/problem1-en.png)

![問題示意圖](https://refactoring.guru/images/patterns/diagrams/decorator/problem2-1.5x.png)

---

## 解決方案 (Solution)

裝飾模式建議使用**封裝器 (Wrapper)**。封裝器是一個能與其他「目標」物件連接的物件。封裝器包含與目標物件相同的一系列方法，並將所有接收到的請求委派給目標物件。但封裝器可以在將請求委派給目標之前或之後對其進行處理，從而動態地改變最終結果。

![解決方案示意圖](https://refactoring.guru/images/patterns/diagrams/decorator/solution1-en.png)

![解決方案示意圖](https://refactoring.guru/images/patterns/diagrams/decorator/solution2-1.5x.png)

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

此範例展示了如何使用**裝飾**模式，在不修改原始資料來源類別的情況下，為其動態地添加加密和壓縮功能。

![裝飾模式虛擬碼範例](https://refactoring.guru/images/patterns/diagrams/decorator/example.png)

該範例中的資料來源類別僅負責處理簡單的讀寫操作。透過使用裝飾器，我們可以在數據被寫入磁碟前先對其進行壓縮，然後再進行加密。同樣地，讀取數據時，裝飾器會按照相反的順序執行解密與解壓縮。由於這些裝飾器實作了與原始資料來源相同的介面，因此客戶端程式碼可以透明地與它們進行互動。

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

## 如何實現 (How to Implement)

1.  確保業務領域包含一個主要元件，以及多個可選的層次。
2.  宣告元件介面，並在其中定義基礎元件和可選裝飾器的共通方法。
3.  建立具體元件類別，並定義其基礎行為。
4.  建立基礎裝飾器類別。它應該有一個成員變數用來保存被封裝物件。該成員變數必須被宣告為元件介面類型，以允許同時封裝具體元件和裝飾器。基礎裝飾器必須將所有工作委派給被封裝物件。
5.  確保所有類別都實作元件介面。
6.  建立具體裝飾器，透過擴展基礎裝飾器來定義額外行為。具體裝飾器必須在呼叫父類別方法之前或之後執行其行為。
7.  客戶端程式碼負責建立裝飾器並將其按所需的順序組合起來。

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

---

## 程式碼範例 (Code Examples)

### PHP 範例

#### 概念範例

```php
<?php

namespace RefactoringGuru\Decorator\Conceptual;

/**
 * 基礎元件 (Component) 介面定義了可以被裝飾器修改的操作。
 */
interface Component
{
    public function operation(): string;
}

/**
 * 具體元件 (Concrete Components) 提供操作的預設實作。
 */
class ConcreteComponent implements Component
{
    public function operation(): string
    {
        return "ConcreteComponent";
    }
}

/**
 * 基礎裝飾器 (Base Decorator) 類別遵循與其他元件相同的介面。
 * 該類別的主要目的是定義所有具體裝飾器的封裝介面。
 */
class Decorator implements Component
{
    /**
     * @var Component
     */
    protected $component;

    public function __construct(Component $component)
    {
        $this->component = $component;
    }

    /**
     * 裝飾器將所有工作委派給被封裝的元件。
     */
    public function operation(): string
    {
        return $this->component->operation();
    }
}

/**
 * 具體裝飾器 (Concrete Decorators) 呼叫被封裝物件，並以某種方式修改其結果。
 */
class ConcreteDecoratorA extends Decorator
{
    /**
     * 裝飾器可以在呼叫被封裝物件之前或之後執行其行為。
     */
    public function operation(): string
    {
        return "ConcreteDecoratorA(" . parent::operation() . ")";
    }
}

/**
 * 裝飾器可以執行額外的行為。
 */
class ConcreteDecoratorB extends Decorator
{
    public function operation(): string
    {
        return "ConcreteDecoratorB(" . parent::operation() . ")";
    }
}

/**
 * 用戶端程式碼。
 */
function clientCode(Component $component)
{
    // ...
    echo "RESULT: " . $component->operation();
    // ...
}

/**
 * 這樣，用戶端程式碼就可以支援簡單的元件...
 */
$simple = new ConcreteComponent();
echo "Client: 我得到了一個簡單的元件：\n";
clientCode($simple);
echo "\n\n";

/**
 * ...以及裝飾過的元件。
 */
$decorator1 = new ConcreteDecoratorA($simple);
$decorator2 = new ConcreteDecoratorB($decorator1);
echo "Client: 現在我得到了一個裝飾過的元件：\n";
clientCode($decorator2);
```

#### Output.txt: 執行結果

```text
Client: 我得到了一個簡單的元件：
RESULT: ConcreteComponent

Client: 現在我得到了一個裝飾過的元件：
RESULT: ConcreteDecoratorB(ConcreteDecoratorA(ConcreteComponent))
```

#### 實戰範例

此範例展示了如何使用裝飾模式來動態地為一個簡單的文字發佈系統添加各種過濾功能（如 Markdown 轉 HTML、危險標籤過濾等）。

```php
<?php

namespace RefactoringGuru\Decorator\RealWorld;

/**
 * 基礎元件介面：內容過濾器。
 */
interface InputFormat
{
    public function format(string $text): string;
}

/**
 * 具體元件：純文字。
 */
class PlainTextInput implements InputFormat
{
    public function format(string $text): string
    {
        return $text;
    }
}

/**
 * 基礎裝飾器。
 */
class TextFormat implements InputFormat
{
    protected $input;

    public function __construct(InputFormat $input)
    {
        $this->input = $input;
    }

    public function format(string $text): string
    {
        return $this->input->format($text);
    }
}

/**
 * 具體裝飾器：過濾 HTML 標籤。
 */
class DangerHtmlFilter extends TextFormat
{
    public function format(string $text): string
    {
        $text = parent::format($text);
        $badSymbols = ["<script>", "<iframe>"];
        $goodSymbols = ["&lt;script&gt;", "&lt;iframe&gt;"];

        return str_replace($badSymbols, $goodSymbols, $text);
    }
}

/**
 * 具體裝飾器：Markdown 轉 HTML (簡易版)。
 */
class MarkdownFilter extends TextFormat
{
    public function format(string $text): string
    {
        $text = parent::format($text);
        if (preg_match_all("/\*\*(.*?)\*\*/", $text, $matches)) {
            $text = preg_replace("/\*\*(.*?)\*\*/", "<b>$1</b>", $text);
        }

        return $text;
    }
}

/**
 * 測試。
 */
function clientCode(InputFormat $format, string $text)
{
    echo $format->format($text);
}

$text = "大家好！**我是 Markdown。** <script>alert('危險！');</script>";

echo "純文字輸入：\n";
$plain = new PlainTextInput();
clientCode($plain, $text);

echo "\n\n安全性過濾：\n";
$filtered = new DangerHtmlFilter($plain);
clientCode($filtered, $text);

echo "\n\n安全性 + Markdown 過濾：\n";
$markdown = new MarkdownFilter($filtered);
clientCode($markdown, $text);
```

#### Output.txt: 執行結果

```text
純文字輸入：
大家好！**我是 Markdown。** <script>alert('危險！');</script>

安全性過濾：
大家好！**我是 Markdown。** &lt;script&gt;alert('危險！');&lt;/script&gt;

安全性 + Markdown 過濾：
大家好！<b>我是 Markdown。</b> &lt;script&gt;alert('危險！');&lt;/script&gt;
```

### Python 範例

#### 概念範例

```python
class Component():
    """
    基礎元件 (Component) 介面定義了可以被裝飾器修改的操作。
    """

    def operation(self) -> str:
        pass


class ConcreteComponent(Component):
    """
    具體元件 (Concrete Components) 提供操作的預設實作。
    """

    def operation(self) -> str:
        return "ConcreteComponent"


class Decorator(Component):
    """
    基礎裝飾器 (Base Decorator) 類別。
    """

    _component: Component = None

    def __init__(self, component: Component) -> None:
        self._component = component

    @property
    def component(self) -> Component:
        return self._component

    def operation(self) -> str:
        return self._component.operation()


class ConcreteDecoratorA(Decorator):
    """
    具體裝飾器 (Concrete Decorators)。
    """

    def operation(self) -> str:
        return f"ConcreteDecoratorA({self.component.operation()})"


class ConcreteDecoratorB(Decorator):
    def operation(self) -> str:
        return f"ConcreteDecoratorB({self.component.operation()})"


def client_code(component: Component) -> None:
    print(f"RESULT: {component.operation()}", end="")


if __name__ == "__main__":
    simple = ConcreteComponent()
    print("Client: 我得到了一個簡單的元件：")
    client_code(simple)
    print("\n")

    decorator1 = ConcreteDecoratorA(simple)
    decorator2 = ConcreteDecoratorB(decorator1)
    print("Client: 現在我得到了一個裝飾過的元件：")
    client_code(decorator2)
```

#### Output.txt: 執行結果

```text
Client: 我得到了一個簡單的元件：
RESULT: ConcreteComponent

Client: 現在我得到了一個裝飾過的元件：
RESULT: ConcreteDecoratorB(ConcreteDecoratorA(ConcreteComponent))
```
