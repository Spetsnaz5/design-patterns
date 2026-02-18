# Singleton 設計模式

## 1. Intent (意圖)
![singleton](../images/singleton.png)
單例模式 (Singleton) 是一種創建型設計模式，它確保一個類別只有一個實例，並提供一個存取該實例的全域節點。

## 2. Problem (問題)
![singleton-problem](../images/singleton-problem.png)
單例模式同時解決兩個問題（這違反了單一職責原則）：
1. **確保一個類別只有一個實例**：通常是為了控制對某些共享資源（例如資料庫或檔案）的存取。與普通類別不同，單例模式的建構子會回傳之前已經建立好的那個物件。
2. **為該實例提供全域存取點**：類似全域變數，單例模式讓你可以從程式單的任何地方存取某個物件，但它能保護該實例不被其他程式碼覆蓋。

## 3. 如何實作 (How to Implement)
1. **新增私有靜態欄位**：在類別中新增一個私有靜態欄位來儲存單例實例。
2. **宣告公共靜態建立方法**：宣告一個公共靜態建立方法（通常命名為 `getInstance`）來獲取單例實例。
3. **實作延遲初始化**：在靜態方法中，僅在首次呼叫時建立新物件並儲存，後續呼叫則返回該儲存的實例。
4. **將建構函式設為私有**：防止外部透過 `new` 運算子建立實例。
5. **更新客戶端程式碼**：將所有直接呼叫建構函式的地方替換為呼叫其靜態建立方法。

## 4. Structure (物件結構)

```text
+-------------------------------------+
|              Singleton              |
+-------------------------------------+
| - static $instances: array          |
+-------------------------------------+
| - __construct()                     |
| - __clone()                         |
| - __wakeup()                        |
| + static getInstance(): Singleton   |
| + someBusinessLogic()               |
+-------------------------------------+
```

**詳細解說：**
1.  **Singleton 類別**：
    *   宣告一個名為 `getInstance` 的靜態方法，該方法是用來獲取單例實例的唯一途徑。
    *   `getInstance` 方法會檢查是否已經建立了實例。如果沒有，它會建立一個新實例並將其儲存在靜態欄位中；如果已經存在，則直接回傳該實例。
2.  **私有建構子 (Private Constructor)**：
    *   Singleton 的建構子必須對客戶端程式碼隱藏（設為 private 或 protected），以防止透過 `new` 運算子直接建立物件。
3.  **禁止複製與反序列化**：
    *   在 PHP 等語言中，還需要將 `__clone` 和 `__wakeup` 方法設為私有或拋出異常，以防止透過複製或反序列化產生新的實例。

## 5. Applicability (適用性)
當程式中某個類別應只有一個實例，並供所有客戶端使用時（例如，程式不同部分共享的單一資料庫物件），請使用單例模式。它比全域變數提供更嚴格的控制，保證只有一個實例，且除了單例類別本身，沒有其他程式碼可以替換快取的實例。

### 使用場景範例 (PHP)

**場景一：資料庫連線 (Database Connection)**
這是最常見的單例模式應用。建立資料庫連線消耗資源且費時，在一個請求的生命週期中，通常只需要一個連線實例即可處理所有的資料庫操作。

```php
class Database {
    private static $instances = [];
    private $pdo;

    private function __construct() {
        $dsn = 'mysql:host=localhost;dbname=testdb';
        $username = 'root';
        $password = '';
        
        try {
            $this->pdo = new PDO($dsn, $username, $password);
            $this->pdo->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);
        } catch (PDOException $e) {
            die("Connection failed: " . $e->getMessage());
        }
    }

    protected function __clone() { }

    public function __wakeup() {
        throw new \Exception("Cannot unserialize a singleton.");
    }

    public static function getInstance() {
        $cls = static::class;
        if (!isset(self::$instances[$cls])) {
            self::$instances[$cls] = new static();
        }
        return self::$instances[$cls];
    }

    public function getConnection() {
        return $this->pdo;
    }
}

// 使用方式
$db = Database::getInstance()->getConnection();
```

**場景二：應用程式設定管理 (Configuration Manager)**
應用程式通常會有全域的設定（例如 API 金鑰、網站標題等）。使用單例模式可以確保這些設定只被讀取一次，並且在應用程式的任何地方都能以一致的方式存取。

```php
class Config {
    private static $instances = [];
    private $settings = [];

    private function __construct() {
        $this->settings = [
            'app_name' => 'My Awesome App',
            'version' => '1.0.0',
            'debug_mode' => true
        ];
    }

    protected function __clone() { }

    public function __wakeup() {
        throw new \Exception("Cannot unserialize a singleton.");
    }

    public static function getInstance() {
        $cls = static::class;
        if (!isset(self::$instances[$cls])) {
            self::$instances[$cls] = new static();
        }
        return self::$instances[$cls];
    }

    public function get($key) {
        return $this->settings[$key] ?? null;
    }
}

// 使用方式
$appName = Config::getInstance()->get('app_name');
```

**場景三：日誌記錄器 (Logger)**
當系統中多個不同的服務或模組都需要寫入同一個日誌檔案時，使用單例可以避免同時開啟多個檔案控制代碼，確保寫入順序並節省資源。

```php
class Logger {
    private static $instances = [];
    private $logFile;

    private function __construct() {
        $this->logFile = fopen('app.log', 'a');
    }

    protected function __clone() { }

    public function __wakeup() {
        throw new \Exception("Cannot unserialize a singleton.");
    }

    public static function getInstance() {
        $cls = static::class;
        if (!isset(self::$instances[$cls])) {
            self::$instances[$cls] = new static();
        }
        return self::$instances[$cls];
    }

    public function log($message) {
        $timestamp = date('Y-m-d H:i:s');
        fwrite($this->logFile, "[$timestamp] $message" . PHP_EOL);
    }
    
    public function __destruct() {
        if ($this->logFile) {
            fclose($this->logFile);
        }
    }
}

// 使用方式
Logger::getInstance()->log('User logged in');
```

