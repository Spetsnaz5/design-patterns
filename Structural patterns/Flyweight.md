# 享元模式 (Flyweight)

![享元模式](https://refactoring.guru/images/patterns/content/flyweight/flyweight-2x.png)

## 意圖 (Intent)

**享元**是一種結構型設計模式，它透過共享多個物件所共有的相同狀態，讓你能在有限的記憶體容量中載入更多物件。

---

## 問題 (Problem)

假設你正在開發一款簡單的遊戲：玩家在森林中移動並與樹木互動。每棵樹都有獨特的座標 $(x, y)$，但許多樹的品種、顏色和紋理都是相同的。

如果你為每棵樹都建立一個包含所有數據的完整物件，當森林中有數百萬棵樹時，應用程式將耗盡所有可用記憶體並崩潰。

![問題示意圖](https://refactoring.guru/images/patterns/diagrams/flyweight/problem-en.png)

---

## 解決方案 (Solution)

享元模式建議停止在每個物件中儲存所有數據，而是將數據分為兩部分：
1.  **內在狀態 (Intrinsic State)**：包含在享元物件中，不隨情境改變而改變的共享數據（如：樹的品種、顏色、紋理）。這些數據僅需儲存一份。
2.  **外在狀態 (Extrinsic State)**：隨情境改變而改變的數據（如：樹的座標 $x, y$）。這些數據由用戶端儲存，並在呼叫享元物件的方法時傳遞給它。

![解決方案示意圖](https://refactoring.guru/images/patterns/diagrams/flyweight/solution1-en-1.5x.png)

這樣一來，即使有數百萬棵樹，你也只需儲存幾十個享元物件（代表不同的樹種），以及數百萬個體積微小的「情境」物件（僅包含座標和對享元物件的引用）。

---

## 結構 (Structure)

![結構圖](https://refactoringguru.cn/images/patterns/diagrams/flyweight/structure.png)

1.  **享元 (Flyweight)**：類別包含原始物件中可在多個物件中共享的部分狀態。
2.  **情境 (Context)**：類別包含原始物件中各不相同的外在狀態。情境與享元物件結合，即可表示原始物件的全部狀態。
3.  **享元工廠 (Flyweight Factory)**：管理享元池。它確保享元物件能被正確共享。當用戶端請求享元時，工廠會檢查是否已存在，若存在則返回，否則建立新享元。
4.  **用戶端 (Client)**：負責計算或儲存享元的外在狀態。

---

## 虛擬碼 (Pseudocode)

此範例展示了如何使用**享元**模式，在渲染數百萬個粒子（如子彈、碎片）時節省記憶體。

![享元模式虛擬碼範例](https://refactoring.guru/images/patterns/diagrams/flyweight/example.png)

此模式將主要的 `Tree` 類別中重複的內在狀態抽取出來，移至享元類別 `TreeType` 中。現在，相同的數據不再儲存在多個物件中，而是保存在少數幾個享元物件中，並連結到作為情境的 `Tree` 物件。客戶端程式碼使用享元工廠來建立新的樹木物件，工廠封裝了搜尋正確物件並在需要時重用它的複雜邏輯。

```php
<?php

/**
 * 享元類別：包含樹木共享的內在狀態（名稱、顏色、紋理）。
 * 這些欄位儲存的值對許多棵樹來說都是相同的。
 * 例如，你不會在這裡找到樹的座標。
 * 但多棵樹共用的紋理和顏色會在這裡。
 * 由於這些數據通常很大，若每棵樹都儲存一份將浪費大量記憶體。
 * 因此，我們將紋理、顏色等重複資料抽取到一個獨立物件中，
 * 讓大量樹木物件都能共享引用。
 */
class TreeType
{
    private $name;
    private $color;
    private $texture;

    public function __construct(string $name, string $color, string $texture)
    {
        $this->name = $name;
        $this->color = $color;
        $this->texture = $texture;
    }

    public function draw($canvas, int $x, int $y): void
    {
        // 1. 根據類型、顏色和紋理建立點陣圖。
        // 2. 在畫布的 (x, y) 座標繪製點陣圖。
        echo "在 ($x, $y) 繪製 {$this->color} 的 {$this->name}（紋理：{$this->texture}）。\n";
    }
}

/**
 * 享元工廠：決定是重用現有享元，還是建立新物件。
 */
class TreeFactory
{
    private static $treeTypes = [];

    public static function getTreeType(string $name, string $color, string $texture): TreeType
    {
        $key = md5($name . $color . $texture);
        if (!isset(self::$treeTypes[$key])) {
            self::$treeTypes[$key] = new TreeType($name, $color, $texture);
        }
        return self::$treeTypes[$key];
    }
}

/**
 * 情境物件（Tree）：包含樹木的外在狀態。
 * 應用程式可以建立數十億個這樣的物件，因為它非常輕量：
 * 僅有兩個整數座標和一個享元引用欄位。
 */
class Tree
{
    private $x;
    private $y;
    private $type;

    public function __construct(int $x, int $y, TreeType $type)
    {
        $this->x = $x;
        $this->y = $y;
        $this->type = $type;
    }

    public function draw($canvas): void
    {
        $this->type->draw($canvas, $this->x, $this->y);
    }
}

/**
 * Tree 和 Forest 類別是享元的客戶端。
 * 如果不打算進一步開發 Tree 類別，可以將兩者合併。
 */
class Forest
{
    private $trees = [];

    public function plantTree(int $x, int $y, string $name, string $color, string $texture): void
    {
        $type = TreeFactory::getTreeType($name, $color, $texture);
        $this->trees[] = new Tree($x, $y, $type);
    }

    public function draw($canvas): void
    {
        foreach ($this->trees as $tree) {
            $tree->draw($canvas);
        }
    }
}

/**
 * 用戶端程式碼。
 */
$forest = new Forest();
$forest->plantTree(1, 2, "橡樹", "綠色", "oak_texture.png");
$forest->plantTree(3, 4, "橡樹", "綠色", "oak_texture.png"); // 重用享元
$forest->plantTree(5, 6, "松樹", "深綠色", "pine_texture.png");
$forest->plantTree(7, 8, "松樹", "深綠色", "pine_texture.png"); // 重用享元

$canvas = null;
$forest->draw($canvas);
```

---

## 適用範圍 (Applicability)

*   **僅當程式需要產生大量相近物件，且這些物件耗盡了可用記憶體時，才應使用享元模式。**

---

## 如何實現 (How to Implement)

1.  將類別的屬性劃分為內在狀態和外在狀態。
2.  建立享元類別，並將內在狀態保留在其中。
3.  建立享元工廠，用於快取和管理享元物件。
4.  建立情境類別，用於儲存外在狀態。情境類別應包含一個對享元物件的引用。

---

## 優缺點 (Pros and Cons)

| 優點 | 缺點 |
| :--- | :--- |
| ✓ 如果程式中有很多相似物件，可以節省大量記憶體。 | ✗ 可能需要犧牲執行效率來換取記憶體，因為每次呼叫享元方法時都需要重新計算部分情境數據。 |
| | ✗ 程式碼會變得更加複雜。 |

---

## 與其他模式的關係 (Relations with Other Patterns)

*   你可以使用**享元**來實作**組合模式 (Composite)** 樹的共享葉節點以節省記憶體。
*   **享元**解釋了如何建立大量的小物件，而**單例模式 (Singleton)** 解釋了如何建立唯一的物件。
*   如果您將物件的所有共享狀態簡化為只有一個享元物件，那麼它就會與單例相似。

---

## 程式碼範例 (Code Examples)

### PHP 範例

#### 概念範例

```php
<?php

namespace RefactoringGuru\Flyweight\Conceptual;

/**
 * 享元 (Flyweight) 儲存了原始物件中在多個物件之間共享的部分（內在狀態）。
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
        echo "Flyweight: 顯示共享狀態 ($s) 和獨特狀態 ($u)。\n";
    }
}

/**
 * 享元工廠 (Flyweight Factory) 建立並管理享元物件。
 */
class FlyweightFactory
{
    /**
     * @var Flyweight[]
     */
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
            echo "FlyweightFactory: 找不到享元，正在建立新的。\n";
            $this->flyweights[$key] = new Flyweight($sharedState);
        } else {
            echo "FlyweightFactory: 重用現有的享元。\n";
        }

        return $this->flyweights[$key];
    }

    public function listFlyweights(): void
    {
        $count = count($this->flyweights);
        echo "\nFlyweightFactory: 我有 $count 個享元：\n";
        foreach ($this->flyweights as $key => $flyweight) {
            echo $key . "\n";
        }
    }
}

/**
 * 用戶端程式碼。
 */
$factory = new FlyweightFactory([
    ["Chevrolet", "Camaro2018", "pink"],
    ["Mercedes Benz", "C300", "black"],
    ["Mercedes Benz", "C500", "red"],
    ["BMW", "M5", "red"],
    ["BMW", "X6", "white"],
]);

$factory->listFlyweights();

function addCarToPoliceDatabase(FlyweightFactory $ff, $plates, $owner, $brand, $model, $color) 
{
    echo "\nClient: 正在將車輛添加到資料庫。\n";
    $flyweight = $ff->getFlyweight([$brand, $model, $color]);

    // 用戶端程式碼儲存或計算外在狀態，並將其傳遞給享元的方法。
    $flyweight->operation([$plates, $owner]);
}

addCarToPoliceDatabase($factory, "CL234IR", "James Doe", "BMW", "M5", "red");
addCarToPoliceDatabase($factory, "CL234IR", "James Doe", "BMW", "X1", "red");

$factory->listFlyweights();
```

#### Output.txt: 執行結果

```text
FlyweightFactory: 我有 5 個享元：
Chevrolet_Camaro2018_pink
Mercedes Benz_C300_black
Mercedes Benz_C500_red
BMW_M5_red
BMW_X6_white

Client: 正在將車輛添加到資料庫。
FlyweightFactory: 重用現有的享元。
Flyweight: 顯示共享狀態 (["BMW","M5","red"]) 和獨特狀態 (["CL234IR","James Doe"])。

Client: 正在將車輛添加到資料庫。
FlyweightFactory: 找不到享元，正在建立新的。
Flyweight: 顯示共享狀態 (["BMW","X1","red"]) 和獨特狀態 (["CL234IR","James Doe"])。

FlyweightFactory: 我有 6 個享元：
...
```

#### 實戰範例

此範例展示了如何使用享元模式來最佳化文字編輯器中的字型與格式管理，避免為每個字元建立獨立的樣式物件。

```php
<?php

namespace RefactoringGuru\Flyweight\RealWorld;

/**
 * 享元類別：字元格式（內在狀態）。
 */
class CharacterFormat
{
    private $font;
    private $size;
    private $color;

    public function __construct(string $font, int $size, string $color)
    {
        $this->font = $font;
        $this->size = $size;
        $this->color = $color;
    }

    public function render(string $char): string
    {
        return "<span style=\"font-family:$this->font; font-size:{$this->size}px; color:$this->color;\">$char</span>";
    }
}

/**
 * 享元工廠。
 */
class CharacterFormatFactory
{
    private $formats = [];

    public function getFormat(string $font, int $size, string $color): CharacterFormat
    {
        $key = md5($font . $size . $color);
        if (!isset($this->formats[$key])) {
            $this->formats[$key] = new CharacterFormat($font, $size, $color);
        }

        return $this->formats[$key];
    }

    public function getFormatCount(): int
    {
        return count($this->formats);
    }
}

/**
 * 情境類別：具體字元。
 */
class Character
{
    private $symbol;
    private $format;

    public function __construct(string $symbol, CharacterFormat $format)
    {
        $this->symbol = $symbol;
        $this->format = $format;
    }

    public function render(): string
    {
        return $this->format->render($this->symbol);
    }
}

/**
 * 測試。
 */
$factory = new CharacterFormatFactory();
$document = [];

$f1 = $factory->getFormat("Arial", 12, "black");
$f2 = $factory->getFormat("Verdana", 14, "red");

$text = "Hello World!";
for ($i = 0; $i < strlen($text); $i++) {
    $format = ($i % 2 == 0) ? $f1 : $f2;
    $document[] = new Character($text[$i], $format);
}

echo "渲染文件內容：\n";
foreach ($document as $char) {
    echo $char->render();
}

echo "\n\n總共建立了 " . count($document) . " 個字元物件。\n";
echo "但只使用了 " . $factory->getFormatCount() . " 個格式物件（享元）。\n";
```

#### Output.txt: 執行結果

```text
渲染文件內容：
<span style="font-family:Arial; font-size:12px; color:black;">H</span>
<span style="font-family:Verdana; font-size:14px; color:red;">e</span>
<span style="font-family:Arial; font-size:12px; color:black;">l</span>
...
總共建立了 12 個字元物件。
但只使用了 2 個格式物件（享元）。
```

### Python 範例

#### 概念範例

```python
import json
from typing import Dict


class Flyweight():
    """
    享元 (Flyweight) 儲存共享狀態。
    """

    def __init__(self, shared_state: str) -> None:
        self._shared_state = shared_state

    def operation(self, unique_state: str) -> None:
        s = json.dumps(self._shared_state)
        u = json.dumps(unique_state)
        print(f"Flyweight: 顯示共享狀態 ({s}) 和獨特狀態 ({u})。", end="")


class FlyweightFactory():
    """
    享元工廠 (Flyweight Factory)。
    """

    _flyweights: Dict[str, Flyweight] = {}

    def __init__(self, initial_flyweights: list) -> None:
        for state in initial_flyweights:
            self._flyweights[self.get_key(state)] = Flyweight(state)

    def get_key(self, state: list) -> str:
        return "_".join(sorted(state))

    def get_flyweight(self, shared_state: list) -> Flyweight:
        key = self.get_key(shared_state)

        if not self._flyweights.get(key):
            print("FlyweightFactory: 找不到享元，正在建立新的。")
            self._flyweights[key] = Flyweight(shared_state)
        else:
            print("FlyweightFactory: 重用現有的享元。")

        return self._flyweights[key]

    def list_flyweights(self) -> None:
        count = len(self._flyweights)
        print(f"FlyweightFactory: 我有 {count} 個享元：")
        print("\n".join(self._flyweights.keys()), end="")


if __name__ == "__main__":
    factory = FlyweightFactory([
        ["Chevrolet", "Camaro2018", "pink"],
        ["Mercedes Benz", "C300", "black"],
        ["Mercedes Benz", "C500", "red"],
        ["BMW", "M5", "red"],
        ["BMW", "X6", "white"],
    ])

    factory.list_flyweights()

    def add_car_to_police_database(
        ff: FlyweightFactory, plates: str, owner: str,
        brand: str, model: str, color: str
    ) -> None:
        print("\n\nClient: 正在將車輛添加到資料庫。")
        flyweight = ff.get_flyweight([brand, model, color])
        flyweight.operation([plates, owner])

    add_car_to_police_database(
        factory, "CL234IR", "James Doe", "BMW", "M5", "red")

    add_car_to_police_database(
        factory, "CL234IR", "James Doe", "BMW", "X1", "red")

    print("\n")
    factory.list_flyweights()
```

#### Output.txt: 執行結果

```text
FlyweightFactory: 我有 5 個享元：
Chevrolet_Camaro2018_pink
Mercedes Benz_C300_black
Mercedes Benz_C500_red
BMW_M5_red
BMW_X6_white

Client: 正在將車輛添加到資料庫。
FlyweightFactory: 重用現有的享元。
Flyweight: 顯示共享狀態 (["BMW", "M5", "red"]) 和獨特狀態 (["CL234IR", "James Doe"])。

Client: 正在將車輛添加到資料庫。
FlyweightFactory: 找不到享元，正在建立新的。
Flyweight: 顯示共享狀態 (["BMW", "X1", "red"]) 和獨特狀態 (["CL234IR", "James Doe"])。

FlyweightFactory: 我有 6 個享元：
...
```
