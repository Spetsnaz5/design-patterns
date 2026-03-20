# 抽象工廠模式 (Abstract Factory)

![抽象工廠](https://refactoring.guru/images/patterns/content/abstract-factory/abstract-factory-en.png)

## 意圖 (Intent)

**抽象工廠**是一種創建型設計模式，它能讓你生產一系列相關或相互依賴的物件（產品家族），而無需指定它們具體的類別。

---

## 問題 (Problem)

假設你正在開發一個家具商店模擬器。你的程式碼包含：

1.  **一系列相關產品**：例如 `Chair` (椅子) + `Sofa` (沙發) + `CoffeeTable` (咖啡桌)。
2.  **這些產品的多個變體**：例如上述產品都有 `Modern` (現代)、`Victorian` (維多利亞) 和 `ArtDeco` (裝飾藝術) 風格。

![問題示意圖](https://refactoring.guru/images/patterns/diagrams/abstract-factory/problem-en.png)

你需要一種方式來建立單個家具物件，並確保它們與同一家族的其他物件相匹配。如果客戶收到一套風格不統一的家具（例如現代沙發配維多利亞椅），他們會很不滿意。

此外，家具供應商經常更新目錄，你不希望在每次加入新產品或新風格時都去修改核心程式碼。

---

## 解決方案 (Solution)

1.  **宣告介面**：為產品家族中的每個產品明確宣告介面（如椅子、沙發）。然後讓所有產品變體都遵循這些介面。
2.  **宣告抽象工廠**：建立一個介面，列出產品家族中所有產品的建立方法（如 `createChair`、`createSofa`）。這些方法必須返回「抽象產品類型」。
3.  **具體工廠**：為每個變體建立一個獨立的工廠類別。例如 `ModernFurnitureFactory` 僅建立現代風格的椅子、沙發和咖啡桌。

![解決方案示意圖](https://refactoring.guru/images/patterns/diagrams/abstract-factory/solution1-1.5x.png)

![解決方案示意圖](https://refactoring.guru/images/patterns/diagrams/abstract-factory/solution2-1.5x.png)

客戶端程式碼僅透過抽象介面與工廠和產品互動。這讓你可以在不破壞程式碼的情況下，更換傳遞給客戶端的工廠類型。

---

## 結構 (Structure)

![結構圖](https://refactoring.guru/images/patterns/diagrams/abstract-factory/structure.png)

1.  **抽象產品 (Abstract Products)**：為一組不同但相關的產品宣告介面。
2.  **具體產品 (Concrete Products)**：抽象產品的各種實作，按變體分組。
3.  **抽象工廠 (Abstract Factory)**：宣告一組用於建立各個抽象產品的方法。
4.  **具體工廠 (Concrete Factories)**：實作抽象工廠的建立方法。每個具體工廠對應一個特定的產品變體。
5.  **客戶端 (Client)**：僅透過抽象介面與工廠和產品物件進行通訊。

---

## 虛擬碼 (Pseudocode)

此範例展示了如何使用**抽象工廠**來建立跨平台的 UI 元素（按鈕與勾選框），確保它們與對應作業系統的風格一致，同時避免將客戶端程式碼與具體類別耦合。

![抽象工廠虛擬碼範例](https://refactoring.guru/images/patterns/diagrams/abstract-factory/example.png)

同一個應用程式中的所有 UI 元素都應該具有相同的風格。當我們在 Windows 上執行時，應用程式會建立 Windows 風格的元件；在 macOS 上執行時，則建立 macOS 風格的元件。由於客戶端程式碼是透過抽象介面來操作工廠和產品的，因此我們可以隨時更換工廠實例，而無需修改任何業務邏輯。

```php
<?php

// 抽象工廠介面宣告一組方法，用於建立各種抽象產品。
// 這些產品稱為一個家族，由高層主題或概念聯繫在一起。
// 同一個家族的產品通常能夠相互協作。一個產品家族可能有多個變體，
// 但一個變體的產品與另一個變體的產品不相容。
interface GUIFactory
{
    public function createButton(): Button;
    public function createCheckbox(): Checkbox;
}

// 具體工廠產生屬於同一變體的一系列產品。
// 工廠保證結果產品相容。具體工廠方法的簽名
// 回傳抽象產品，而在方法內部則實例化具體產品。
class WinFactory implements GUIFactory
{
    public function createButton(): Button
    {
        return new WinButton();
    }

    public function createCheckbox(): Checkbox
    {
        return new WinCheckbox();
    }
}

// 每個具體工廠都有對應的產品變體。
class MacFactory implements GUIFactory
{
    public function createButton(): Button
    {
        return new MacButton();
    }

    public function createCheckbox(): Checkbox
    {
        return new MacCheckbox();
    }
}

// 產品家族中每個不同的產品都應該有基礎介面。
// 所有產品的變體都必須實作此介面。
interface Button
{
    public function paint(): void;
}

// 具體產品由對應的具體工廠建立。
class WinButton implements Button
{
    public function paint(): void
    {
        // 以 Windows 風格渲染按鈕。
    }
}

class MacButton implements Button
{
    public function paint(): void
    {
        // 以 macOS 風格渲染按鈕。
    }
}

// 這是另一個產品的基礎介面。所有產品都能夠相互互動，
// 但只有同一個具體變體的產品之間才能進行正確的互動。
interface Checkbox
{
    public function paint(): void;
}

class WinCheckbox implements Checkbox
{
    public function paint(): void
    {
        // 以 Windows 風格渲染核取方塊。
    }
}

class MacCheckbox implements Checkbox
{
    public function paint(): void
    {
        // 以 macOS 風格渲染核取方塊。
    }
}

// 客戶端程式碼僅透過抽象類型與工廠和產品互動：
// GUIFactory、Button 和 Checkbox。
// 這讓你可以將任何工廠或產品子類別傳入客戶端程式碼而不破壞它。
class Application
{
    private GUIFactory $factory;
    private Button $button;

    public function __construct(GUIFactory $factory)
    {
        $this->factory = $factory;
    }

    public function createUI(): void
    {
        $this->button = $this->factory->createButton();
    }

    public function paint(): void
    {
        $this->button->paint();
    }
}

// 應用程式根據目前的設定或環境設定選擇工廠類型，
// 並在執行時（通常在初始化階段）建立它。
class ApplicationConfigurator
{
    public function main(): void
    {
        $config = readApplicationConfigFile();

        if ($config['OS'] === 'Windows') {
            $factory = new WinFactory();
        } elseif ($config['OS'] === 'Mac') {
            $factory = new MacFactory();
        } else {
            throw new \Exception('Error! Unknown operating system.');
        }

        $app = new Application($factory);
    }
}


// 使用範例
$configurator = new ApplicationConfigurator();
$configurator->main();
```

---

## 適用範圍 (Applicability)

*   **當你的程式碼需要與多種相關產品家族互動，但不希望依賴於這些產品的具體類別時。**
    抽象工廠將物件的建立邏輯與實際使用邏輯分離，讓你可以隨時更換產品家族而不影響核心功能。
*   **如果你有一個類別擁有一組模糊了其主要職責的工廠方法，可以考慮將其提取為獨立的工廠類別或完整的抽象工廠實作。**

---

## 如何實現 (How to Implement)

1.  編製一個「產品類型」與「產品變體」的矩陣（例如：椅子/沙發 x 現代/維多利亞）。
2.  為所有產品類型宣告抽象產品介面。
3.  宣告抽象工廠介面，包含所有抽象產品的建立方法。
4.  為每個產品變體實作具體工廠類別。
5.  在應用程式初始化階段，根據配置或環境實例化具體工廠，並將其傳遞給需要建立產品的類別。
6.  清理程式碼中所有直接調用產品構造函數的地方，改為調用工廠物件的建立方法。

---

## 優缺點 (Pros and Cons)

| 優點 | 缺點 |
| :--- | :--- |
| ✓ 確保從工廠獲得的產品是彼此相容的。 | ✗ 由於引入了大量新的介面和類別，程式碼可能會變得比預期更複雜。 |
| ✓ 避免具體產品與客戶端程式碼之間的緊密耦合。 | |
| ✓ **單一職責原則**。你可以將產品建立程式碼提取到一處。 | |
| ✓ **開閉原則**。引入新產品變體時不會破壞現有程式碼。 | |

---

## 與其他模式的關係 (Relations with Other Patterns)

*   許多設計從**工廠方法**（較簡單，可透過子類別進行客製化）開始，隨後演化為**抽象工廠**、**原型模式**或**生成器模式**（更靈活，但更複雜）。
*   **生成器 (Builder)** 專注於分步驟構建複雜物件；**抽象工廠**專注於建立相關物件家族並立即返回產品。
*   **抽象工廠**類別通常基於一組工廠方法，但你也可以使用**原型模式**來組合這些類別的方法。
*   當你需要對全域物件進行更嚴格的控制時，**抽象工廠**、**生成器**和**原型模式**都可以實作為**單例模式**。
*   **外觀模式 (Facade)** 與抽象工廠的區別在於：外觀物件提供了一個簡化的介面來存取複雜子系統，而抽象工廠則專注於創建物件。
*   你可以將抽象工廠與**橋接模式 (Bridge)** 結合使用。如果抽象部分（Abstraction）僅能與特定實作部分（Implementation）協作，則可以使用抽象工廠來封裝這些關係。

---

## 程式碼範例 (Code Examples)

### PHP 範例

#### 概念範例

```php
<?php

namespace RefactoringGuru\AbstractFactory\Conceptual;

/**
 * 抽象工廠介面宣告了一組方法，這些方法會返回不同的抽象產品。
 * 這些產品被稱為一個家族，並且透過高層次的主題或概念相關聯。
 * 同一個家族的產品通常可以相互協作。
 */
interface AbstractFactory
{
    public function createProductA(): AbstractProductA;

    public function createProductB(): AbstractProductB;
}

/**
 * 具體工廠生產屬於單一變體的產品家族。
 * 工廠確保產出的產品是相容的。
 */
class ConcreteFactory1 implements AbstractFactory
{
    public function createProductA(): AbstractProductA
    {
        return new ConcreteProductA1();
    }

    public function createProductB(): AbstractProductB
    {
        return new ConcreteProductB1();
    }
}

/**
 * 每個具體工廠都有對應的產品變體。
 */
class ConcreteFactory2 implements AbstractFactory
{
    public function createProductA(): AbstractProductA
    {
        return new ConcreteProductA2();
    }

    public function createProductB(): AbstractProductB
    {
        return new ConcreteProductB2();
    }
}

/**
 * 產品家族中的每個產品都應該有一個基礎介面。
 */
interface AbstractProductA
{
    public function usefulFunctionA(): string;
}

/**
 * 具體產品由對應的具體工廠建立。
 */
class ConcreteProductA1 implements AbstractProductA
{
    public function usefulFunctionA(): string
    {
        return "產品 A1 的結果。";
    }
}

class ConcreteProductA2 implements AbstractProductA
{
    public function usefulFunctionA(): string
    {
        return "產品 A2 的結果。";
    }
}

/**
 * 這是另一個產品的基礎介面。所有產品都可以相互互動，
 * 但只有相同具體變體的產品之間才能進行正確的互動。
 */
interface AbstractProductB
{
    public function usefulFunctionB(): string;

    /**
     * 產品 B 還可以與產品 A 協作。
     * 抽象工廠確保它建立的所有產品都是同一變體，因此是相容的。
     */
    public function anotherUsefulFunctionB(AbstractProductA $collaborator): string;
}

class ConcreteProductB1 implements AbstractProductB
{
    public function usefulFunctionB(): string
    {
        return "產品 B1 的結果。";
    }

    public function anotherUsefulFunctionB(AbstractProductA $collaborator): string
    {
        $result = $collaborator->usefulFunctionA();

        return "B1 與 ({$result}) 協作的結果。";
    }
}

class ConcreteProductB2 implements AbstractProductB
{
    public function usefulFunctionB(): string
    {
        return "產品 B2 的結果。";
    }

    public function anotherUsefulFunctionB(AbstractProductA $collaborator): string
    {
        $result = $collaborator->usefulFunctionA();

        return "B2 與 ({$result}) 協作的結果。";
    }
}

/**
 * 客戶端程式碼僅透過抽象類型（AbstractFactory 和 AbstractProduct）與工廠及產品互動。
 */
function clientCode(AbstractFactory $factory)
{
    $productA = $factory->createProductA();
    $productB = $factory->createProductB();

    echo $productB->usefulFunctionB() . "\n";
    echo $productB->anotherUsefulFunctionB($productA) . "\n";
}

echo "Client: 使用第一個工廠類型測試客戶端程式碼：\n";
clientCode(new ConcreteFactory1());

echo "\n";

echo "Client: 使用第二個工廠類型測試相同的客戶端程式碼：\n";
clientCode(new ConcreteFactory2());
```

#### Output.txt: 執行結果

```text
Client: 使用第一個工廠類型測試客戶端程式碼：
產品 B1 的結果。
B1 與 (產品 A1 的結果。) 協作的結果。

Client: 使用第二個工廠類型測試相同的客戶端程式碼：
產品 B2 的結果。
B2 與 (產品 A2 的結果。) 協作的結果。
```

#### 實戰範例

此範例展示了如何使用抽象工廠來建立跨平台的 UI 範本（Twig 與 PHPTemplate），確保它們與對應的渲染引擎一致。

```php
<?php

namespace RefactoringGuru\AbstractFactory\RealWorld;

/**
 * 抽象工廠介面宣告了每種抽象產品類型的建立方法。
 */
interface TemplateFactory
{
    public function createTitleTemplate(): TitleTemplate;

    public function createPageTemplate(): PageTemplate;

    public function getRenderer(): TemplateRenderer;
}

/**
 * 具體工廠：建立 Twig 範本。
 */
class TwigTemplateFactory implements TemplateFactory
{
    public function createTitleTemplate(): TitleTemplate
    {
        return new TwigTitleTemplate();
    }

    public function createPageTemplate(): PageTemplate
    {
        return new TwigPageTemplate($this->createTitleTemplate());
    }

    public function getRenderer(): TemplateRenderer
    {
        return new TwigRenderer();
    }
}

/**
 * 具體工廠：建立 PHPTemplate 範本。
 */
class PHPTemplateFactory implements TemplateFactory
{
    public function createTitleTemplate(): TitleTemplate
    {
        return new PHPTemplateTitleTemplate();
    }

    public function createPageTemplate(): PageTemplate
    {
        return new PHPTemplatePageTemplate($this->createTitleTemplate());
    }

    public function getRenderer(): TemplateRenderer
    {
        return new PHPTemplateRenderer();
    }
}

/**
 * 產品介面：標題範本。
 */
interface TitleTemplate
{
    public function getTemplateString(): string;
}

class TwigTitleTemplate implements TitleTemplate
{
    public function getTemplateString(): string
    {
        return "<h1>{{ title }}</h1>";
    }
}

class PHPTemplateTitleTemplate implements TitleTemplate
{
    public function getTemplateString(): string
    {
        return "<h1><?= \$title; ?></h1>";
    }
}

/**
 * 產品介面：頁面範本。
 */
interface PageTemplate
{
    public function getTemplateString(): string;
}

abstract class BasePageTemplate implements PageTemplate
{
    protected $titleTemplate;

    public function __construct(TitleTemplate $titleTemplate)
    {
        $this->titleTemplate = $titleTemplate;
    }
}

class TwigPageTemplate extends BasePageTemplate
{
    public function getTemplateString(): string
    {
        $renderedTitle = $this->titleTemplate->getTemplateString();

        return <<<HTML
        <div class="page">
            $renderedTitle
            <article class="content">{{ content }}</article>
        </div>
        HTML;
    }
}

class PHPTemplatePageTemplate extends BasePageTemplate
{
    public function getTemplateString(): string
    {
        $renderedTitle = $this->titleTemplate->getTemplateString();

        return <<<HTML
        <div class="page">
            $renderedTitle
            <article class="content"><?= \$content; ?></article>
        </div>
        HTML;
    }
}

/**
 * 產品介面：範本渲染器。
 */
interface TemplateRenderer
{
    public function render(string $templateString, array $arguments = []): string;
}

class TwigRenderer implements TemplateRenderer
{
    public function render(string $templateString, array $arguments = []): string
    {
        return "Rendering Twig: " . $templateString; // 模擬渲染過程
    }
}

class PHPTemplateRenderer implements TemplateRenderer
{
    public function render(string $templateString, array $arguments = []): string
    {
        return "Rendering PHPTemplate: " . $templateString; // 模擬渲染過程
    }
}

/**
 * 頁面類別使用工廠。
 */
class Page
{
    public $title;
    public $content;

    public function __construct($title, $content)
    {
        $this->title = $title;
        $this->content = $content;
    }

    public function render(TemplateFactory $factory): string
    {
        $pageTemplate = $factory->createPageTemplate();
        $renderer = $factory->getRenderer();

        return $renderer->render($pageTemplate->getTemplateString(), [
            'title' => $this->title,
            'content' => $this->content
        ]);
    }
}

/**
 * 測試。
 */
$page = new Page('樣本頁面', '這是正文內容。');

echo "使用 PHPTemplate 工廠進行實際渲染測試：\n";
echo $page->render(new PHPTemplateFactory());
```

#### Output.txt: 執行結果

```text
使用 PHPTemplate 工廠進行實際渲染測試：
Rendering PHPTemplate: <div class="page">
    <h1><?= $title; ?></h1>
    <article class="content"><?= $content; ?></article>
</div>
```

### Python 範例

#### 概念範例

```python
from __future__ import annotations
from abc import ABC, abstractmethod

class AbstractFactory(ABC):
    """
    抽象工廠介面宣告了一組返回不同抽象產品的方法。
    """
    @abstractmethod
    def create_product_a(self) -> AbstractProductA:
        pass

    @abstractmethod
    def create_product_b(self) -> AbstractProductB:
        pass


class ConcreteFactory1(AbstractFactory):
    """
    具體工廠生產屬於特定變體的產品家族。
    """
    def create_product_a(self) -> AbstractProductA:
        return ConcreteProductA1()

    def create_product_b(self) -> AbstractProductB:
        return ConcreteProductB1()


class ConcreteFactory2(AbstractFactory):
    def create_product_a(self) -> AbstractProductA:
        return ConcreteProductA2()

    def create_product_b(self) -> AbstractProductB:
        return ConcreteProductB2()


class AbstractProductA(ABC):
    @abstractmethod
    def useful_function_a(self) -> str:
        pass


class ConcreteProductA1(AbstractProductA):
    def useful_function_a(self) -> str:
        return "產品 A1 的結果。"


class ConcreteProductA2(AbstractProductA):
    def useful_function_a(self) -> str:
        return "產品 A2 的結果。"


class AbstractProductB(ABC):
    @abstractmethod
    def useful_function_b(self) -> str:
        pass

    @abstractmethod
    def another_useful_function_b(self, collaborator: AbstractProductA) -> str:
        pass


class ConcreteProductB1(AbstractProductB):
    def useful_function_b(self) -> str:
        return "產品 B1 的結果。"

    def another_useful_function_b(self, collaborator: AbstractProductA) -> str:
        result = collaborator.useful_function_a()
        return f"B1 與 ({result}) 協作的結果。"


class ConcreteProductB2(AbstractProductB):
    def useful_function_b(self) -> str:
        return "產品 B2 的結果。"

    def another_useful_function_b(self, collaborator: AbstractProductA) -> str:
        result = collaborator.useful_function_a()
        return f"B2 與 ({result}) 協作的結果。"


def client_code(factory: AbstractFactory) -> None:
    product_a = factory.create_product_a()
    product_b = factory.create_product_b()

    print(f"{product_b.useful_function_b()}")
    print(f"{product_b.another_useful_function_b(product_a)}")


if __name__ == "__main__":
    print("Client: 使用第一個工廠類型測試客戶端程式碼：")
    client_code(ConcreteFactory1())

    print("\n")

    print("Client: 使用第二個工廠類型測試相同的客戶端程式碼：")
    client_code(ConcreteFactory2())
```

#### Output.txt: 執行結果

```text
Client: 使用第一個工廠類型測試客戶端程式碼：
產品 B1 的結果。
B1 與 (產品 A1 的結果。) 協作的結果。

Client: 使用第二個工廠類型測試相同的客戶端程式碼：
產品 B2 的結果。
B2 與 (產品 A2 的結果。) 協作的結果。
```
