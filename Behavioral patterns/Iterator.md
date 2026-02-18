# 疊代器模式 (Iterator)

![疊代器模式](https://refactoring.guru/images/patterns/content/iterator/iterator-en.png)

## 意圖 (Intent)

**疊代器**是一種行為設計模式，讓你能在不暴露集合底層表現形式（列表、堆疊和樹等）的情況下遍歷集合中所有的元素。

---

## 問題 (Problem)

集合是程式設計中最常使用的數據類型之一。但是，集合不過是存放一組物件的容器而已。

大部分集合都使用簡單列表來儲存元素。但有些集合則基於堆疊、樹、圖或其他複雜的數據結構。無論集合的底層結構如何，你都必須提供某種方式讓其他程式碼能夠存取其中的元素。

如果你將遍歷邏輯直接放在集合類別中，當需要以多種方式遍歷（如深度優先、廣度優先）時，集合類別會變得臃腫且難以維護。

![問題示意圖](https://refactoring.guru/images/patterns/diagrams/iterator/example.png)

---

## 解決方案 (Solution)

疊代器模式建議將集合的遍歷行為抽取到一個名為**疊代器**的獨立物件中。

疊代器物件封裝了遍歷的所有細節，如當前位置以及剩餘元素。因此，多個疊代器可以同時遍歷同一個集合，且彼此獨立。

如此一來，用戶端程式碼就能以通用方式與任何類型的集合和疊代器進行互動。

---

## 結構 (Structure)

![結構圖](https://refactoring.guru/images/patterns/diagrams/iterator/structure.png)

1.  **疊代器 (Iterator)**：介面宣告了遍歷集合所需的操作：獲取下一個元素、獲取當前位置、重新開始遍歷等。
2.  **具體疊代器 (Concrete Iterators)**：實作特定的遍歷演算法。疊代器物件必須追蹤遍歷進度。
3.  **集合 (Collection)**：介面宣告一個或多個方法來獲取與集合相容的疊代器。
4.  **具體集合 (Concrete Collections)**：在用戶端請求時返回具體疊代器的實例。
5.  **用戶端 (Client)**：透過介面與集合和疊代器互動。這樣用戶端就不會與具體類別耦合。

---

## 虛擬碼 (Pseudocode)

此範例展示了如何使用疊代器模式，在不暴露社交網路（如 Facebook）底層 API 的情況下，遍歷其個人檔案。

```php
<?php

/**
 * 疊代器介面。
 */
interface ProfileIterator
{
    public function getNext(): Profile;
    public function hasMore(): bool;
}

/**
 * 集合介面。
 */
interface SocialNetwork
{
    public function createFriendsIterator(string $profileId): ProfileIterator;
    public function createCoworkersIterator(string $profileId): ProfileIterator;
}

/**
 * 具體集合：Facebook。
 */
class Facebook implements SocialNetwork
{
    public function createFriendsIterator(string $profileId): ProfileIterator
    {
        return new FacebookIterator($this, $profileId, "friends");
    }

    public function createCoworkersIterator(string $profileId): ProfileIterator
    {
        return new FacebookIterator($this, $profileId, "coworkers");
    }

    // 實際的 API 呼叫方法...
    public function socialGraphRequest(string $profileId, string $type): array { return []; }
}

/**
 * 具體疊代器。
 */
class FacebookIterator implements ProfileIterator
{
    private $facebook;
    private $profileId, $type;
    private $currentPosition = 0;
    private $cache = [];

    public function __construct(Facebook $fb, string $id, string $type)
    {
        $this->facebook = $fb;
        $this->profileId = $id;
        $this->type = $type;
    }

    private function lazyInit(): void
    {
        if (empty($this->cache)) {
            $this->cache = $this->facebook->socialGraphRequest($this->profileId, $this->type);
        }
    }

    public function getNext(): Profile
    {
        if ($this->hasMore()) {
            $profile = $this->cache[$this->currentPosition];
            $this->currentPosition++;
            return $profile;
        }
        throw new Exception("沒有更多元素了");
    }

    public function hasMore(): bool
    {
        $this->lazyInit();
        return $this->currentPosition < count($this->cache);
    }
}
```

---

## 適用範圍 (Applicability)

*   **當集合底層有複雜的數據結構，但你希望對用戶端隱藏其複雜性時。**
*   **使用該模式可以減少程式中重複的遍歷程式碼。**
*   **如果你希望代碼能夠遍歷不同的甚至是無法預知的數據結構時。**

---

## 優缺點 (Pros and Cons)

| 優點 | 缺點 |
| :--- | :--- |
| ✓ **單一職責原則**。可以將龐大的遍歷演算法抽取到獨立類別中。 | ✗ 如果程式只與簡單集合打交道，使用疊代器可能會適得其反。 |
| ✓ **開閉原則**。你可以在不修改現有程式碼的情況下新增集合和疊代器。 | ✗ 對於某些特殊集合，使用疊代器遍歷元素的效率可能會比直接遍歷低。 |
| ✓ 你可以並行遍歷同一集合。 | |
| ✓ 你可以暫停遍歷並在需要時繼續。 | |

---

## 與其他模式的關係 (Relations with Other Patterns)

*   你可以使用**疊代器**來遍歷**組合模式 (Composite)** 樹。
*   你可以同時使用**工廠方法 (Factory Method)** 與**疊代器**，讓集合子類別返回不同類型的疊代器，並使其與集合相匹配。
*   你可以將**疊代器**與**備忘錄模式 (Memento)** 結合使用，以擷取當前遍歷狀態，並在需要時進行回退。
*   **訪問者模式 (Visitor)** 可以與**疊代器**配合使用，以遍歷複雜的數據結構並對其中的元素執行操作，即使這些元素具有不同的類別。
