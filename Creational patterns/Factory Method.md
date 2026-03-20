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

此範例展示了如何使用**工廠方法**模式在不將用戶端程式碼與具體 UI 類別耦合的情況下，建立跨平台的 UI 元素。

![工廠方法模式虛擬碼範例](https://refactoring.guru/images/patterns/diagrams/factory-method/example.png)

通用對話方塊（Dialog）類別使用按鈕（Button）來渲染其介面。雖然對話方塊在不同作業系統下的外觀略有不同，但其基本邏輯是一樣的。透過工廠方法，我們可以讓子類別（如 WindowsDialog 或 WebDialog）來決定建立哪種具體按鈕，而對話方塊基底類別只需負責處理通用的點擊事件即可。

```php
<?php

// 建立者類別宣告工廠方法，必須回傳產品類別的物件。
// 建立者的子類別通常提供此方法的實作。
abstract class Dialog
{
    // 建立者也可以提供工廠方法的預設實作。
    abstract public function createButton(): Button;

    // 注意，儘管名稱如此，建立者的主要職責並非建立產品。
    // 它通常包含依賴工廠方法回傳的產品物件的核心業務邏輯。
    // 子類別可以透過覆寫工廠方法並回傳不同類型的產品，間接改變業務邏輯。
    public function render(): void
    {
        // 呼叫工廠方法建立產品物件。
        $okButton = $this->createButton();
        // 使用產品。
        $okButton->onClick('closeDialog');
        $okButton->render();
    }
}

// 具體建立者覆寫工廠方法以改變回傳產品的類型。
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

// 產品介面宣告所有具體產品必須實作的操作。
interface Button
{
    public function render(): void;
    public function onClick(string $f): void;
}

// 具體產品提供產品介面的各種實作。
class WindowsButton implements Button
{
    public function render(): void
    {
        // 以 Windows 風格渲染按鈕。
    }

    public function onClick(string $f): void
    {
        // 綁定原生 OS 點擊事件。
    }
}

class HTMLButton implements Button
{
    public function render(): void
    {
        // 回傳按鈕的 HTML 表示。
    }

    public function onClick(string $f): void
    {
        // 綁定網頁瀏覽器點擊事件。
    }
}

class Application
{
    private Dialog $dialog;

    // 應用程式根據目前的設定或環境設定選擇建立者類型。
    public function initialize(): void
    {
        $config = readApplicationConfigFile();

        if ($config['OS'] === 'Windows') {
            $this->dialog = new WindowsDialog();
        } elseif ($config['OS'] === 'Web') {
            $this->dialog = new WebDialog();
        } else {
            throw new \Exception('Error! Unknown operating system.');
        }
    }

    // 客戶端透過基礎介面與具體建立者的實例一起工作。
    // 只要客戶端透過基礎介面與建立者合作，就可以傳入任何建立者的子類別。
    public function main(): void
    {
        $this->initialize();
        $this->dialog->render();
    }
}


// 使用範例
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

---

## 程式碼範例 (Code Examples)

### PHP 範例

#### 概念範例

```php
<?php

namespace RefactoringGuru\FactoryMethod\Conceptual;

/**
 * 創建者類別宣告了應該返回產品類別物件的工廠方法。
 * 創建者的子類別通常會提供該方法的實作。
 */
abstract class Creator
{
    /**
     * 創建者可能還會提供一些工廠方法的預設實作。
     */
    abstract public function factoryMethod(): Product;

    /**
     * 請注意，儘管其名稱如此，創建者的主要職責並不是建立產品。
     * 通常，它包含一些依賴於產品物件的核心業務邏輯。
     */
    public function someOperation(): string
    {
        // 呼叫工廠方法來建立一個產品物件。
        $product = $this->factoryMethod();
        // 現在，使用該產品。
        $result = "Creator: 相同的創建者程式碼剛剛與 " .
        $product->operation() . " 一起工作過。";

        return $result;
    }
}

/**
 * 具體創建者重寫工廠方法以更改生成的產品類型。
 */
class ConcreteCreator1 extends Creator
{
    public function factoryMethod(): Product
    {
        return new ConcreteProduct1();
    }
}

class ConcreteCreator2 extends Creator
{
    public function factoryMethod(): Product
    {
        return new ConcreteProduct2();
    }
}

/**
 * 產品介面宣告了所有具體產品都必須實作的操作。
 */
interface Product
{
    public function operation(): string;
}

/**
 * 具體產品提供產品介面的各種實作。
 */
class ConcreteProduct1 implements Product
{
    public function operation(): string
    {
        return "{ConcreteProduct1 的結果}";
    }
}

class ConcreteProduct2 implements Product
{
    public function operation(): string
    {
        return "{ConcreteProduct2 的結果}";
    }
}

/**
 * 客戶端程式碼透過創建者的基礎介面與具體創建者的實例合作。
 */
function clientCode(Creator $creator)
{
    echo "Client: 我不知道創建者的類別，但它仍然可以運作。\n" .  $creator->someOperation();
}

echo "App: 啟用了 ConcreteCreator1。\n";
clientCode(new ConcreteCreator1());
echo "\n\n";

echo "App: 啟用了 ConcreteCreator2。\n";
clientCode(new ConcreteCreator2());
```

#### Output.txt: 執行結果

```text
App: 啟用了 ConcreteCreator1。
Client: 我不知道創建者的類別，但它仍然可以運作。
Creator: 相同的創建者程式碼剛剛與 {ConcreteProduct1 的結果} 一起工作過。

App: 啟用了 ConcreteCreator2。
Client: 我不知道創建者的類別，但它仍然可以運作。
Creator: 相同的創建者程式碼剛剛與 {ConcreteProduct2 的結果} 一起工作過。
```

#### 實戰範例

此範例展示了如何使用工廠方法來建立社交網路連接器（Facebook 與 LinkedIn），讓應用程式在不依賴具體類別的情況下發佈訊息。

```php
<?php

namespace RefactoringGuru\FactoryMethod\RealWorld;

/**
 * 創建者：社交網路發佈工具。
 */
abstract class SocialNetworkPoster
{
    /**
     * 工廠方法。
     */
    abstract public function getSocialNetwork(): SocialNetworkConnector;

    /**
     * 創建者的主要邏輯。
     */
    public function post($content): void
    {
        $network = $this->getSocialNetwork();
        $network->logIn();
        $network->createPost($content);
        $network->logout();
    }
}

/**
 * 具體創建者：Facebook 發佈工具。
 */
class FacebookPoster extends SocialNetworkPoster
{
    private $login, $password;

    public function __construct(string $login, string $password)
    {
        $this->login = $login;
        $this->password = $password;
    }

    public function getSocialNetwork(): SocialNetworkConnector
    {
        return new FacebookConnector($this->login, $this->password);
    }
}

/**
 * 具體創建者：LinkedIn 發佈工具。
 */
class LinkedInPoster extends SocialNetworkPoster
{
    private $email, $password;

    public function __construct(string $email, string $password)
    {
        $this->email = $email;
        $this->password = $password;
    }

    public function getSocialNetwork(): SocialNetworkConnector
    {
        return new LinkedInConnector($this->email, $this->password);
    }
}

/**
 * 產品介面：社交網路連接器。
 */
interface SocialNetworkConnector
{
    public function logIn(): void;
    public function logOut(): void;
    public function createPost($content): void;
}

/**
 * 具體產品：Facebook 連接器。
 */
class FacebookConnector implements SocialNetworkConnector
{
    private $login, $password;

    public function __construct(string $login, string $password)
    {
        $this->login = $login;
        $this->password = $password;
    }

    public function logIn(): void
    {
        echo "發送 HTTP 請求以登入 Facebook：用戶 $this->login\n";
    }

    public function logOut(): void
    {
        echo "發送 HTTP 請求以登出 Facebook：用戶 $this->login\n";
    }

    public function createPost($content): void
    {
        echo "在 Facebook 動態時報上發佈訊息：$content\n";
    }
}

/**
 * 具體產品：LinkedIn 連接器。
 */
class LinkedInConnector implements SocialNetworkConnector
{
    private $email, $password;

    public function __construct(string $email, string $password)
    {
        $this->email = $email;
        $this->password = $password;
    }

    public function logIn(): void
    {
        echo "發送 HTTP 請求以登入 LinkedIn：用戶 $this->email\n";
    }

    public function logOut(): void
    {
        echo "發送 HTTP 請求以登出 LinkedIn：用戶 $this->email\n";
    }

    public function createPost($content): void
    {
        echo "在 LinkedIn 動態時報上發佈訊息：$content\n";
    }
}

/**
 * 測試。
 */
function clientCode(SocialNetworkPoster $creator)
{
    $creator->post("Hello world!");
}

echo "測試 Facebook 發佈工具：\n";
clientCode(new FacebookPoster("john_smith", "******"));

echo "\n\n測試 LinkedIn 發佈工具：\n";
clientCode(new LinkedInPoster("john_smith@example.com", "******"));
```

#### Output.txt: 執行結果

```text
測試 Facebook 發佈工具：
發送 HTTP 請求以登入 Facebook：用戶 john_smith
在 Facebook 動態時報上發佈訊息：Hello world!
發送 HTTP 請求以登出 Facebook：用戶 john_smith


測試 LinkedIn 發佈工具：
發送 HTTP 請求以登入 LinkedIn：用戶 john_smith@example.com
在 LinkedIn 動態時報上發佈訊息：Hello world!
發送 HTTP 請求以登出 LinkedIn：用戶 john_smith@example.com
```

### Python 範例

#### 概念範例

```python
from __future__ import annotations
from abc import ABC, abstractmethod


class Creator(ABC):
    """
    創建者類別宣告了應該返回產品類別物件的工廠方法。
    """

    @abstractmethod
    def factory_method(self):
        """
        創建者可能還會提供一些工廠方法的預設實作。
        """
        pass

    def some_operation(self) -> str:
        """
        請注意，創建者的主要職責並不是建立產品。
        通常，它包含一些依賴於產品物件的核心業務邏輯。
        """

        # 呼叫工廠方法來建立一個產品物件。
        product = self.factory_method()

        # 現在，使用該產品。
        result = f"Creator: 相同的創建者程式碼剛剛與 {product.operation()} 一起工作過。"

        return result


class ConcreteCreator1(Creator):
    def factory_method(self) -> Product:
        return ConcreteProduct1()


class ConcreteCreator2(Creator):
    def factory_method(self) -> Product:
        return ConcreteProduct2()


class Product(ABC):
    """
    產品介面宣告了所有具體產品都必須實作的操作。
    """

    @abstractmethod
    def operation(self) -> str:
        pass


class ConcreteProduct1(Product):
    def operation(self) -> str:
        return "{ConcreteProduct1 的結果}"


class ConcreteProduct2(Product):
    def operation(self) -> str:
        return "{ConcreteProduct2 的結果}"


def client_code(creator: Creator) -> None:
    """
    客戶端程式碼透過創建者的基礎介面與具體創建者的實例合作。
    """

    print(f"Client: 我不知道創建者的類別，但它仍然可以運作。\n"
          f"{creator.some_operation()}", end="")


if __name__ == "__main__":
    print("App: 啟用了 ConcreteCreator1。")
    client_code(ConcreteCreator1())
    print("\n")

    print("App: 啟用了 ConcreteCreator2。")
    client_code(ConcreteCreator2())
```

#### Output.txt: 執行結果

```text
App: 啟用了 ConcreteCreator1。
Client: 我不知道創建者的類別，但它仍然可以運作。
Creator: 相同的創建者程式碼剛剛與 {ConcreteProduct1 的結果} 一起工作過。

App: 啟用了 ConcreteCreator2。
Client: 我不知道創建者的類別，但它仍然可以運作。
Creator: 相同的創建者程式碼剛剛與 {ConcreteProduct2 的結果} 一起工作過。
```
