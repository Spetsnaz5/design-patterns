# 單例模式 (Singleton)

![單例模式](https://refactoring.guru/images/patterns/content/singleton/singleton.png)

## 意圖 (Intent)

**單例**是一種創建型設計模式，讓你能夠確保一個類別只有一個實例，並為該實例提供一個全域存取點。

---

## 問題 (Problem)

單例模式同時解決了兩個問題，但這違反了「單一職責原則」：

1.  **確保一個類別只有一個實例**：最常見的原因是控制對共享資源（如資料庫或檔案）的存取。
2.  **為該實例提供全域存取點**：就像全域變數一樣，單例模式讓你從程式的任何地方存取物件，但它也保護該實例不被其他程式碼覆蓋。

![問題示意圖](https://refactoring.guru/images/patterns/content/singleton/singleton-comic-1-en.png)

---

## 解決方案 (Solution)

所有單例的實作都有以下兩個共同步驟：

1.  將預設建構函數設為 **私有 (Private)**，防止其他物件使用 `new` 運算子。
2.  建立一個 **靜態 (Static)** 建立方法。該方法會呼叫私有建構函數來建立物件，並將其保存在靜態欄位中。後續所有對該方法的呼叫都將返回快取的物件。

---

## 結構 (Structure)

![結構圖](https://refactoring.guru/images/patterns/diagrams/singleton/structure-en-1.5x.png)

單例模式的結構包含以下主要元件：

1.  **單例類別 (Singleton Class)**：
    *   宣告一個**私有靜態欄位**（例如 `instance`），用來儲存該類別唯一的實例。
    *   宣告一個**公有靜態方法**（例如 `getInstance()`），作為存取該實例的唯一入口點。
    *   將**建構函數 (Constructor)** 設為私有，防止外部透過 `new` 關鍵字直接建立物件。
2.  **延遲初始化 (Lazy Initialization)**：
    *   在 `getInstance()` 方法內部，首先檢查靜態欄位是否為空。若為空，則呼叫私有建構函數建立實例並賦值給欄位；若已存在，則直接返回該實例。
3.  **用戶端程式碼 (Client Code)**：
    *   僅透過單例類別的靜態方法來獲取物件實例，這確保了所有用戶端存取的都是同一個物件。

---

## 虛擬碼 (Pseudocode)

在本範例中，**單例**模式用於確保應用程式與資料庫的連接始終使用同一個物件實例。

資料庫連接類別將其建構函數設為私有，並提供一個靜態方法（如 `getInstance`）來控制實例的建立。當第一次呼叫該方法時，它會建立一個連線物件並將其儲存在靜態變數中；隨後的呼叫則直接返回該快取的實例。這確保了整個程式碼庫中所有需要存取資料庫的元件都共用同一個連線，從而節省系統資源。

```php
<?php

// Database 類別定義 `getInstance` 方法，
// 讓客戶端在整個程式中存取同一個資料庫連線實例。
class Database
{
    // 儲存 Singleton 實例的欄位應宣告為 static。
    private static ?Database $instance = null;

    // Singleton 的建構子應始終為 private，
    // 以防止直接使用 `new` 運算子進行建構呼叫。
    private function __construct()
    {
        // 一些初始化程式碼，例如實際連線到資料庫伺服器。
        // ...
    }

    // 控制 Singleton 實例存取的靜態方法。
    public static function getInstance(): Database
    {
        if (self::$instance === null) {
            // 確保在此執行緒等待鎖釋放期間，
            // 實例尚未被另一個執行緒初始化。
            self::$instance = new Database();
        }
        return self::$instance;
    }

    // 最後，任何 Singleton 都應該定義一些可以在其實例上執行的業務邏輯。
    public function query(string $sql): void
    {
        // 例如，應用程式的所有資料庫查詢都通過此方法。
        // 因此，你可以在這裡放置節流或快取邏輯。
        // ...
    }
}

class Application
{
    public function main(): void
    {
        $foo = Database::getInstance();
        $foo->query('SELECT ...');
        // ...
        $bar = Database::getInstance();
        $bar->query('SELECT ...');
        // `bar` 變數將包含與 `foo` 變數相同的物件。
    }
}


// 使用範例
$app = new Application();
$app->main();
```

---

## 適用範圍 (Applicability)

*   當程式中的某個類別對於所有客戶端應只有一個可用實例時（例如共享的資料庫物件）。
*   當你需要對全域變數進行更嚴格的控制時。

---

## 如何實現 (How to Implement)

1.  在類別中添加一個私有靜態欄位，用於儲存單例實例。
2.  宣告一個公有靜態建立方法用於獲取單例實例。
3.  在靜態方法中實現「延遲初始化 (Lazy Initialization)」。
4.  將類別的建構函數設為私有。
5.  檢查客戶端程式碼，將所有直接呼叫建構函數的地方替換為呼叫靜態建立方法。

---

## 優缺點 (Pros and Cons)

| 優點 | 缺點 |
| :--- | :--- |
| ✓ 確保類別只有一個實例。 | ✗ 違反單一職責原則。 |
| ✓ 獲得該實例的全域存取點。 | ✗ 可能掩蓋不良設計（例如組件過度耦合）。 |
| ✓ 僅在首次請求時才初始化。 | ✗ 在多執行緒環境下需要特殊處理。 |
| | ✗ 可能難以進行單元測試（難以模擬實例）。 |

---

## 與其他模式的關係 (Relations with Other Patterns)

*   **外觀模式 (Facade)** 類別通常可以轉換為單例，因為在大多數情況下，單個外觀物件就足夠了。
*   如果您將物件的所有共享狀態簡化為只有一個 **享元模式 (Flyweight)** 物件，那麼它就會與單例相似。傳送這兩個模式之間有兩個根本區別：
    1.  單例應該只有一個實例，而享元類別可以有多個具有不同內在狀態的實例。
    2.  單例物件可以是可變的（Mutable），而享元物件是不可變的（Immutable）。
*   **抽象工廠 (Abstract Factory)**、**生成器 (Builder)** 和 **原型模式 (Prototype)** 都可以實作為單例模式。

---

## 程式碼範例 (Code Examples)

### PHP 範例

#### 概念範例

```php
<?php

namespace RefactoringGuru\Singleton\Conceptual;

/**
 * 單例類別定義了 `getInstance` 方法，讓用戶端存取該類別的唯一實例。
 */
class Singleton
{
    /**
     * 單例實例儲存在靜態屬性中。這裡使用陣列是為了支援子類別化。
     */
    private static $instances = [];

    /**
     * 建構函數應始終為私有，以防止透過 `new` 運算子直接呼叫。
     */
    protected function __construct() { }

    /**
     * 單例不應該被克隆。
     */
    protected function __clone() { }

    /**
     * 單例不應該被反序列化。
     */
    public function __wakeup()
    {
        throw new \Exception("無法反序列化單例。");
    }

    /**
     * 這是控制單例實例存取的靜態方法。
     */
    public static function getInstance(): Singleton
    {
        $cls = static::class;
        if (!isset(self::$instances[$cls])) {
            self::$instances[$cls] = new static();
        }

        return self::$instances[$cls];
    }

    /**
     * 單例應定義一些業務邏輯。
     */
    public function someBusinessLogic()
    {
        // ...
    }
}

/**
 * 客戶端程式碼。
 */
function clientCode()
{
    $s1 = Singleton::getInstance();
    $s2 = Singleton::getInstance();
    if ($s1 === $s2) {
        echo "單例運作正常，兩個變數包含相同的實例。";
    } else {
        echo "單例失敗，變數包含不同的實例。";
    }
}

clientCode();
```

#### Output.txt: 執行結果

```text
單例運作正常，兩個變數包含相同的實例。
```

#### 實戰範例

此範例展示了如何使用單例模式來管理全域日誌記錄器（Logger）和配置管理（Config）。

```php
<?php

namespace RefactoringGuru\Singleton\RealWorld;

/**
 * 如果您需要在應用程式中支援多種類型的單例，可以在基底類別中定義單例的基本特徵，
 * 同時將實際的業務邏輯（如日誌記錄）移至子類別。
 */
class Singleton
{
    /**
     * 實際單例的實例幾乎總是儲存在靜態欄位中。
     * 在本例中，靜態欄位是一個陣列，每個單例子類別都可以在其中儲存自己的實例。
     */
    private static $instances = [];

    /**
     * 單例的建構函數不應該是公有的。
     * 但是，如果我們想允許子類別化，它也不能是私有的。
     */
    protected function __construct() { }

    /**
     * 單例不允許克隆和反序列化。
     */
    protected function __clone() { }

    public function __wakeup()
    {
        throw new \Exception("無法反序列化單例。");
    }

    /**
     * 用於獲取單例實例的方法。
     */
    public static function getInstance()
    {
        $subclass = static::class;
        if (!isset(self::$instances[$subclass])) {
            // 請注意，這裡我們使用了 "static" 關鍵字而不是實際的類別名稱。
            // 在此上下文中，"static" 關鍵字表示「當前類別的名稱」。
            // 這個細節非常重要，因為當在子類別上呼叫該方法時，
            // 我們希望在此處建立該子類別的實例。

            self::$instances[$subclass] = new static();
        }
        return self::$instances[$subclass];
    }
}

/**
 * 日誌類別是單例模式最著名且廣受好評的用途。
 * 在大多數情況下，您需要一個單一的日誌物件來寫入單一的日誌檔案（控制共享資源）。
 * 您還需要一種方便的方法來從應用程式的任何內容中存取該實例（全域存取點）。
 */
class Logger extends Singleton
{
    /**
     * 日誌檔案的檔案指標資源。
     */
    private $fileHandle;

    /**
     * 由於單例的建構函數僅被呼叫一次，因此始終僅開啟一個檔案資源。
     *
     * 請注意，為了簡單起見，我們在此處開啟主控台串流 (stdout) 而不是實際檔案。
     */
    protected function __construct()
    {
        $this->fileHandle = fopen('php://stdout', 'w');
    }

    /**
     * 將日誌項目寫入開啟的檔案資源。
     */
    public function writeLog(string $message): void
    {
        $date = date('Y-m-d');
        fwrite($this->fileHandle, "$date: $message\n");
    }

    /**
     * 一個方便的捷徑，用於減少客戶端程式碼記錄訊息所需的程式碼量。
     */
    public static function log(string $message): void
    {
        $logger = static::getInstance();
        $logger->writeLog($message);
    }
}

/**
 * 將單例模式應用於配置存儲也是一種常見做法。
 * 通常您需要從程式的許多不同地方存取應用程式配置。
 * 單例為您提供了這種便利。
 */
class Config extends Singleton
{
    private $hashmap = [];

    public function getValue(string $key): string
    {
        return $this->hashmap[$key];
    }

    public function setValue(string $key, string $value): void
    {
        $this->hashmap[$key] = $value;
    }
}

/**
 * 客戶端程式碼。
 */
Logger::log("程式已啟動！");

// 比較 Logger 單例的實例。
$l1 = Logger::getInstance();
$l2 = Logger::getInstance();
if ($l1 === $l2) {
    Logger::log("Logger 擁有單一實例。");
} else {
    Logger::log("Logger 是不同的。");
}

// 檢查 Config 單例如何儲存資料...
$config1 = Config::getInstance();
$login = "test_login";
$password = "test_password";
$config1->setValue("login", $login);
$config1->setValue("password", $password);

// ...以及如何還原它。
$config2 = Config::getInstance();
if (
    $login == $config2->getValue("login") &&
    $password == $config2->getValue("password")
) {
    Logger::log("Config 單例也運行正常。");
}

Logger::log("程式已結束！");
```

#### Output.txt: 執行結果

```text
程式已啟動！
Logger 擁有單一實例。
Config 單例也運行正常。
程式已結束！
```

### Python 範例

#### 概念範例

```python
class SingletonMeta(type):
    """
    在 Python 中，單例可以透過多種方式實現，包括：基底類別、裝飾器、元類別。
    我們將使用元類別 (metaclass)，因為它最適合此目的。
    """

    _instances = {}

    def __call__(cls, *args, **kwargs):
        """
        對 `__init__` 參數值的可能更改不會影響返回的實例。
        """
        if cls not in cls._instances:
            instance = super().__call__(*args, **kwargs)
            cls._instances[cls] = instance
        return cls._instances[cls]


class Singleton(metaclass=SingletonMeta):
    def some_business_logic(self):
        """
        單例應定義一些業務邏輯。
        """
        # ...


if __name__ == "__main__":
    # 客戶端程式碼。

    s1 = Singleton()
    s2 = Singleton()

    if id(s1) == id(s2):
        print("單例運作正常，兩個變數包含相同的實例。")
    else:
        print("單例失敗，變數包含不同的實例。")
```

#### Output.txt: 執行結果

```text
單例運作正常，兩個變數包含相同的實例。
```
