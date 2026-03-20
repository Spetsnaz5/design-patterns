# 代理模式 (Proxy)

![代理模式](https://refactoring.guru/images/patterns/content/proxy/proxy.png)

## 意圖 (Intent)

**代理**是一種結構型設計模式，讓你能夠提供物件的替代品或其佔位符。代理控制著對於原物件的存取，並允許在將請求提交給物件前後進行一些處理。

---

## 問題 (Problem)

為什麼要控制對於某個物件的存取呢？舉個例子：有一個消耗大量系統資源的巨型物件，你只是偶爾需要使用它，並非總是需要。

你可以實現延遲初始化：在實際需要時才建立該物件。但這會導致所有用戶端程式碼都需要包含延遲初始化邏輯，從而產生大量重複程式碼。

![問題示意圖](https://refactoring.guru/images/patterns/diagrams/proxy/problem-en-1.5x.png)

---

## 解決方案 (Solution)

代理模式建議新建一個與原服務物件介面相同的代理類別，然後更新應用程式以將代理物件傳遞給所有原始物件用戶端。代理類別接收到用戶端請求後會建立實際的服務物件，並將所有工作委派給它。

![解決方案示意圖](https://refactoring.guru/images/patterns/diagrams/proxy/solution-en-1.5x.png)

這有什麼好處呢？如果需要在類別的主要業務邏輯前後執行某些操作，代理讓你在無需修改該類別的情況下就能完成。由於代理與服務實作了相同的介面，因此它可以傳遞給任何預期接收服務物件的用戶端。

---

## 結構 (Structure)

![結構圖](https://refactoring.guru/images/patterns/diagrams/proxy/structure.png)

1.  **服務介面 (Service Interface)**：宣告了服務的介面。代理必須遵循該介面才能偽裝成服務物件。
2.  **服務 (Service)**：類別提供了具體的業務邏輯。
3.  **代理 (Proxy)**：類別包含一個引用欄位，指向服務物件。在代理完成其任務（如延遲初始化、日誌記錄、存取控制、快取等）後，會將請求傳遞給服務物件。
4.  **用戶端 (Client)**：能透過同一介面與服務或代理進行互動，所以你可以在任何預期使用服務物件的程式碼中傳遞代理。

---

## 虛擬碼 (Pseudocode)

此範例展示了如何使用**代理**模式來為第三方影片串流函式庫添加延遲初始化和快取功能。

![代理模式虛擬碼範例](https://refactoring.guru/images/patterns/diagrams/proxy/example.png)

代理類別實作了與原始服務相同的介面。當客戶端請求影片列表或資訊時，代理會先檢查其快取。如果快取中已有資料，代理會直接返回結果，而無需發送昂貴的網路請求。如果快取不存在，代理則會呼叫真實服務獲取資料並存入快取。這種方式對客戶端是透明的，因為它與代理互動的方式與跟原始服務互動的方式完全一致。

```php
<?php

// 遠端服務的介面。
interface ThirdPartyYouTubeLib
{
    public function listVideos(): array;
    public function getVideoInfo(string $id): array;
    public function downloadVideo(string $id): void;
}

// 服務連接器的具體實作。此類別的方法可以向 YouTube 請求資訊。
// 請求速度取決於使用者的網路連線以及 YouTube 的回應速度。
// 如果同時發出大量請求（即使請求的是相同資訊），應用程式會變慢。
class ThirdPartyYouTubeClass implements ThirdPartyYouTubeLib
{
    public function listVideos(): array
    {
        // 向 YouTube 發送 API 請求。
    }

    public function getVideoInfo(string $id): array
    {
        // 取得某影片的元資料。
    }

    public function downloadVideo(string $id): void
    {
        // 從 YouTube 下載影片檔案。
    }
}

// 為了節省頻寬，我們可以快取請求結果並保存一段時間。
// 但可能無法將此類程式碼直接放入服務類別中
//（例如，它可能是第三方函式庫的一部分，或被定義為 `final`）。
// 因此，我們將快取程式碼放入一個新的代理類別中，
// 該類別實作與服務類別相同的介面。
// 只有在必須發送真實請求時，它才委派給服務物件。
class CachedYouTubeClass implements ThirdPartyYouTubeLib
{
    private ThirdPartyYouTubeLib $service;
    private ?array $listCache = null;
    private ?array $videoCache = null;
    private bool $needReset = false;

    public function __construct(ThirdPartyYouTubeLib $service)
    {
        $this->service = $service;
    }

    public function listVideos(): array
    {
        if ($this->listCache === null || $this->needReset) {
            $this->listCache = $this->service->listVideos();
        }
        return $this->listCache;
    }

    public function getVideoInfo(string $id): array
    {
        if ($this->videoCache === null || $this->needReset) {
            $this->videoCache = $this->service->getVideoInfo($id);
        }
        return $this->videoCache;
    }

    public function downloadVideo(string $id): void
    {
        if (!$this->downloadExists($id) || $this->needReset) {
            $this->service->downloadVideo($id);
        }
    }
}

// GUI 類別原本直接與服務物件互動，
// 只要它透過介面與服務物件互動，就保持不變。
// 由於代理物件和真實服務物件都實作了相同的介面，
// 我們可以安全地傳入代理物件來替代真實的服務物件。
class YouTubeManager
{
    protected ThirdPartyYouTubeLib $service;

    public function __construct(ThirdPartyYouTubeLib $service)
    {
        $this->service = $service;
    }

    public function renderVideoPage(string $id): void
    {
        $info = $this->service->getVideoInfo($id);
        // 渲染影片頁面。
    }

    public function renderListPanel(): void
    {
        $list = $this->service->listVideos();
        // 渲染影片縮圖列表。
    }

    public function reactOnUserInput(): void
    {
        $this->renderVideoPage();
        $this->renderListPanel();
    }
}

// 應用程式可以動態設定代理。
class Application
{
    public function init(): void
    {
        $aYouTubeService = new ThirdPartyYouTubeClass();
        $aYouTubeProxy = new CachedYouTubeClass($aYouTubeService);
        $manager = new YouTubeManager($aYouTubeProxy);
        $manager->reactOnUserInput();
    }
}

// 使用範例
$app = new Application();
$app->init();
```

---

## 適用範圍 (Applicability)

*   **延遲初始化 (虛擬代理)**：如果你有一個偶爾使用的重量級服務物件，一直保持該物件執行會消耗系統資源時。
*   **存取控制 (保護代理)**：如果你只希望特定用戶端使用服務物件。
*   **本地執行遠端服務 (遠端代理)**：適用於服務物件位於遠端伺服器上的情形。
*   **快取請求結果 (快取代理)**：適用於需要快取客戶端請求結果並對快取生命週期進行管理時。

---

## 如何實現 (How to Implement)

1.  如果沒有現成的服務介面，則建立一個，讓代理和服務物件能相互替換。從服務類別中提取介面並不總是可行的，因為這需要修改該類別及其所有客戶端。如果無法做到這一點，可以將代理類別設為服務類別的子類別，這樣它就能繼承服務的介面。
2.  建立代理類別。它應該包含一個成員變數用於儲存服務物件的引用。通常，代理負責建立並管理整個服務物件的生命週期。在少數情況下，客戶端會將服務物件傳遞給代理的構造函數。
3.  根據目的實作代理方法。在大多數情況下，代理在完成其工作（延遲初始化、記錄日誌、存取控制或快取）後，會將請求委派給服務物件。
4.  考慮建立一個建立方法來判斷客戶端應接收服務還是代理。這可以是一個簡單的靜態方法，也可以是一個完整的工廠方法。

---

## 優缺點 (Pros and Cons)

| 優點 | 缺點 |
| :--- | :--- |
| ✓ 你可以在用戶端察覺不到的情況下控制服務物件。 | ✗ 程式碼可能會變得複雜，因為需要新增許多類別。 |
| ✓ 如果用戶端不關心服務物件的生命週期，代理可以幫助管理它。 | ✗ 服務的回應可能會延遲。 |
| ✓ 即使服務物件還未準備好或不存在，代理也可以正常運作。 | |
| ✓ **開閉原則**。你可以在不修改服務或用戶端的情況下新增代理。 | |

---

## 與其他模式的關係 (Relations with Other Patterns)

*   **適配器 (Adapter)** 能為被封裝物件提供不同的介面，**代理**能為物件提供相同的介面，**裝飾 (Decorator)** 則能為物件提供加強的介面。
*   **外觀模式 (Facade)** 與代理的相似之處在於它們都快取了一個複雜實體並自行對其進行初始化。但與代理不同，外觀僅能提供簡化的介面。
*   **裝飾**與**代理**有著相似的結構，但是目的不同。兩者都是基於組合原則，其中一個物件將部分工作委派給另一個物件。但是，代理通常自行管理其服務物件的生命週期，而裝飾的組合則始終由用戶端控制。

---

## 程式碼範例 (Code Examples)

### PHP 範例

#### 概念範例

```php
<?php

namespace RefactoringGuru\Proxy\Conceptual;

/**
 * 服務介面 (Subject) 宣告了實體服務和代理的共通操作。
 * 只要用戶端透過此介面與實體服務互動，你就可以將代理傳遞給它。
 */
interface Subject
{
    public function request(): void;
}

/**
 * 實體服務 (Real Subject) 包含一些核心業務邏輯。
 * 代理可以封裝此服務，並在其前後執行一些額外操作。
 */
class RealSubject implements Subject
{
    public function request(): void
    {
        echo "RealSubject: 處理請求。\n";
    }
}

/**
 * 代理 (Proxy) 具有與實體服務相同的介面。
 */
class Proxy implements Subject
{
    /**
     * @var RealSubject
     */
    private $realSubject;

    /**
     * 代理維護一個指向實體服務物件的引用。它可以是延遲初始化的。
     */
    public function __construct(RealSubject $realSubject)
    {
        $this->realSubject = $realSubject;
    }

    /**
     * 代理模式最常見的用途包括延遲初始化、記錄日誌、存取控制、快取等。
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
        echo "Proxy: 在發送實體請求前檢查權限。\n";

        return true;
    }

    private function logAccess(): void
    {
        echo "Proxy: 記錄請求日誌。\n";
    }
}

/**
 * 用戶端程式碼。
 */
function clientCode(Subject $subject)
{
    // ...
    $subject->request();
    // ...
}

echo "Client: 透過實體服務執行請求：\n";
$realSubject = new RealSubject();
clientCode($realSubject);

echo "\n";

echo "Client: 透過代理執行相同請求：\n";
$proxy = new Proxy($realSubject);
clientCode($proxy);
```

#### Output.txt: 執行結果

```text
Client: 透過實體服務執行請求：
RealSubject: 處理請求。

Client: 透過代理執行相同請求：
Proxy: 在發送實體請求前檢查權限。
RealSubject: 處理請求。
Proxy: 記錄請求日誌。
```

#### 實戰範例

此範例展示了如何使用代理模式來實作一個快取層，用於快取重量級的第三方 YouTube 下載器請求。

```php
<?php

namespace RefactoringGuru\Proxy\RealWorld;

/**
 * 服務介面：影片下載器。
 */
interface VideoDownloader
{
    public function getVideo(string $id): string;
}

/**
 * 實體服務：真實的 YouTube 下載器。
 */
class YouTubeDownloader implements VideoDownloader
{
    public function getVideo(string $id): string
    {
        echo "YouTube: 正在發送網路請求並下載影片 $id...\n";
        return "影片內容 ($id)";
    }
}

/**
 * 快取代理。
 */
class CachedYouTubeDownloader implements VideoDownloader
{
    private $service;
    private $cache = [];

    public function __construct(YouTubeDownloader $service)
    {
        $this->service = $service;
    }

    public function getVideo(string $id): string
    {
        if (!isset($this->cache[$id])) {
            echo "Proxy: 找不到快取，委派給真實服務。\n";
            $this->cache[$id] = $this->service->getVideo($id);
        } else {
            echo "Proxy: 發現快取，直接返回結果。\n";
        }

        return $this->cache[$id];
    }
}

/**
 * 測試。
 */
function clientCode(VideoDownloader $service)
{
    $service->getVideo("cat-video");
    $service->getVideo("cat-video"); // 這次應該使用快取
}

echo "直接使用真實服務：\n";
$realService = new YouTubeDownloader();
clientCode($realService);

echo "\n\n使用快取代理：\n";
$proxy = new CachedYouTubeDownloader($realService);
clientCode($proxy);
```

#### Output.txt: 執行結果

```text
直接使用真實服務：
YouTube: 正在發送網路請求並下載影片 cat-video...
YouTube: 正在發送網路請求並下載影片 cat-video...

使用快取代理：
Proxy: 找不到快取，委派給真實服務。
YouTube: 正在發送網路請求並下載影片 cat-video...
Proxy: 發現快取，直接返回結果。
```

### Python 範例

#### 概念範例

```python
from abc import ABC, abstractmethod


class Subject(ABC):
    """
    服務介面 (Subject) 宣告了實體服務和代理的共通操作。
    """

    @abstractmethod
    def request(self) -> None:
        pass


class RealSubject(Subject):
    """
    實體服務 (Real Subject) 包含一些核心業務邏輯。
    """

    def request(self) -> None:
        print("RealSubject: 處理請求。")


class Proxy(Subject):
    """
    代理 (Proxy) 具有與實體服務相同的介面。
    """

    def __init__(self, real_subject: RealSubject) -> None:
        self._real_subject = real_subject

    def request(self) -> None:
        if self.check_access():
            self._real_subject.request()
            self.log_access()

    def check_access(self) -> bool:
        print("Proxy: 在發送實體請求前檢查權限。")
        return True

    def log_access(self) -> None:
        print("Proxy: 記錄請求日誌。", end="")


def client_code(subject: Subject) -> None:
    subject.request()


if __name__ == "__main__":
    print("Client: 透過實體服務執行請求：")
    real_subject = RealSubject()
    client_code(real_subject)

    print("\n")

    print("Client: 透過代理執行相同請求：")
    proxy = Proxy(real_subject)
    client_code(proxy)
```

#### Output.txt: 執行結果

```text
Client: 透過實體服務執行請求：
RealSubject: 處理請求。

Client: 透過代理執行相同請求：
Proxy: 在發送實體請求前檢查權限。
RealSubject: 處理請求。
Proxy: 記錄請求日誌。
```
