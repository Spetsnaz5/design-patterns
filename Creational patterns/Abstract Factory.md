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

此範例展示了如何使用抽象工廠來建立跨平台的 UI 元素（按鈕、勾選框），確保它們與作業系統風格一致。

![範例圖](https://refactoring.guru/images/patterns/diagrams/abstract-factory/example.png)

```php
<?php

/**
 * 抽象工廠介面宣告了一組用於建立各種產品的方法。
 */
interface GUIFactory
{
    public function createButton(): Button;
    public function createCheckbox(): Checkbox;
}

/**
 * 具體工廠會實作抽象工廠的方法，並返回對應作業系統的產品。
 */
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

/**
 * 產品家族中的產品介面。
 */
interface Button
{
    public function paint(): void;
}

/**
 * 具體產品。
 */
class WinButton implements Button
{
    public function paint(): void
    {
        echo "渲染 Windows 風格按鈕。\n";
    }
}

class MacButton implements Button
{
    public function paint(): void
    {
        echo "渲染 macOS 風格按鈕。\n";
    }
}

/**
 * 另一個產品介面。
 */
interface Checkbox
{
    public function paint(): void;
}

class WinCheckbox implements Checkbox
{
    public function paint(): void
    {
        echo "渲染 Windows 風格勾選框。\n";
    }
}

class MacCheckbox implements Checkbox
{
    public function paint(): void
    {
        echo "渲染 macOS 風格勾選框。\n";
    }
}

/**
 * 用戶端程式碼僅透過抽象介面與工廠和產品互動。
 */
class Application
{
    private $factory;
    private $button;
    private $checkbox;

    public function __construct(GUIFactory $factory)
    {
        $this->factory = $factory;
    }

    public function createUI(): void
    {
        $this->button = $this->factory->createButton();
        $this->checkbox = $this->factory->createCheckbox();
    }

    public function paint(): void
    {
        $this->button->paint();
        $this->checkbox->paint();
    }
}

/**
 * 應用程式根據環境選擇具體工廠。
 */
function run()
{
    $os = 'Windows'; // 模擬作業系統偵測

    if ($os === 'Windows') {
        $factory = new WinFactory();
    } else {
        $factory = new MacFactory();
    }

    $app = new Application($factory);
    $app->createUI();
    $app->paint();
}

run();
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
