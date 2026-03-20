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

在本範例中，**疊代器**模式用於遍歷一個封裝了社交網路圖（如 Facebook）的複雜集合。

![疊代器模式虛擬碼範例](https://refactoring.guru/images/patterns/diagrams/iterator/example.png)

該集合提供了多種建立疊代器的方法。疊代器可以按照「朋友」或「同事」等不同關係來遍歷社交網路中的個人檔案。客戶端代碼不關心集合的底層 API（如 REST 請求或資料庫查詢），它只需使用疊代器介面即可獲取所需的資料。

```php
<?php

// 集合介面必須宣告建立疊代器的工廠方法。
// 如果程式中有不同類型的迭代方式，可以宣告多個方法。
interface SocialNetwork
{
    public function createFriendsIterator(string $profileId): ProfileIterator;
    public function createCoworkersIterator(string $profileId): ProfileIterator;
}

// 每個具體集合都與它回傳的一組具體疊代器類別耦合。
// 但客戶端不是，因為這些方法的簽名回傳的是疊代器介面。
class Facebook implements SocialNetwork
{
    // ... 集合的大部分程式碼應在此處 ...

    // 疊代器建立程式碼。
    public function createFriendsIterator(string $profileId): ProfileIterator
    {
        return new FacebookIterator($this, $profileId, "friends");
    }

    public function createCoworkersIterator(string $profileId): ProfileIterator
    {
        return new FacebookIterator($this, $profileId, "coworkers");
    }
}

// 所有疊代器的通用介面。
interface ProfileIterator
{
    public function getNext(): Profile;
    public function hasMore(): bool;
}

// 具體疊代器類別。
class FacebookIterator implements ProfileIterator
{
    // 疊代器需要一個指向它所遍歷集合的引用。
    private Facebook $facebook;
    private string $profileId;
    private string $type;

    // 疊代器物件獨立於其他疊代器遍歷集合。
    // 因此，它必須儲存疊代狀態。
    private int $currentPosition = 0;
    private ?array $cache = null;

    public function __construct(Facebook $facebook, string $profileId, string $type)
    {
        $this->facebook = $facebook;
        $this->profileId = $profileId;
        $this->type = $type;
    }

    private function lazyInit(): void
    {
        if ($this->cache === null) {
            $this->cache = $this->facebook->socialGraphRequest(
                $this->profileId,
                $this->type
            );
        }
    }

    // 每個具體疊代器類別對通用疊代器介面都有自己的實作。
    public function getNext(): Profile
    {
        if ($this->hasMore()) {
            $result = $this->cache[$this->currentPosition];
            $this->currentPosition++;
            return $result;
        }
    }

    public function hasMore(): bool
    {
        $this->lazyInit();
        return $this->currentPosition < count($this->cache);
    }
}

// 另一個有用的技巧：你可以將疊代器傳遞給客戶端類別，
// 而不是讓它存取整個集合，這樣就不會將集合暴露給客戶端。
//
// 另一個好處是：你可以在執行時通過傳遞不同的疊代器，
// 改變客戶端處理集合的方式。
// 這是可能的，因為客戶端程式碼不與具體的疊代器類別耦合。
class SocialSpammer
{
    public function send(ProfileIterator $iterator, string $message): void
    {
        while ($iterator->hasMore()) {
            $profile = $iterator->getNext();
            System::sendEmail($profile->getEmail(), $message);
        }
    }
}

// 應用程式類別設定集合和疊代器，然後將它們傳遞給客戶端程式碼。
class Application
{
    private SocialNetwork $network;
    private SocialSpammer $spammer;

    public function config(): void
    {
        if (workingWithFacebook()) {
            $this->network = new Facebook();
        }
        $this->spammer = new SocialSpammer();
    }

    public function sendSpamToFriends(Profile $profile): void
    {
        $iterator = $this->network->createFriendsIterator($profile->getId());
        $this->spammer->send($iterator, "Very important message");
    }

    public function sendSpamToCoworkers(Profile $profile): void
    {
        $iterator = $this->network->createCoworkersIterator($profile->getId());
        $this->spammer->send($iterator, "Very important message");
    }
}

// 使用範例
$app = new Application();
$app->config();
$app->sendSpamToFriends($profile);
```

---

## 適用範圍 (Applicability)

*   **當集合底層有複雜的數據結構，但你希望對用戶端隱藏其複雜性時。**
*   **使用該模式可以減少程式中重複的遍歷程式碼。**
*   **如果你希望代碼能夠遍歷不同的甚至是無法預知的數據結構時。**

---

## 如何實現 (How to Implement)

1.  宣告疊代器介面。該介面至少應包含獲取集合下一個元素的方法。為了方便，你還可以添加一些其他方法，例如獲取前一個元素、追蹤當前位置和檢查疊代是否結束。
2.  宣告集合介面並描述一個獲取疊代器的方法。
3.  為希望讓客戶端遍歷的集合實作具體疊代器類別。疊代器物件必須與單個集合實例連結。通常，連結是在疊代器的構造函數中完成的。
4.  在你的集合類別中實作集合介面。其主要想法是為客戶端提供一個針對特定集合類別客製化的疊代器。
5.  在客戶端程式碼中，使用疊代器來遍歷集合。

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

---

## 程式碼範例 (Code Examples)

### PHP 範例

#### 概念範例

```php
<?php

namespace RefactoringGuru\Iterator\Conceptual;

use Iterator;

/**
 * 具體疊代器 (Concrete Iterators) 實作特定遍歷演算法。
 * PHP 內建了 `Iterator` 介面，這讓開發者可以輕鬆建立自定義疊代器。
 */
class AlphabeticalOrderIterator implements Iterator
{
    /**
     * @var WordsCollection
     */
    private $collection;

    /**
     * @var int 儲存目前的遍歷位置。
     */
    private $position = 0;

    /**
     * @var bool 決定遍歷方向。
     */
    private $reverse = false;

    public function __construct($collection, $reverse = false)
    {
        $this->collection = $collection;
        $this->reverse = $reverse;
    }

    public function rewind(): void
    {
        $this->position = $this->reverse ? count($this->collection->getItems()) - 1 : 0;
    }

    public function current(): mixed
    {
        return $this->collection->getItems()[$this->position];
    }

    public function key(): mixed
    {
        return $this->position;
    }

    public function next(): void
    {
        $this->position = $this->position + ($this->reverse ? -1 : 1);
    }

    public function valid(): bool
    {
        return isset($this->collection->getItems()[$this->position]);
    }
}

/**
 * 具體集合 (Concrete Collections) 提供一種或多種方法來獲取疊代器。
 */
class WordsCollection implements \IteratorAggregate
{
    private $items = [];

    public function getItems()
    {
        return $this->items;
    }

    public function addItem($item)
    {
        $this->items[] = $item;
    }

    public function getIterator(): Iterator
    {
        return new AlphabeticalOrderIterator($this);
    }

    public function getReverseIterator(): Iterator
    {
        return new AlphabeticalOrderIterator($this, true);
    }
}

/**
 * 用戶端程式碼。
 */
$collection = new WordsCollection();
$collection->addItem("First");
$collection->addItem("Second");
$collection->addItem("Third");

echo "正向遍歷：\n";
foreach ($collection as $item) {
    echo $item . "\n";
}

echo "\n反向遍歷：\n";
foreach ($collection->getReverseIterator() as $item) {
    echo $item . "\n";
}
```

#### Output.txt: 執行結果

```text
正向遍歷：
First
Second
Third

反向遍歷：
Third
Second
First
```

#### 實戰範例

此範例展示了如何使用疊代器模式來逐行讀取一個虛擬的 CSV 資料集合，而無需將整個檔案內容載入記憶體。

```php
<?php

namespace RefactoringGuru\Iterator\RealWorld;

/**
 * 具體疊代器：CSV 疊代器。
 */
class CsvIterator implements \Iterator
{
    private $data;
    private $position = 0;

    public function __construct(array $data) { $this->data = $data; }

    public function rewind(): void { $this->position = 0; }

    public function current(): mixed { return $this->data[$this->position]; }

    public function key(): mixed { return $this->position; }

    public function next(): void { $this->position++; }

    public function valid(): bool { return isset($this->data[$this->position]); }
}

/**
 * 測試。
 */
$csvData = [
    ["姓名", "年齡"],
    ["張三", "25"],
    ["李四", "30"]
];

$iterator = new CsvIterator($csvData);

echo "遍歷 CSV 資料：\n";
foreach ($iterator as $row) {
    echo implode(" | ", $row) . "\n";
}
```

#### Output.txt: 執行結果

```text
遍歷 CSV 資料：
姓名 | 年齡
張三 | 25
李四 | 30
```

### Python 範例

#### 概念範例

```python
from __future__ import annotations
from collections.abc import Iterable, Iterator
from typing import Any, List


class AlphabeticalOrderIterator(Iterator):
    """
    具體疊代器 (Concrete Iterators) 實作特定遍歷演算法。
    """

    _position: int = None
    _reverse: bool = False

    def __init__(self, collection: WordsCollection, reverse: bool = False) -> None:
        self._collection = collection
        self._reverse = reverse
        self._position = len(collection) - 1 if reverse else 0

    def __next__(self) -> Any:
        try:
            value = self._collection[self._position]
            self._position += -1 if self._reverse else 1
        except IndexError:
            raise StopIteration()

        return value


class WordsCollection(Iterable):
    """
    具體集合 (Concrete Collections) 提供獲取疊代器的方法。
    """

    def __init__(self, collection: List[Any] = []) -> None:
        self._collection = collection

    def __iter__(self) -> AlphabeticalOrderIterator:
        return AlphabeticalOrderIterator(self._collection)

    def get_reverse_iterator(self) -> AlphabeticalOrderIterator:
        return AlphabeticalOrderIterator(self._collection, True)

    def add_item(self, item: Any):
        self._collection.append(item)


if __name__ == "__main__":
    collection = WordsCollection()
    collection.add_item("First")
    collection.add_item("Second")
    collection.add_item("Third")

    print("正向遍歷：")
    print("\n".join(collection))
    print("")

    print("反向遍歷：")
    print("\n".join(collection.get_reverse_iterator()), end="")
```

#### Output.txt: 執行結果

```text
正向遍歷：
First
Second
Third

反向遍歷：
Third
Second
First
```