## 6. Pseudocode (範例)

### PHP 範例

```php
<?php

namespace RefactoringGuru\Singleton\Conceptual;

/**
 * The Singleton class defines the `GetInstance` method that serves as an
 * alternative to constructor and lets clients access the same instance of this
 * class over and over.
 * 
 * 單例類別定義了 `getInstance` 方法，作為建構子的替代方案，讓客戶端可以反覆存取該類別的同一個實例。
 */
class Singleton
{
    /**
     * The Singleton's instance is stored in a static field. This field is an
     * array, because we'll allow our Singleton to have subclasses. Each item in
     * this array will be an instance of a specific Singleton's subclass. You'll
     * see how this works in a moment.
     * 
     * 單例的實例儲存在靜態欄位中。這個欄位是一個陣列，因為我們允許單例有子類別。
     * 這個陣列中的每個項目都將是特定單例子類別的實例。你稍後會看到這是如何運作的。
     */
    private static $instances = [];

    /**
     * The Singleton's constructor should always be private to prevent direct
     * construction calls with the `new` operator.
     * 
     * 單例的建構子應該始終是私有的，以防止透過 `new` 運算子進行直接構建呼叫。
     */
    protected function __construct()
    {
    }

    /**
     * Singletons should not be cloneable.
     * 
     * 單例不應是可複製的。
     */
    protected function __clone()
    {
    }

    /**
     * Singletons should not be restorable from strings.
     * 
     * 單例不應能從字串中還原（反序列化）。
     */
    public function __wakeup()
    {
        throw new \Exception("Cannot unserialize a singleton.");
    }

    /**
     * This is the static method that controls the access to the singleton
     * instance. On the first run, it creates a singleton object and places it
     * into the static field. On subsequent runs, it returns the client existing
     * object stored in the static field.
     *
     * This implementation lets you subclass the Singleton class while keeping
     * just one instance of each subclass around.
     * 
     * 這是控制存取單例實例的靜態方法。在第一次執行時，它會建立一個單例物件並將其放入靜態欄位中。
     * 在後續執行中，它會向客戶端回傳儲存在靜態欄位中的現有物件。
     *
     * 此實作讓你可以繼承 Singleton 類別，同時讓每個子類別都只保持一個實例。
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
     * Finally, any singleton should define some business logic, which can be
     * executed on its instance.
     * 
     * 最後，任何單例都應該定義一些可以在其實例上執行的商業邏輯。
     */
    public function someBusinessLogic()
    {
        // ...
    }
}

/**
 * The client code.
 * 
 * 客戶端程式碼。
 */
function clientCode()
{
    $s1 = Singleton::getInstance();
    $s2 = Singleton::getInstance();

    if ($s1 === $s2) {
        echo "Singleton works, both variables contain the same instance.";
    } else {
        echo "Singleton failed, variables contain different instances.";
    }
}

clientCode();
```

### Python 範例

```python
from threading import Lock, Thread


class SingletonMeta(type):
    """
    This is a thread-safe implementation of Singleton.
    
    這是一個執行緒安全的單例實作。
    """

    _instances = {}

    _lock: Lock = Lock()
    """
    We now have a lock object that will be used to synchronize threads during
    first access to the Singleton.
    
    我們現在有一個鎖物件，將用於在第一次存取單例時同步執行緒。
    """

    def __call__(cls, *args, **kwargs):
        """
        Possible changes to the value of the `__init__` argument do not affect
        the returned instance.
        
        `__init__` 引數值的可能更改不會影響回傳的實例。
        """
        with cls._lock:
            if cls not in cls._instances:
                instance = super().__call__(*args, **kwargs)
                cls._instances[cls] = instance
        return cls._instances[cls]


class Singleton(metaclass=SingletonMeta):
    value: str = None
    """
    We'll use this property to prove that our Singleton really works.
    
    我們將使用此屬性來證明我們的單例確實有效。
    """

    def __init__(self, value: str) -> None:
        self.value = value

    def some_business_logic(self):
        """
        Finally, any singleton should define some business logic, which can be
        executed on its instance.
        
        最後，任何單例都應該定義一些可以在其實例上執行的商業邏輯。
        """


def test_singleton(value: str) -> None:
    singleton = Singleton(value)
    print(singleton.value)


if __name__ == "__main__":
    # The client code.
    # 客戶端程式碼。
    print("If you see the same value, then singleton was reused (yay!)\n"
          "If you see different values, "
          "then 2 singletons were created (booo!!)\n\n"
          "RESULT:\n")

    process1 = Thread(target=test_singleton, args=("FOO",))
    process2 = Thread(target=test_singleton, args=("BAR",))
    process1.start()
    process2.start()
```

## 7. Pros and Cons (優點和缺點)

**優點：**
*   你可以確保一個類別只有一個實例。
*   你獲得了一個指向該實例的全域存取點。
*   該單例物件僅在首次被請求時才會初始化（延遲初始化/Lazy Initialization）。

**缺點：**
*   違反了單一職責原則。該模式同時解決了兩個問題。
*   該模式在多執行緒環境下需要進行特殊處理，以避免多個執行緒多次建立單例物件。
*   單例的客戶端程式碼單元測試可能會比較困難，因為許多測試框架依賴於繼承來建立模擬物件（mock objects）。由於單例類別的建構子是私有的，而且在大部分語言中無法覆蓋靜態方法，因此你需要想出一些創造性的方法來模擬單例。
*   可能隱藏類別之間的依賴關係，導致程式碼耦合度過高。