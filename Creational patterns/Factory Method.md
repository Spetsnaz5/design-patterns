# 工廠方法模式 (Factory Method)

![工廠方法](https://refactoring.guru/images/patterns/content/factory-method/factory-method-en.png)

## 意圖 (Intent)

**工廠方法**是一種創建型設計模式，其在父類別中提供一個創建物件的介面，但允許子類別決定實例化哪一個類別。這使得類別的實例化推遲到子類別進行。

---

## 問題 (Problem)

假設你正在開發一款物流管理應用程式。最初版本只能處理卡車運輸，因此大部分程式碼都位於 `Truck` 類別中。

一段時間後，應用程式變得越來越受歡迎，你每天都能收到十幾次來自海運公司的請求，希望將海上物流功能加入應用程式。

![問題示意圖](https://refactoring.guru/images/patterns/diagrams/factory-method/problem1-en.png)

這是一個好消息，但程式碼要怎麼辦呢？目前，大部分程式碼都與 `Truck` 類別耦合。在程式中加入 `Ship` 類別需要修改整個程式碼庫。此外，如果你以後決定在應用程式中加入另一種運輸方式，很可能需要再次對程式碼進行大規模修改。

最後，你將不得不面對非常糟糕的程式碼：在整個程式中充斥著切換運輸方式的條件分支。

---

## 解決方案 (Solution)

工廠方法模式建議你使用特殊的**工廠方法**代替直接的物件構造調用（即使用 `new` 運算子）。不用擔心，物件仍透過 `new` 運算子創建，只是該調用改在工廠方法內部進行。

![解決方案示意圖](https://refactoring.guru/images/patterns/diagrams/factory-method/solution1-1.5x.png)

如此一來，你就可以在子類別中重寫工廠方法，從而改變其創建的產品類型。

但有一點點限制：僅當這些產品具有共同的基底類別或介面時，子類別才能返回不同類型的產品，同時基底類別中的工廠方法還應將其返回類型宣告為該介面。

---

## 結構 (Structure)

![結構圖](https://refactoring.guru/images/patterns/diagrams/factory-method/structure.png)

1.  **產品 (Product)**：宣告了所有具體產品都必須實作的介面。
2.  **具體產品 (Concrete Products)**：是產品介面的不同實作。
3.  **創建者 (Creator)**：類別宣告了返回產品物件的工廠方法。該方法的返回對象類型必須與產品介面相匹配。
    *   你可以將工廠方法宣告為抽象方法，強制每個子類別以不同的方式實作該方法。
    *   或者，你也可以在基礎工廠方法中返回預設產品類型。
4.  **具體創建者 (Concrete Creators)**：將重寫基礎工廠方法，使其返回不同類型的具體產品。

---

## 虛擬碼 (Pseudocode)

此範例演示了如何使用工廠方法開發跨平台 UI 元件，而無需將用戶端程式碼與具體 UI 類別耦合。

![範例圖](https://refactoring.guru/images/patterns/diagrams/factory-method/example.png)

```php
<?php

/**
 * 產品介面宣告了所有具體產品都必須實作的操作。
 */
interface Button
{
    public function render(): void;
    public function onClick(callable $f): void;
}

/**
 * 具體產品提供產品介面的各種實作。
 */
class WindowsButton implements Button
{
    public function render(): void
    {
        echo "渲染一個 Windows 風格的按鈕。\n";
    }

    public function onClick(callable $f): void
    {
        echo "綁定 Windows 按鈕點擊事件。\n";
    }
}

class HTMLButton implements Button
{
    public function render(): void
    {
        echo "渲染一個 HTML 標籤風格的按鈕。\n";
    }

    public function onClick(callable $f): void
    {
        echo "綁定瀏覽器按鈕點擊事件。\n";
    }
}

/**
 * 創建者類別宣告了返回產品物件的工廠方法。
 */
abstract class Dialog
{
    /**
     * 創建者可能還會提供一些預設的工廠方法實作。
     */
    abstract public function createButton(): Button;

    /**
     * 請注意，創建者的主要職責並非創建產品。通常，它包含一些核心業務邏輯，
     * 而這些邏輯依賴於工廠方法返回的產品物件。
     */
    public function render(): void
    {
        // 呼叫工廠方法來建立一個產品物件。
        $okButton = $this->createButton();
        // 現在，使用該產品。
        $okButton->onClick(function() {
            echo "點擊了按鈕！";
        });
        $okButton->render();
    }
}

/**
 * 具體創建者將重寫工廠方法，以改變其返回的產品類型。
 */
class WindowsDialog extends Dialog
{
    public function createButton(): Button
    {
        return new WindowsButton();
    }
}

class WebDialog extends Dialog
{
    public function createButton(): Button
    {
        return new HTMLButton();
    }
}

/**
 * 用戶端程式碼可以與任何具體創建者一起工作，只要它透過基礎介面與其通信即可。
 */
class Application
{
    private $dialog;

    public function initialize(): void
    {
        $config = 'Windows'; // 假設從設定檔讀取

        if ($config === 'Windows') {
            $this->dialog = new WindowsDialog();
        } elseif ($config === 'Web') {
            $this->dialog = new WebDialog();
        } else {
            throw new Exception("錯誤：未知的作業系統。");
        }
    }

    public function main(): void
    {
        $this->initialize();
        $this->dialog->render();
    }
}

// 執行應用程式
$app = new Application();
$app->main();
```

---

## 適用範圍 (Applicability)

*   **當你不知道程式碼需要處理的物件之確切類型及其依賴關係時。**
    工廠方法將建立產品的程式碼與實際使用產品的程式碼分離，從而能在不修改其他程式碼的情況下擴展產品建立的部分。
*   **當你希望為函式庫或框架的使用者提供擴充其內部元件的方法時。**
    繼承可能是擴展框架預設行為的最簡單方法。但框架如何知道何時該使用你的子類別而非標準元件呢？解決方案是讓框架將元件建立部分封裝在工廠方法中。
*   **當你希望透過重用現有物件來節省系統資源，而不是每次都重新建立物件時。**
    在處理大型、資源密集型物件（如資料庫連接、檔案系統等）時，這是一個常見的需求。

---

## 如何實現 (How to Implement)

1.  讓所有產品遵循同一介面。該介面必須宣告對所有產品都有意義的方法。
2.  在創建者類別中添加一個空的工廠方法。該方法的返回類型應符合通用的產品介面。
3.  在創建者的程式碼中，將所有對產品構造函數的直接調用（`new`）替換為對工廠方法的調用。
4.  為每種產品建立一個具體創建者子類別，並在其中重寫工廠方法，返回對應的產品。
5.  如果產品類型過多，可以考慮在基礎工廠方法中加入參數，根據參數返回不同產品。

---

## 優缺點 (Pros and Cons)

| 優點 | 缺點 |
| :--- | :--- |
| ✓ 你可以避免創建者與具體產品之間的緊密耦合。 | ✗ 為了實作該模式，你可能需要引入許多新的子類別，這可能會讓程式碼變得複雜。 |
| ✓ **單一職責原則**。你可以將產品建立程式碼放在程式中的單一位置，使程式碼更容易維護。 | |
| ✓ **開閉原則**。你可以在不修改現有用戶端程式碼的情況下，向應用程式中加入新的產品類型。 | |

---

## 與其他模式的關係 (Relations with Other Patterns)

*   許多設計從**工廠方法**（較簡單，可透過子類別進行客製化）開始，隨後演化為**抽象工廠**、**原型模式**或**生成器模式**（更靈活，但更複雜）。
*   **抽象工廠**模式通常基於一組工廠方法，但你也可以使用**原型模式**來實作。
*   你可以同時使用**工廠方法**與**疊代器模式 (Iterator)**，讓集合子類別返回不同類型的疊代器，並使其與集合相匹配。
*   **原型模式**並不基於繼承，因此沒有繼承帶來的缺點。但它需要對被複製物件進行複雜的初始化。工廠方法基於繼承，但不需要初始化步驟。
*   工廠方法是**範本方法模式 (Template Method)** 的一個特殊形式。同時，工廠方法可以作為大型範本方法中的一個步驟。
