# Flyweight 設計模式

## 1. Intent (意圖)
![flyweight](../images/flyweight.png)
享元模式 (Flyweight) 是一種結構型設計模式，它能讓你藉由共享多個物件所共有的相同狀態，在有限的記憶體容量中載入更多物件。

## 2. Problem (問題)
當應用程式需要處理大量相似物件，且這些物件佔用大量記憶體時，會導致程式崩潰。例如，在遊戲中，大量的子彈、飛彈等粒子物件，每個都包含重複的顏色和紋理數據，造成記憶體不足的問題。

## 3. 如何實作 (How to Implement)
1. 將類別的欄位分為「內蘊狀態」（不變且重複的數據）和「外蘊狀態」（每個物件獨有的上下文數據）。
2. 將內蘊狀態欄位保留在類別中並使其不可變，僅在建構函式中初始化。
3. 針對使用外蘊狀態欄位的方法，引入新參數來替代這些欄位。
4. （可選）建立一個工廠類別來管理享元物件池，在建立新享元前檢查是否存在匹配的享元。
5. 用戶端必須儲存或計算外蘊狀態的值，以便呼叫享元物件的方法。為了方便，外蘊狀態和享元引用欄位可以移至單獨的上下文類別。

## 4. Structure (物件結構)

```text
+-----------------------+           +-----------------------+
|   FlyweightFactory    |           |       Flyweight       |
+-----------------------+           +-----------------------+
| - flyweights: Map     |---------->| - intrinsicState      |
+-----------------------+           +-----------------------+
| + getFlyweight(state) |           | + operation(extState) |
+-----------+-----------+           +-----------+-----------+
            |                                   ^
            |           +-----------------------+-----------+
            |           |                Context            |
            |           +-----------------------+-----------+
            +---------->| - extrinsicState                  |
                        | - flyweight                       |
                        | + operation()                     |
                        +-----------------------------------+
```

**詳細解說：**
1.  **Flyweight (享元)**：包含原始物件中可在多個物件間共享的部分。享元中儲存的狀態稱為「內蘊狀態」。傳遞給享元方法的狀態稱為「外蘊狀態」。
2.  **Context (上下文)**：包含外蘊狀態，這部分在所有原始物件中是唯一的。
3.  **Flyweight Factory (享元工廠)**：管理享元物件池。透過工廠，客戶端不需直接建立享元。
4.  **Client (客戶端)**：負責計算或儲存外蘊狀態。

## 5. Applicability (適用性)
僅當程式必須支援大量物件，且這些物件幾乎無法容納於可用記憶體中時，才應使用享元模式。當應用程式需要生成大量相似物件、目標設備的可用記憶體耗盡，以及物件包含可提取並在多個物件之間共享的重複狀態時，此模式最為有用。

### 使用場景範例 (PHP)

**場景一：森林模擬（大量樹木物件）**
樹木的種類（內蘊狀態）共享，座標（外蘊狀態）獨立。

```php
class TreeType {
    private $name, $color, $texture;
    public function __construct($n, $c, $t) { $this->name = $n; $this->color = $c; $this->texture = $t; }
    public function draw($canvas, $x, $y) { echo "Drawing tree '{$this->name}' at ($x, $y)\n"; }
}

class TreeFactory {
    private static $treeTypes = [];
    public static function getTreeType($n, $c, $t) {
        $key = md5($n . $c . $t);
        if (!isset(self::$treeTypes[$key])) self::$treeTypes[$key] = new TreeType($n, $c, $t);
        return self::$treeTypes[$key];
    }
}
```

## 6. Pseudocode (範例)

### PHP 範例

```php
<?php

namespace RefactoringGuru\Flyweight\Conceptual;

/**
 * The Flyweight stores a common portion of the state (also called intrinsic
 * state) that belongs to multiple real business entities.
 * 
 * 享元儲存屬於多個實際業務實體的部分狀態（也稱為內蘊狀態）。
 */
class Flyweight
{
    private $sharedState;

    public function __construct($sharedState)
    {
        $this->sharedState = $sharedState;
    }

    public function operation($uniqueState): void
    {
        $s = json_encode($this->sharedState);
        $u = json_encode($uniqueState);
        echo "Flyweight: Displaying shared ($s) and unique ($u) state.\n";
    }
}

/**
 * The Flyweight Factory creates and manages the Flyweight objects.
 * 
 * 享元工廠建立並管理享元物件。
 */
class FlyweightFactory
{
    private $flyweights = [];

    public function __construct(array $initialFlyweights)
    {
        foreach ($initialFlyweights as $state) {
            $this->flyweights[$this->getKey($state)] = new Flyweight($state);
        }
    }

    private function getKey(array $state): string
    {
        ksort($state);
        return implode("_", $state);
    }

    public function getFlyweight(array $sharedState): Flyweight
    {
        $key = $this->getKey($sharedState);

        if (!isset($this->flyweights[$key])) {
            echo "FlyweightFactory: Can't find a flyweight, creating new one.\n";
            $this->flyweights[$key] = new Flyweight($sharedState);
        } else {
            echo "FlyweightFactory: Reusing existing flyweight.\n";
        }

        return $this->flyweights[$key];
    }
}

$factory = new FlyweightFactory([["Chevrolet", "Camaro2018", "pink"]]);
$flyweight = $factory->getFlyweight(["Chevrolet", "Camaro2018", "pink"]);
$flyweight->operation(["CL234IR", "James Doe"]);
```

### Python 範例

```python
import json
from typing import Dict


class Flyweight():
    """
    The Flyweight stores a common portion of the state (also called intrinsic
    state) that belongs to multiple real business entities.
    """

    def __init__(self, shared_state: str) -> None:
        self._shared_state = shared_state

    def operation(self, unique_state: str) -> None:
        s = json.dumps(self._shared_state)
        u = json.dumps(unique_state)
        print(f"Flyweight: Displaying shared ({s}) and unique ({u}) state.", end="")


class FlyweightFactory():
    """
    The Flyweight Factory creates and manages the Flyweight objects.
    """

    _flyweights: Dict[str, Flyweight] = {}

    def __init__(self, initial_flyweights: Dict) -> None:
        for state in initial_flyweights:
            self._flyweights[self.get_key(state)] = Flyweight(state)

    def get_key(self, state: Dict) -> str:
        return "_".join(sorted(state))

    def get_flyweight(self, shared_state: Dict) -> Flyweight:
        key = self.get_key(shared_state)

        if not self._flyweights.get(key):
            print("FlyweightFactory: Can't find a flyweight, creating new one.")
            self._flyweights[key] = Flyweight(shared_state)
        else:
            print("FlyweightFactory: Reusing existing flyweight.")

        return self._flyweights[key]


if __name__ == "__main__":
    factory = FlyweightFactory([["Chevrolet", "Camaro2018", "pink"]])
    flyweight = factory.get_flyweight(["Chevrolet", "Camaro2018", "pink"])
    flyweight.operation(["CL234IR", "James Doe"])
```

## 7. Pros and Cons (優點和缺點)

**優點：**
*   如果程式中有很多相似物件，你可以節省大量的記憶體空間。

**缺點：**
*   你可能需要犧牲執行速度來換取記憶體空間。
*   程式碼會變得更加複雜。
