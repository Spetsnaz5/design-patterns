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

![解決方案示意圖](https://refactoring.guru/images/patterns/diagrams/flyweight/example.png)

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

此範例展示了如何使用享元模式，在渲染數百萬個粒子（如子彈、碎片）時節省記憶體。

```php
<?php

/**
 * 享元類別：包含粒子的共享狀態（顏色、精靈圖）。
 */
class ParticleType
{
    private $color;
    private $sprite;

    public function __construct(string $color, string $sprite)
    {
        $this->color = $color;
        $this->sprite = $sprite;
    }

    public function draw($canvas, int $x, int $y, int $vector, int $speed)
    {
        // 使用內在狀態（顏色、精靈圖）和外在狀態（座標、速度）來渲染粒子
        echo "在 ($x, $y) 繪製 $this->color 粒子。
";
    }
}

/**
 * 享元工廠：封裝了建立享元的複雜邏輯。
 */
class ParticleFactory
{
    private static $particleTypes = [];

    public static function getParticleType(string $color, string $sprite): ParticleType
    {
        $key = md5($color . $sprite);
        if (!isset(self::$particleTypes[$key])) {
            self::$particleTypes[$key] = new ParticleType($color, $sprite);
        }
        return self::$particleTypes[$key];
    }
}

/**
 * 情境物件：包含粒子的外在狀態。
 */
class Particle
{
    private $x, $y, $vector, $speed;
    private $type;

    public function __construct(int $x, int $y, int $vector, int $speed, ParticleType $type)
    {
        $this->x = $x;
        $this->y = $y;
        $this->vector = $vector;
        $this->speed = $speed;
        $this->type = $type;
    }

    public function draw($canvas)
    {
        $this->type->draw($canvas, $this->x, $this->y, $this->vector, $this->speed);
    }
}

/**
 * 遊戲類別：包含大量粒子。
 */
class Game
{
    private $particles = [];

    public function addParticle(int $x, int $y, int $vector, int $speed, string $color, string $sprite)
    {
        $type = ParticleFactory::getParticleType($color, $sprite);
        $particle = new Particle($x, $y, $vector, $speed, $type);
        $this->particles[] = $particle;
    }

    public function draw($canvas)
    {
        foreach ($this->particles as $particle) {
            $particle->draw($canvas);
        }
    }
}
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
