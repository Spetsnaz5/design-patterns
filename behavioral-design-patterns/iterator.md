# Iterator 設計模式

## 1. Intent (意圖)
![iterator](../images/iterator.png)
迭代器模式 (Iterator) 是一種行為設計模式，讓你能在不暴露集合底層表現形式（清單、堆疊、樹等）的情況下遍歷集合中所有的元素。

## 2. Problem (問題)
![iterator-problem](../images/iterator-problem.png)
集合（Collection）以多種資料結構儲存元素，但若將遍歷演算法直接置於集合中，會模糊其主要職責（高效資料儲存），並使客戶端程式碼與特定集合類別緊密耦合。對於樹等複雜結構，常需要不同的遍歷方式（如深度優先、廣度優先），將這些演算法加入集合會降低其可維護性。

## 3. 如何實作 (How to Implement)
1.  宣告迭代器介面，至少包含獲取下一個元素的方法，可選地增加獲取上一個、追蹤位置和檢查迭代結束的方法。
2.  宣告集合介面，並定義一個或多個獲取迭代器的方法，其回傳類型應為迭代器介面。
3.  為可遍歷的集合實作具體迭代器類別，每個迭代器物件需與一個集合實例連結。
4.  在集合類別中實作集合介面，提供客戶端建立特定迭代器的捷徑，集合物件需將自身傳遞給迭代器的建構子。
5.  修改客戶端程式碼，將所有集合遍歷邏輯替換為使用迭代器，客戶端每次遍歷時都獲取新的迭代器物件。

## 4. Structure (物件結構)

```text
+-----------------------+           +-----------------------+
|<<interface>>Iterable  |           |<<interface>>Iterator  |
+-----------------------+           +-----------------------+
| + createIterator()    |           | + getNext()           |
+-----------+-----------+           | + hasMore()           |
            ^                       +-----------+-----------+
            |                                   ^
+-----------+-----------+           +-----------+-----------+
|   ConcreteIterable    |           |   ConcreteIterator    |
+-----------------------+           +-----------------------+
| + createIterator()    |<----------| - collection          |
+-----------------------+           | - iterationState      |
                                    +-----------------------+
```

**詳細解說：**
1.  **Iterator (迭代器介面)**：宣告了遍歷集合所需的操作。
2.  **Concrete Iterators (具體迭代器)**：實作遍歷集合的特定演算法。
3.  **Collection (集合介面)**：宣告一個或多個獲取與集合相容的迭代器的方法。
4.  **Client (客戶端)**：透過集合與迭代器的介面與它們互動。

## 5. Applicability (適用性)
當集合內部資料結構複雜，但希望對客戶端隱藏其複雜性時，可使用迭代器模式。它能減少應用程式中重複的遍歷程式碼，並在需要遍歷不同資料結構或預先未知結構類型時，提供通用的介面來處理。

### 使用場景範例 (PHP)

**場景一：遍歷自定義的資料結構**
PHP 內建了 `Iterator` 介面，讓你自定義的類別可以用 `foreach` 遍歷。

```php
class AlphabeticalOrderIterator implements \Iterator {
    private $collection, $position = 0, $reverse = false;
    public function __construct($c, $r = false) { $this->collection = $c; $this->reverse = $r; }
    public function current() { return $this->collection->getItems()[$this->position]; }
    public function next() { $this->position += $this->reverse ? -1 : 1; }
    public function rewind() { $this->position = $this->reverse ? count($this->collection->getItems()) - 1 : 0; }
    public function key() { return $this->position; }
    public function valid() { return isset($this->collection->getItems()[$this->position]); }
}
```

## 6. Pseudocode (範例)

### PHP 範例

```php
<?php

namespace RefactoringGuru\Iterator\Conceptual;

/**
 * Concrete Iterators implement various traversal algorithms. These classes
 * store the current traversal position at all times.
 * 
 * 具體迭代器實作各種遍歷演算法。
 */
class AlphabeticalOrderIterator implements \Iterator
{
    private $collection;
    private $position = 0;
    private $reverse = false;

    public function __construct($collection, $reverse = false)
    {
        $this->collection = $collection;
        $this->reverse = $reverse;
    }

    public function rewind()
    {
        $this->position = $this->reverse ?
            count($this->collection->getItems()) - 1 : 0;
    }

    public function current()
    {
        return $this->collection->getItems()[$this->position];
    }

    public function key()
    {
        return $this->position;
    }

    public function next()
    {
        $this->position = $this->position + ($this->reverse ? -1 : 1);
    }

    public function valid()
    {
        return isset($this->collection->getItems()[$this->position]);
    }
}

/**
 * Concrete Collections provide one or several methods for retrieving fresh
 * iterator instances, compatible with the collection class.
 */
class WordsCollection implements \IteratorAggregate
{
    private $items = [];

    public function getItems() { return $this->items; }
    public function addItem($item) { $this->items[] = $item; }
    public function getIterator(): \Iterator { return new AlphabeticalOrderIterator($this); }
    public function getReverseIterator(): \Iterator { return new AlphabeticalOrderIterator($this, true); }
}

function clientCode(\IteratorAggregate $collection)
{
    foreach ($collection->getIterator() as $key => $value) echo "$value\n";
}

$collection = new WordsCollection();
$collection->addItem("First");
$collection->addItem("Second");
clientCode($collection);
```

### Python 範例

```python
from __future__ import annotations
from collections.abc import Iterable, Iterator
from typing import Any, List


class AlphabeticalOrderIterator(Iterator):
    """
    Concrete Iterators implement various traversal algorithms. These classes
    store the current traversal position at all times.
    """

    _position: int = None
    _reverse: bool = False

    def __init__(self, collection: WordsCollection, reverse: bool = False) -> None:
        self._collection = collection
        self._reverse = reverse
        self._position = -1 if reverse else 0

    def __next__(self):
        try:
            value = self._collection[self._position]
            self._position += -1 if self._reverse else 1
        except IndexError:
            raise StopIteration()

        return value


class WordsCollection(Iterable):
    """
    Concrete Collections provide one or several methods for retrieving fresh
    iterator instances, compatible with the collection class.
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

    print("Straight traversal:")
    print("\n".join(collection))
```

## 7. Pros and Cons (優點和缺點)

**優點：**
*   單一職責原則：你可以將龐大的遍歷演算法程式碼從集合中拆分出來。
*   開閉原則：你可以在不修改集合與客戶端程式碼的情況下建立新類型的迭代器。
*   你可以並行遍歷同一個集合，因為每個迭代器物件都包含其自身的迭代狀態。

**缺點：**
*   如果你的程式僅與簡單的集合配合工作，應用該模式可能會顯得過度設計。
*   對於某些特殊的集合，使用迭代器遍歷可能比直接遍歷效率低。
