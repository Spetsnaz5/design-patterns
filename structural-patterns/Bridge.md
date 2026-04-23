# 橋接模式 (Bridge)

![橋接模式](https://refactoring.guru/images/patterns/content/bridge/bridge.png)

## 意圖 (Intent)

**橋接**是一種結構型設計模式，可將一個大類別或一系列緊密相關的類別拆分為**抽象 (Abstraction)** 和**實作 (Implementation)** 兩個獨立的層次結構，從而能在開發時分別使用。

---

## 問題 (Problem)

假設你有一個幾何 `Shape` (形狀) 類別，它有兩個子類別：`Circle` (圓形) 和 `Square` (方形)。你希望擴展這個類別層次結構以導入顏色，因此你計劃建立 `Red` (紅色) 和 `Blue` (藍色) 形狀子類別。

但是，由於你已有兩個子類別，所以總共需要建立四個類別組合，例如 `BlueCircle` (藍色圓形) 和 `RedSquare` (紅色方形)。

![問題示意圖](https://refactoring.guru/images/patterns/diagrams/bridge/problem-en.png)

在層次結構中新增形狀類型（如三角形）或顏色類型（如黃色）將導致類別數量呈幾何級數增長。例如，新增一個三角形需要新增兩個子類別（每種顏色一個）；之後新增一種黃色則需要新增三個子類別（每種形狀一個）。如此類推，類別數量會爆炸式增長，使程式碼維護變得非常困難。

---

## 解決方案 (Solution)

這個問題出現的原因是我們試圖在兩個獨立的維度（形狀和顏色）上擴展類別。這在類別繼承中是一個常見的問題。

橋接模式建議將繼承改為**組合**。具體來說，就是將其中一個維度抽取為一個獨立的類別層次結構，使得原始類別層次結構中的類別能持有新層次結構物件的引用，而不是在單個類別中包含其所有的狀態和行為。

![解決方案示意圖](https://refactoring.guru/images/patterns/diagrams/bridge/solution-en.png)

在此範例中，我們可以將顏色相關的程式碼抽取到名為 `Color` 的獨立類別中。如此一來，`Shape` 類別只需包含一個指向 `Color` 物件的引用欄位。現在，形狀可以在不影響顏色的情況下進行擴展，反之亦然。

**抽象與實作**
Refactoring Guru 的文章中提到，這兩個術語認在不同的語境下有不同的含義：
*   **抽象 (Abstraction)**：通常是高層控制邏輯（如 UI），它不直接執行實際工作，而是委派給實作部分。
*   **實作 (Implementation)**：執行實際工作的底層邏輯（如與作業系統通訊）。

---

## 結構 (Structure)

![結構圖](https://refactoring.guru/images/patterns/diagrams/bridge/structure-en.png)

1.  **抽象部分 (Abstraction)**：提供高層控制邏輯。它依賴於一個實作物件來完成實際的底層工作。
2.  **精確抽象 (Refined Abstraction)**：提供控制邏輯的變體。與其父類別一樣，它們透過通用實作介面與不同的實作進行互動。
3.  **實作部分 (Implementation)**：為所有具體實作宣告通用介面。抽象部分僅能透過這裡宣告的方法與實作物件互動。
4.  **具體實作 (Concrete Implementations)**：包含特定平台的代碼。
5.  **用戶端 (Client)**：通常僅對抽象部分感興趣。但是，用戶端需要將抽象物件與特定的實作物件連接起來。

---

## 虛擬碼 (Pseudocode)

此範例展示了如何使用**橋接**模式，將管理遠端控制器的應用程式與其控制的裝置（電視和收音機）的介面分離開來。

![橋接模式虛擬碼範例](https://refactoring.guru/images/patterns/diagrams/bridge/example-en.png)

遠端控制器（抽象部分）與裝置（實作部分）屬於兩個獨立的類別層次結構。遠端控制器物件透過一個通用的裝置介面與具體的電視或收音機物件互動。這使得我們可以在不更動裝置程式碼的情況下，開發更高級的遠端控制器（如具有靜音按鈕的版本），同時也能在不更動遙控器程式碼的情況下，新增支援的裝置類型。

```php
<?php

// 「抽象部分」為兩個類別層次結構中的「控制」部分定義介面。
// 它持有一個指向「實作部分」層次結構中物件的引用，
// 並將所有實際工作委派給該物件。
class RemoteControl
{
    protected Device $device;

    public function __construct(Device $device)
    {
        $this->device = $device;
    }

    public function togglePower(): void
    {
        if ($this->device->isEnabled()) {
            $this->device->disable();
        } else {
            $this->device->enable();
        }
    }

    public function volumeDown(): void
    {
        $this->device->setVolume($this->device->getVolume() - 10);
    }

    public function volumeUp(): void
    {
        $this->device->setVolume($this->device->getVolume() + 10);
    }

    public function channelDown(): void
    {
        $this->device->setChannel($this->device->getChannel() - 1);
    }

    public function channelUp(): void
    {
        $this->device->setChannel($this->device->getChannel() + 1);
    }
}

// 你可以在不依賴裝置類別的情況下，獨立擴展抽象部分的類別。
class AdvancedRemoteControl extends RemoteControl
{
    public function mute(): void
    {
        $this->device->setVolume(0);
    }
}

// 「實作部分」介面宣告所有具體實作類別共有的方法。
// 它不必與抽象部分的介面相符，實際上兩者可以完全不同。
// 通常，實作介面只提供基本操作，
// 而抽象部分則基於這些基本操作定義更高層次的操作。
interface Device
{
    public function isEnabled(): bool;
    public function enable(): void;
    public function disable(): void;
    public function getVolume(): int;
    public function setVolume(int $percent): void;
    public function getChannel(): int;
    public function setChannel(int $channel): void;
}

// 所有裝置都遵循相同的介面。
class Tv implements Device
{
    private bool $on = false;
    private int $volume = 30;
    private int $channel = 1;

    public function isEnabled(): bool { return $this->on; }
    public function enable(): void { $this->on = true; }
    public function disable(): void { $this->on = false; }
    public function getVolume(): int { return $this->volume; }
    public function setVolume(int $percent): void { $this->volume = max(0, min(100, $percent)); }
    public function getChannel(): int { return $this->channel; }
    public function setChannel(int $channel): void { $this->channel = $channel; }
}

class Radio implements Device
{
    private bool $on = false;
    private int $volume = 20;
    private int $channel = 1;

    public function isEnabled(): bool { return $this->on; }
    public function enable(): void { $this->on = true; }
    public function disable(): void { $this->on = false; }
    public function getVolume(): int { return $this->volume; }
    public function setVolume(int $percent): void { $this->volume = max(0, min(100, $percent)); }
    public function getChannel(): int { return $this->channel; }
    public function setChannel(int $channel): void { $this->channel = $channel; }
}

// 客戶端程式碼。
$tv = new Tv();
$remote = new RemoteControl($tv);
$remote->togglePower();

$radio = new Radio();
$remote = new AdvancedRemoteControl($radio);
$remote->mute();
```

---

## 適用範圍 (Applicability)

*   **如果你想要拆分或重組一個具有多重功能的龐雜類別（例如能與多個資料庫伺服器協作的類別）。**
    橋接模式可以將龐雜類別拆分為多個類別層次結構。此後，你可以修改任意一個層次結構，而不會影響到其他的。
*   **如果你需要在運行時切換不同的具體實作。**
    雖然這不是橋接模式的主要意圖，但它允許你更換抽象部分中的實作物件。
*   **如果你希望在幾個獨立維度上擴展類別。**
    橋接模式建議為每個維度建立獨立的類別層次結構。原始類別將實際工作委派給屬於對應層次結構的物件，而不是由自己處理所有工作。

---

## 如何實現 (How to Implement)

1.  明確類別中獨立的維度。
2.  在抽象基底類別中定義用戶端業務邏輯。
3.  在實作介面中定義所有實作類別通用的操作。
4.  為各平台建立具體實作類別。
5.  在抽象類別中添加指向實作類型物件的引用成員。
6.  建立精確抽象類別以擴展基本邏輯。
7.  用戶端程式碼負責將實作物件傳遞給抽象物件的構造函數，使其相互關聯。

---

## 優缺點 (Pros and Cons)

| 優點 | 缺點 |
| :--- | :--- |
| ✓ 你可以建立與平台無關的類別和應用程式。 | ✗ 對高內聚的類別使用該模式可能會讓程式碼變得更加複雜。 |
| ✓ 用戶端程式碼僅與高層抽象部分進行互動，不接觸平台的詳細資訊。 | |
| ✓ **開閉原則**。你可以新增抽象部分和實作部分，且它們之間不會相互影響。 | |
| ✓ **單一職責原則**。抽象部分專注於高層邏輯，實作部分專注於平台細節。 | |

---

## 與其他模式的關係 (Relations with Other Patterns)

*   **橋接**通常在設計初期進行開發，讓你能夠將應用程式的各個部分獨立開來。**適配器 (Adapter)** 通常用於已有的應用程式，讓一些原本不相容的類別能夠協作。
*   **橋接**、**狀態模式 (State)**、**策略模式 (Strategy)**（在某種程度上還包括**適配器**）模式的結構非常相似。最後，它們都是基於組合模式的。但是，它們在解決不同的問題。
*   你可以將**抽象工廠 (Abstract Factory)** 與**橋接**結合使用。如果抽象部分僅能與特定實作部分協作，則可以使用抽象工廠來封裝這些關係。
*   你可以結合使用**生成器 (Builder)** 和**橋接**：主管類別充當抽象部分，而不同的生成器充當實作部分。

---

## 程式碼範例 (Code Examples)

### PHP 範例

#### 概念範例

```php
<?php

namespace RefactoringGuru\Bridge\Conceptual;

/**
 * 抽象部分 (Abstraction) 定義了「控制」部分的介面。
 * 它維護了一個對實作部分 (Implementation) 物件的引用，
 * 並將所有實際工作委派給該物件。
 */
class Abstraction
{
    /**
     * @var Implementation
     */
    protected $implementation;

    public function __construct(Implementation $implementation)
    {
        $this->implementation = $implementation;
    }

    public function operation(): string
    {
        return "Abstraction: 基礎操作與：\n" .
            $this->implementation->operationImplementation();
    }
}

/**
 * 你可以擴展抽象部分，而無需改變實作類別。
 */
class ExtendedAbstraction extends Abstraction
{
    public function operation(): string
    {
        return "ExtendedAbstraction: 擴展操作與：\n" .
            $this->implementation->operationImplementation();
    }
}

/**
 * 實作部分 (Implementation) 為所有實作類別宣告通用介面。
 * 它不一定要與抽象部分的介面相匹配。
 */
interface Implementation
{
    public function operationImplementation(): string;
}

/**
 * 具體實作 (Concrete Implementations) 實作實作部分介面。
 */
class ConcreteImplementationA implements Implementation
{
    public function operationImplementation(): string
    {
        return "ConcreteImplementationA: 平台 A 上的結果。\n";
    }
}

class ConcreteImplementationB implements Implementation
{
    public function operationImplementation(): string
    {
        return "ConcreteImplementationB: 平台 B 上的結果。\n";
    }
}

/**
 * 除了初始化階段，客戶端程式碼僅應依賴於抽象類別。
 */
function clientCode(Abstraction $abstraction)
{
    echo $abstraction->operation();
}

/**
 * 用戶端程式碼可以與任何預先配置好的抽象-實作組合一起工作。
 */
$implementation = new ConcreteImplementationA();
$abstraction = new Abstraction($implementation);
clientCode($abstraction);

echo "\n";

$implementation = new ConcreteImplementationB();
$abstraction = new ExtendedAbstraction($implementation);
clientCode($abstraction);
```

#### Output.txt: 執行結果

```text
Abstraction: 基礎操作與：
ConcreteImplementationA: 平台 A 上的結果。

ExtendedAbstraction: 擴展操作與：
ConcreteImplementationB: 平台 B 上的結果。
```

#### 實戰範例

此範例展示了如何使用橋接模式來解耦一個簡單的 CMS 頁面與它在不同平台上的顯示渲染。

```php
<?php

namespace RefactoringGuru\Bridge\RealWorld;

/**
 * 抽象介面：頁面。
 */
abstract class Page
{
    /**
     * @var Renderer
     */
    protected $renderer;

    public function __construct(Renderer $renderer)
    {
        $this->renderer = $renderer;
    }

    public function changeRenderer(Renderer $renderer): void
    {
        $this->renderer = $renderer;
    }

    abstract public function view(): string;
}

/**
 * 具體類別：簡單頁面。
 */
class SimplePage extends Page
{
    protected $title;
    protected $content;

    public function __construct(Renderer $renderer, string $title, string $content)
    {
        parent::__construct($renderer);
        $this->title = $title;
        $this->content = $content;
    }

    public function view(): string
    {
        return $this->renderer->renderPage($this->title, $this->content);
    }
}

/**
 * 實作介面：渲染器。
 */
interface Renderer
{
    public function renderTitle(string $title): string;
    public function renderTextBlock(string $text): string;
    public function renderPage(string $title, string $content): string;
}

/**
 * 具體實作 A：HTML 渲染器。
 */
class HtmlRenderer implements Renderer
{
    public function renderTitle(string $title): string
    {
        return "<h1>$title</h1>";
    }

    public function renderTextBlock(string $text): string
    {
        return "<p>$text</p>";
    }

    public function renderPage(string $title, string $content): string
    {
        return "<html><body>\n" .
            $this->renderTitle($title) . "\n" .
            $this->renderTextBlock($content) . "\n" .
            "</body></html>";
    }
}

/**
 * 具體實作 B：JSON 渲染器。
 */
class JsonRenderer implements Renderer
{
    public function renderTitle(string $title): string
    {
        return '"title": "' . $title . '"';
    }

    public function renderTextBlock(string $text): string
    {
        return '"text": "' . $text . '"';
    }

    public function renderPage(string $title, string $content): string
    {
        return "{\n  " .
            $this->renderTitle($title) . ",\n  " .
            $this->renderTextBlock($content) . "\n}";
    }
}

/**
 * 測試。
 */
$htmlRenderer = new HtmlRenderer();
$jsonRenderer = new JsonRenderer();

$page = new SimplePage($htmlRenderer, "首頁", "歡迎來到我的網站。");

echo "HTML 渲染結果：\n";
echo $page->view();

echo "\n\nJSON 渲染結果：\n";
$page->changeRenderer($jsonRenderer);
echo $page->view();
echo "\n";
```

#### Output.txt: 執行結果

```text
HTML 渲染結果：
<html><body>
<h1>首頁</h1>
<p>歡迎來到我的網站。</p>
</body></html>

JSON 渲染結果：
{
  "title": "首頁",
  "text": "歡迎來到我的網站。"
}
```

### Python 範例

#### 概念範例

```python
from __future__ import annotations
from abc import ABC, abstractmethod


class Abstraction:
    """
    抽象部分 (Abstraction) 定義了「控制」部分的介面。
    """

    def __init__(self, implementation: Implementation) -> None:
        self.implementation = implementation

    def operation(self) -> str:
        return (f"Abstraction: 基礎操作與：\n"
                f"{self.implementation.operation_implementation()}")


class ExtendedAbstraction(Abstraction):
    """
    你可以擴展抽象部分，而無需改變實作類別。
    """

    def operation(self) -> str:
        return (f"ExtendedAbstraction: 擴展操作與：\n"
                f"{self.implementation.operation_implementation()}")


class Implementation(ABC):
    """
    實作部分 (Implementation) 為所有實作類別宣告通用介面。
    """

    @abstractmethod
    def operation_implementation(self) -> str:
        pass


class ConcreteImplementationA(Implementation):
    def operation_implementation(self) -> str:
        return "ConcreteImplementationA: 平台 A 上的結果。"


class ConcreteImplementationB(Implementation):
    def operation_implementation(self) -> str:
        return "ConcreteImplementationB: 平台 B 上的結果。"


def client_code(abstraction: Abstraction) -> None:
    """
    除了初始化階段，客戶端程式碼僅應依賴於抽象類別。
    """

    print(abstraction.operation(), end="")


if __name__ == "__main__":
    implementation = ConcreteImplementationA()
    abstraction = Abstraction(implementation)
    client_code(abstraction)

    print("\n")

    implementation = ConcreteImplementationB()
    abstraction = ExtendedAbstraction(implementation)
    client_code(abstraction)
```

#### Output.txt: 執行結果

```text
Abstraction: 基礎操作與：
ConcreteImplementationA: 平台 A 上的結果。

ExtendedAbstraction: 擴展操作與：
ConcreteImplementationB: 平台 B 上的結果。
```
