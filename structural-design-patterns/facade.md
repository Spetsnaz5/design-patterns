# Facade 設計模式

## 1. Intent (意圖)
![facade](../images/facade.png)
外觀模式 (Facade) 是一種結構型設計模式，它能為程式庫、框架或其他複雜類別系統提供一個簡化的介面。

## 2. Problem (問題)
當程式碼需要與複雜的函式庫或框架中的大量物件互動時，通常需要初始化這些物件、追蹤依賴關係並以正確的順序執行方法。這會導致業務邏輯與第三方類別的實作細節緊密耦合，使得程式碼難以理解和維護。

## 3. 如何實作 (How to Implement)
1.  檢查是否可以提供比現有子系統更簡單的介面。如果這個介面能讓客戶端程式碼獨立於子系統的許多類別，那麼方向就是正確的。
2.  在新的 Facade 類別中宣告並實作這個介面。Facade 應該將客戶端程式碼的呼叫重新導向到子系統的適當物件。Facade 應負責初始化子系統並管理其生命週期，除非客戶端程式碼已經這樣做。
3.  為了充分利用該模式，讓所有客戶端程式碼僅透過 Facade 與子系統通訊。這樣，客戶端程式碼就能免受子系統程式碼任何變化的影響。
4.  如果 Facade 變得太大，請考慮將其部分行為提取到一個新的、更精煉的 Facade 類別中。

## 4. Structure (物件結構)

```text
+-----------------------+           +-----------------------+
|        Client         |           |        Facade         |
+-----------------------+           +-----------------------+
|                       |---------->| + subsystemOperation()|
+-----------+-----------+           +-----------+-----------+
                                                |
                                    +-----------+-----------+
                                    |                       |
                        +-----------+-----------+ +---------+-----------+
                        |      Subsystem        | |      Subsystem        |
                        +-----------------------+ +-----------------------+
                        | + operation()         | | + operation()         |
                        +-----------------------+ +-----------------------+
```

**詳細解說：**
1.  **Facade (外觀)**：提供了一種訪問特定子系統功能的便捷方式。它了解如何導向客戶端請求，並知道如何操作那些「移動中的部件」。
2.  **Complex Subsystem (複雜子系統)**：由數十個不同物件組成。為了讓它們完成有意義的工作，你必須深入瞭解子系統的實作細節。子系統類別不會意識到外觀的存在，它們在系統內運作並相互協作。

## 5. Applicability (適用性)
當你需要為複雜的子系統提供一個有限但直接的介面時，可以使用 Facade 模式。子系統會隨著時間變得越來越複雜，Facade 提供了一個捷徑，讓客戶端能夠存取最常用的功能。此外，當你希望將子系統分層時，也可以使用此模式。

### 使用場景範例 (PHP)

**場景一：影片轉換庫**
假設有一個極其複雜的影片轉換庫，涉及多個類別。

```php
class VideoConverter {
    public function convert(string $filename, string $format): string {
        $file = new VideoFile($filename);
        $sourceCodec = (new CodecFactory())->extract($file);
        $destinationCodec = ($format === "mp4") ? new MPEG4Codec() : new OggCodec();
        $result = BitrateReader::convert(BitrateReader::read($filename, $sourceCodec), $destinationCodec);
        return (new AudioMixer())->fix($result);
    }
}
```

## 6. Pseudocode (範例)

### PHP 範例

```php
<?php

namespace RefactoringGuru\Facade\Conceptual;

/**
 * The Facade class provides a simple interface to the complex logic of one or
 * several subsystems. The Facade delegates the client requests to the
 * appropriate objects within the subsystem.
 * 
 * 外觀類別為一個或多個子系統的複雜邏輯提供了一個簡單的介面。
 */
class Facade
{
    protected $subsystem1;

    protected $subsystem2;

    public function __construct(
        Subsystem1 $subsystem1 = null,
        Subsystem2 $subsystem2 = null
    ) {
        $this->subsystem1 = $subsystem1 ?: new Subsystem1();
        $this->subsystem2 = $subsystem2 ?: new Subsystem2();
    }

    /**
     * The Facade's methods are convenient shortcuts to the sophisticated
     * functionality of the subsystems.
     */
    public function operation(): string
    {
        $result = "Facade initializes subsystems:\n";
        $result .= $this->subsystem1->operation1();
        $result .= $this->subsystem2->operation1();
        $result .= "Facade orders subsystems to perform the action:\n";
        $result .= $this->subsystem1->operationN();
        $result .= $this->subsystem2->operationZ();

        return $result;
    }
}

class Subsystem1
{
    public function operation1(): string { return "Subsystem1: Ready!\n"; }
    public function operationN(): string { return "Subsystem1: Go!\n"; }
}

class Subsystem2
{
    public function operation1(): string { return "Subsystem2: Get ready!\n"; }
    public function operationZ(): string { return "Subsystem2: Fire!\n"; }
}

function clientCode(Facade $facade)
{
    echo $facade->operation();
}

$facade = new Facade();
clientCode($facade);
```

### Python 範例

```python
from __future__ import annotations


class Facade:
    """
    The Facade class provides a simple interface to the complex logic of one or
    several subsystems.
    """

    def __init__(self, subsystem1: Subsystem1 = None, subsystem2: Subsystem2 = None) -> None:
        self._subsystem1 = subsystem1 or Subsystem1()
        self._subsystem2 = subsystem2 or Subsystem2()

    def operation(self) -> str:
        results = []
        results.append("Facade initializes subsystems:")
        results.append(self._subsystem1.operation1())
        results.append(self._subsystem2.operation1())
        results.append("Facade orders subsystems to perform the action:")
        results.append(self._subsystem1.operation_n())
        results.append(self._subsystem2.operation_z())
        return "\n".join(results)


class Subsystem1:
    def operation1(self) -> str:
        return "Subsystem1: Ready!"

    def operation_n(self) -> str:
        return "Subsystem1: Go!"


class Subsystem2:
    def operation1(self) -> str:
        return "Subsystem2: Get ready!"

    def operation_z(self) -> str:
        return "Subsystem2: Fire!"


def client_code(facade: Facade) -> None:
    print(facade.operation(), end="")


if __name__ == "__main__":
    facade = Facade()
    client_code(facade)
```

## 7. Pros and Cons (優點和缺點)

**優點：**
*   你可以讓自己的程式碼獨立於複雜子系統。

**缺點：**
*   外觀可能成為與程式中所有類別都耦合的上帝物件。
