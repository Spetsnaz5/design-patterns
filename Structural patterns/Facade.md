# 外觀模式 (Facade)

![外觀模式](https://refactoring.guru/images/patterns/content/facade/facade.png)

## 意圖 (Intent)

**外觀**是一種結構型設計模式，能為程式庫、框架或其他複雜類別提供一個簡單的介面。

---

## 問題 (Problem)

假設你必須在程式碼中使用某個複雜的函式庫或框架中的眾多物件。你需要負責所有物件的初始化工作、管理其依賴關係並按正確的順序執行方法等。

最終，你的類別業務邏輯將與第三方類別的實作細節緊密耦合，使得程式碼難以理解和維護。

---

## 解決方案 (Solution)

外觀類別為包含許多活動部件的複雜子系統提供一個簡單的介面。與直接呼叫子系統相比，外觀提供的功能可能比較有限，但它卻包含了客戶端真正關心的功能。

如果你的程式需要與包含數十種功能的龐雜函式庫整合，但只需使用其中一小部分功能，那麼外觀模式就會非常有用。

例如，如果你正在開發一個上傳短影片到社交媒體的應用程式，你可能會整合一個複雜的專業影片轉換函式庫。外觀類別可以提供一個 `encode(filename, format)` 方法，在內部處理所有繁瑣的編解碼器選擇、音訊混合和檔案寫入工作。

![解決方案圖](https://refactoring.guru/images/patterns/diagrams/facade/live-example-en-1.5x.png)

---

## 結構 (Structure)

![結構圖](https://refactoring.guru/images/patterns/diagrams/facade/structure.png)

1.  **外觀 (Facade)**：提供了一種存取特定子系統功能的便捷方式。它了解如何重定向用戶端請求，並知道如何操作子系統中的各個部件。
2.  **附加外觀 (Additional Facade)**：可以避免將太多功能放入單一外觀類別中，從而使其成為另一個龐雜結構。
3.  **複雜子系統 (Complex Subsystem)**：由數十個不同的物件組成。為了讓它們完成有意義的工作，你必須深入了解子系統的實作細節。子系統類別不會意識到外觀的存在。
4.  **用戶端 (Client)**：使用外觀代替對子系統物件的直接呼叫。

---

## 虛擬碼 (Pseudocode)

此範例展示了如何使用**外觀**模式簡化與複雜影片轉換框架的互動。

![外觀模式虛擬碼範例](https://refactoring.guru/images/patterns/diagrams/facade/example.png)

與其讓你的程式碼直接處理數十個框架類別，你建立了一個外觀類別，將所有的複雜功能封裝到一個簡單的方法中。外觀類別負責建立物件、追蹤其依賴關係以及按正確順序呼叫其方法。最終，客戶端只需呼叫外觀類別的一個方法即可完成影片轉換。

```php
<?php

// 以下是複雜第三方影片轉換框架的一些類別。
// 我們無法控制這些程式碼，因此無法簡化它。

class VideoFile
{
    // ...
}

class OggCompressionCodec
{
    // ...
}

class MPEG4CompressionCodec
{
    // ...
}

class CodecFactory
{
    // ...
}

class BitrateReader
{
    // ...
}

class AudioMixer
{
    // ...
}

// 我們建立一個外觀類別，透過簡單的介面隱藏框架的複雜性。
// 這是功能性與簡潔性之間的取捨。
class VideoConverter
{
    public function convert(string $filename, string $format): File
    {
        $file = new VideoFile($filename);
        $sourceCodec = (new CodecFactory())->extract($file);
        if ($format === "mp4") {
            $destinationCodec = new MPEG4CompressionCodec();
        } else {
            $destinationCodec = new OggCompressionCodec();
        }
        $buffer = BitrateReader::read($filename, $sourceCodec);
        $result = BitrateReader::convert($buffer, $destinationCodec);
        $result = (new AudioMixer())->fix($result);
        return new File($result);
    }
}

// 應用程式類別不再依賴複雜框架提供的海量類別。
// 此外，如果你決定切換框架，只需重寫外觀類別即可。
class Application
{
    public function main(): void
    {
        $convertor = new VideoConverter();
        $mp4 = $convertor->convert("funny-cats-video.ogg", "mp4");
        $mp4->save();
    }
}

// 使用範例
$app = new Application();
$app->main();
```

---

## 適用範圍 (Applicability)

*   **如果你需要為一個複雜子系統提供簡單介面。**
    子系統通常會隨著時間的推移而變得越來越複雜。外觀模式為子系統提供了一個入口點，讓你可以避開其大部分細節。
*   **如果你需要將子系統分層。**
    建立外觀來定義各層級之間的入口點。你可以要求子系統僅透過外觀進行通訊，從而減少子系統之間的耦合。

---

## 如何實現 (How to Implement)

1.  考慮是否能提供一個比現有子系統更簡單的介面。
2.  在新的外觀類別中宣告並實作該介面。外觀應將呼叫委派給子系統中的物件。
3.  為了發揮外觀的最大效益，請確保所有用戶端程式碼僅透過外觀與子系統進行通訊。
4.  如果外觀變得過於龐大，請考慮將其中的部分行為抽取到新的附加外觀類別中。

---

## 優缺點 (Pros and Cons)

| 優點 | 缺點 |
| :--- | :--- |
| ✓ 你可以讓自己的程式碼獨立於複雜子系統。 | ✗ 外觀類別可能成為與應用程式中所有類別都耦合的「上帝物件 (God Object)」。 |

---

## 與其他模式的關係 (Relations with Other Patterns)

*   **外觀**為現有物件定義了一個新的介面，**適配器 (Adapter)** 則試圖運用現有的介面。
*   **外觀**與**抽象工廠 (Abstract Factory)** 的區別在於：外觀物件提供了一個簡化的介面來存取複雜子系統，而抽象工廠則專注於創建物件。
*   **外觀**類別通常可以轉換為**單例模式 (Singleton)**，因為在大多數情況下，單個外觀物件就足夠了。
*   **外觀**與**代理模式 (Proxy)** 的相似之處在於它們都緩存了一個複雜實體並自行對其進行初始化。但與代理不同，外觀僅能提供簡化的介面。

---

## 程式碼範例 (Code Examples)

### PHP 範例

#### 概念範例

```php
<?php

namespace RefactoringGuru\Facade\Conceptual;

/**
 * 外觀 (Facade) 類別為一個或多個子系統的複雜邏輯提供了一個簡單介面。
 */
class Facade
{
    protected $subsystem1;
    protected $subsystem2;

    /**
     * 根據應用程式的需求，你可以為外觀提供現有的子系統物件，
     * 或者讓外觀自行建立它們。
     */
    public function __construct(
        Subsystem1 $subsystem1 = null,
        Subsystem2 $subsystem2 = null
    ) {
        $this->subsystem1 = $subsystem1 ?: new Subsystem1();
        $this->subsystem2 = $subsystem2 ?: new Subsystem2();
    }

    /**
     * 外觀的方法方便捷徑，可以存取子系統的複雜功能。
     */
    public function operation(): string
    {
        $result = "Facade 初始化子系統：\n";
        $result .= $this->subsystem1->operation1();
        $result .= $this->subsystem2->operation1();
        $result .= "Facade 指令子系統執行動作：\n";
        $result .= $this->subsystem1->operationN();
        $result .= $this->subsystem2->operationZ();

        return $result;
    }
}

/**
 * 子系統 (Subsystems) 可以直接接受外觀或用戶端的請求。
 */
class Subsystem1
{
    public function operation1(): string
    {
        return "Subsystem1: 準備就緒！\n";
    }

    // ...

    public function operationN(): string
    {
        return "Subsystem1: 開始執行！\n";
    }
}

/**
 * 有些外觀可以同時處理多個子系統。
 */
class Subsystem2
{
    public function operation1(): string
    {
        return "Subsystem2: 準備就緒！\n";
    }

    // ...

    public function operationZ(): string
    {
        return "Subsystem2: 點火！\n";
    }
}

/**
 * 用戶端程式碼。
 */
function clientCode(Facade $facade)
{
    // ...
    echo $facade->operation();
    // ...
}

/**
 * 用戶端程式碼可能已經建立了一些子系統物件。
 */
$subsystem1 = new Subsystem1();
$subsystem2 = new Subsystem2();
$facade = new Facade($subsystem1, $subsystem2);
clientCode($facade);
```

#### Output.txt: 執行結果

```text
Facade 初始化子系統：
Subsystem1: 準備就緒！
Subsystem2: 準備就緒！
Facade 指令子系統執行動作：
Subsystem1: 開始執行！
Subsystem2: 點火！
```

#### 實戰範例

此範例展示了如何使用外觀模式來簡化與複雜的第三方影片處理庫（如 FFmpeg、Codecs 等）的互動。

```php
<?php

namespace RefactoringGuru\Facade\RealWorld;

/**
 * 外觀類別：YouTube 影片上傳器。
 */
class YouTubeDownloader
{
    protected $api;

    public function __construct(string $apiKey)
    {
        $this->api = new YouTubeApi($apiKey);
    }

    /**
     * 外觀提供了一個簡單的方法，封裝了複雜的下載、轉檔與儲存過程。
     */
    public function downloadVideo(string $url): void
    {
        echo "正在從 $url 抓取影片中繼資料...\n";
        $title = $this->api->fetchVideoMetadata($url);
        
        echo "正在啟動影片下載伺服器...\n";
        $downloader = new VideoDownloader();
        $videoFile = $downloader->download($url);

        echo "正在載入轉檔系統與編碼器...\n";
        $converter = new VideoConverter();
        $mp4File = $converter->convertToMp4($videoFile);

        echo "完成！影片「{$title}」已存為：{$mp4File}\n";
    }
}

/**
 * 子系統 A：API。
 */
class YouTubeApi
{
    private $apiKey;

    public function __construct(string $apiKey) { $this->apiKey = $apiKey; }

    public function fetchVideoMetadata(string $url): string { return "有趣的貓咪影片"; }
}

/**
 * 子系統 B：下載器。
 */
class VideoDownloader
{
    public function download(string $url): string { return "raw_video_data.avi"; }
}

/**
 * 子系統 C：轉檔器。
 */
class VideoConverter
{
    public function convertToMp4(string $file): string { return substr($file, 0, -4) . ".mp4"; }
}

/**
 * 測試。
 */
$facade = new YouTubeDownloader("API_KEY_12345");
$facade->downloadVideo("https://www.youtube.com/watch?v=123");
```

#### Output.txt: 執行結果

```text
正在從 https://www.youtube.com/watch?v=123 抓取影片中繼資料...
正在啟動影片下載伺服器...
正在載入轉檔系統與編碼器...
完成！影片「有趣的貓咪影片」已存為：raw_video_data.mp4
```

### Python 範例

#### 概念範例

```python
from __future__ import annotations


class Facade:
    """
    外觀 (Facade) 類別。
    """

    def __init__(self, subsystem1: Subsystem1, subsystem2: Subsystem2) -> None:
        self._subsystem1 = subsystem1 or Subsystem1()
        self._subsystem2 = subsystem2 or Subsystem2()

    def operation(self) -> str:
        results = []
        results.append("Facade 初始化子系統：")
        results.append(self._subsystem1.operation1())
        results.append(self._subsystem2.operation1())
        results.append("Facade 指令子系統執行動作：")
        results.append(self._subsystem1.operation_n())
        results.append(self._subsystem2.operation_z())
        return "\n".join(results)


class Subsystem1:
    def operation1(self) -> str:
        return "Subsystem1: 準備就緒！"

    def operation_n(self) -> str:
        return "Subsystem1: 開始執行！"


class Subsystem2:
    def operation1(self) -> str:
        return "Subsystem2: 準備就緒！"

    def operation_z(self) -> str:
        return "Subsystem2: 點火！"


def client_code(facade: Facade) -> None:
    print(facade.operation(), end="")


if __name__ == "__main__":
    subsystem1 = Subsystem1()
    subsystem2 = Subsystem2()
    facade = Facade(subsystem1, subsystem2)
    client_code(facade)
```

#### Output.txt: 執行結果

```text
Facade 初始化子系統：
Subsystem1: 準備就緒！
Subsystem2: 準備就緒！
Facade 指令子系統執行動作：
Subsystem1: 開始執行！
Subsystem2: 點火！
```
