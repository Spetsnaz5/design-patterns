# Proxy 設計模式

## 1. Intent (意圖)
![proxy](../images/proxy.png)
代理模式 (Proxy) 是一種結構型設計模式，它能讓你提供另一個物件的替代品或佔位符。代理控制著對原物件的存取，並允許在將請求提交給原物件前後進行一些處理。

## 2. Problem (問題)
當需要控制對一個耗費大量系統資源且不常使用的物件的存取時，會遇到問題。直接在物件類別中實作延遲初始化可能不可行，特別是對於第三方函式庫，這會導致程式碼重複。

## 3. 如何實作 (How to Implement)
1.  建立服務介面，使代理和服務物件可互換；若不可行，則讓代理成為服務的子類別。
2.  建立代理類別，其中包含對服務物件的引用，並通常管理其生命週期。
3.  實作代理方法，以在其將呼叫委派給實際服務物件之前或之後執行其特定目的。
4.  考慮引入一個建立方法，以決定返回代理還是實際服務。
5.  實作服務物件的延遲初始化。

## 4. Structure (物件結構)

```text
+-----------------------+           +-----------------------+
|<<interface>>Interface |           |        Client         |
+-----------------------+           +-----------------------+
| + operation()         |<----------|                       |
+-----------+-----------+           +-----------+-----------+
            ^                                   |
            |                                   |
    +-------+-------+                           |
    |               |                           |
+-----------+   +-----------+                   |
|  Service  |   |   Proxy   |                   |
+-----------+   +-----------+<------------------+
| + operation()|  | - service |
+-----------+   +-----------+
                | + operation()|
                +-----------+
```

**詳細解說：**
1.  **Service Interface (服務介面)**：宣告了服務的介面。代理必須遵循該介面才能偽裝成服務物件。
2.  **Service (服務)**：類別包含了一些有用的商業邏輯。
3.  **Proxy (代理)**：類別包含一個同樣指向服務物件的參考欄位。通常代理會負責管理服務物件的整個生命週期。

## 5. Applicability (適用性)
代理模式的常見用途包括：延遲初始化（虛擬代理）、存取控制（保護代理）、遠端服務的本地執行（遠端代理）、請求日誌（日誌代理）、快取請求結果（快取代理），以及智慧引用（管理重量級物件的生命週期）。

### 使用場景範例 (PHP)

**場景一：快取代理**
對資料庫查詢結果進行快取。

```php
interface Database { public function query(string $sql): array; }
class RealDatabase implements Database { public function query(string $sql): array { return ["result"]; } }

class CachedDatabaseProxy implements Database {
    private $realDatabase, $cache = [];
    public function __construct(RealDatabase $db) { $this->realDatabase = $db; }
    public function query(string $sql): array {
        if (!isset($this->cache[$sql])) $this->cache[$sql] = $this->realDatabase->query($sql);
        return $this->cache[$sql];
    }
}
```

## 6. Pseudocode (範例)

### PHP 範例

```php
<?php

namespace RefactoringGuru\Proxy\Conceptual;

/**
 * The Subject interface declares common operations for both RealSubject and the
 * Proxy.
 * 
 * Subject 介面為 RealSubject 和 Proxy 宣告了通用操作。
 */
interface Subject
{
    public function request(): void;
}

/**
 * The RealSubject contains some core business logic.
 * 
 * RealSubject 包含一些核心商業邏輯。
 */
class RealSubject implements Subject
{
    public function request(): void
    {
        echo "RealSubject: Handling request.\n";
    }
}

/**
 * The Proxy has an interface identical to the RealSubject.
 * 
 * Proxy 具有與 RealSubject 相同的介面。
 */
class Proxy implements Subject
{
    private $realSubject;

    public function __construct(RealSubject $realSubject)
    {
        $this->realSubject = $realSubject;
    }

    /**
     * The most common applications of the Proxy pattern are lazy loading,
     * caching, controlling the access, logging, etc.
     */
    public function request(): void
    {
        if ($this->checkAccess()) {
            $this->realSubject->request();
            $this->logAccess();
        }
    }

    private function checkAccess(): bool
    {
        echo "Proxy: Checking access prior to firing a real request.\n";
        return true;
    }

    private function logAccess(): void
    {
        echo "Proxy: Logging the time of request.\n";
    }
}

function clientCode(Subject $subject)
{
    $subject->request();
}

$realSubject = new RealSubject();
$proxy = new Proxy($realSubject);
clientCode($proxy);
```

### Python 範例

```python
from abc import ABC, abstractmethod


class Subject(ABC):
    """
    The Subject interface declares common operations for both RealSubject and
    the Proxy.
    """

    @abstractmethod
    def request(self) -> None:
        pass


class RealSubject(Subject):
    """
    The RealSubject contains some core business logic.
    """

    def request(self) -> None:
        print("RealSubject: Handling request.")


class Proxy(Subject):
    """
    The Proxy has an interface identical to the RealSubject.
    """

    def __init__(self, real_subject: RealSubject) -> None:
        self._real_subject = real_subject

    def request(self) -> None:
        """
        The most common applications of the Proxy pattern are lazy loading,
        caching, controlling the access, logging, etc.
        """

        if self.check_access():
            self._real_subject.request()
            self.log_access()

    def check_access(self) -> bool:
        print("Proxy: Checking access prior to firing a real request.")
        return True

    def log_access(self) -> None:
        print("Proxy: Logging the time of request.", end="")


def client_code(subject: Subject) -> None:
    subject.request()


if __name__ == "__main__":
    real_subject = RealSubject()
    proxy = Proxy(real_subject)
    client_code(proxy)
```

## 7. Pros and Cons (優點和缺點)

**優點：**
*   你可以控制服務物件，即使客戶端不察覺。
*   即使服務物件還未準備好，代理也可以正常運作。
*   開閉原則：你可以在不對服務或客戶端進行修改的情況下建立新代理。

**缺點：**
*   程式碼可能會變得更加複雜。
*   服務的回應可能會有所延遲。
