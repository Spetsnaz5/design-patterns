# 外觀模式 (Facade)

![外觀模式](https://refactoring.guru/images/patterns/content/facade/facade.png)

## 意圖 (Intent)

**外觀**是一種結構型設計模式，能為程式庫、框架或其他複雜類別提供一個簡單的介面。

---

## 問題 (Problem)

假設你必須在程式碼中使用某個複雜的函式庫或框架中的眾多物件。你需要負責所有物件的初始化工作、管理其依賴關係並按正確的順序執行方法等。

最終，你的類別業務邏輯將與第三方類別的實作細節緊密耦合，使得程式碼難以理解和維護。

![問題示意圖](https://refactoring.guru/images/patterns/content/facade/facade.png)

---

## 解決方案 (Solution)

外觀類別為包含許多活動部件的複雜子系統提供一個簡單的介面。與直接呼叫子系統相比，外觀提供的功能可能比較有限，但它卻包含了客戶端真正關心的功能。

如果你的程式需要與包含數十種功能的龐雜函式庫整合，但只需使用其中一小部分功能，那麼外觀模式就會非常有用。

![解決方案示意圖](https://refactoring.guru/images/patterns/content/facade/facade.png)

例如，如果你正在開發一個上傳短影片到社交媒體的應用程式，你可能會整合一個複雜的專業影片轉換函式庫。外觀類別可以提供一個 `encode(filename, format)` 方法，在內部處理所有繁瑣的編解碼器選擇、音訊混合和檔案寫入工作。

---

## 結構 (Structure)

![結構圖](https://refactoring.guru/images/patterns/diagrams/facade/structure.png)

1.  **外觀 (Facade)**：提供了一種存取特定子系統功能的便捷方式。它了解如何重定向用戶端請求，並知道如何操作子系統中的各個部件。
2.  **附加外觀 (Additional Facade)**：可以避免將太多功能放入單一外觀類別中，從而使其成為另一個龐雜結構。
3.  **複雜子系統 (Complex Subsystem)**：由數十個不同的物件組成。為了讓它們完成有意義的工作，你必須深入了解子系統的實作細節。子系統類別不會意識到外觀的存在。
4.  **用戶端 (Client)**：使用外觀代替對子系統物件的直接呼叫。

---

## 虛擬碼 (Pseudocode)

此範例展示了如何使用外觀模式簡化與複雜影片轉換框架的互動。

```php
<?php

/**
 * 複雜子系統類別。
 */
class VideoFile { /* ... */ }
class OggCompressionCodec { /* ... */ }
class MPEG4CompressionCodec { /* ... */ }
class CodecFactory { /* ... */ }
class BitrateReader { /* ... */ }
class AudioMixer { /* ... */ }

/**
 * 外觀類別提供了一個簡單的介面來處理複雜的任務。
 */
class VideoConverter
{
    public function convert(string $filename, string $format): string
    {
        $file = new VideoFile($filename);
        $sourceCodec = (new CodecFactory())->extract($file);
        
        if ($format == "mp4") {
            $destinationCodec = new MPEG4CompressionCodec();
        } else {
            $destinationCodec = new OggCompressionCodec();
        }

        $buffer = BitrateReader::read($filename, $sourceCodec);
        $result = BitrateReader::convert($buffer, $destinationCodec);
        $result = (new AudioMixer())->fix($result);

        return $result;
    }
}

/**
 * 用戶端程式碼。
 */
$converter = new VideoConverter();
$mp4 = $converter->convert("funny-cats-video.ogg", "mp4");
// $mp4->save();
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
