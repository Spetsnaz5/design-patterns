# 生成器模式 (Builder)

![生成器](https://refactoring.guru/images/patterns/content/builder/builder-en.png)

## 意圖 (Intent)

**生成器**是一種創建型設計模式，使你能夠分步驟建立複雜物件。該模式允許你使用相同的生成程式碼建立不同類型和表示形式的物件。

---

## 問題 (Problem)

假設有一個複雜物件，在對其進行初始化時需要邁出許多繁瑣的步驟，這些步驟往往涉及許多相鄰物件。這種初始化程式碼通常被埋藏在一個包含眾多參數的巨型構造函數中，或者更糟糕的是，散落在客戶端程式碼各處。


例如，考慮如何建立一個 `House`（房屋）物件。建造一棟簡單的房子，你需要建造四面牆、地板、安裝門窗並蓋好屋頂。但如果你想要一棟更寬敞、更明亮的房子，帶有花園和其他設施（如暖氣、排水和電氣設備）呢？

![問題示意圖 1](https://refactoring.guru/images/patterns/diagrams/builder/problem1.png)

1.  **解決方案 A (繼承)**：為每種組合建立子類別。這會導致子類別數量爆炸。

![問題示意圖 2](https://refactoring.guru/images/patterns/diagrams/builder/problem2.png)

2.  **解決方案 B (巨型構造函數)**：在基礎類別中建立一個包含所有可能參數的構造函數。這會導致構造函數調用變得非常醜陋，因為大部分參數在多數情況下都用不到。

---

## 解決方案 (Solution)

生成器模式建議將物件構造程式碼從產品類別中抽取出來，並將其放在名為**生成器**的獨立物件中。

![解決方案示意圖](https://refactoring.guru/images/patterns/diagrams/builder/solution1.png)

該模式將物件構造過程劃分為一組步驟（例如 `buildWalls`、`buildDoor` 等）。每次建立物件時，你都在生成器物件上執行這些步驟。重點在於，你無需調用所有步驟，只需調用建立特定配置所需的步驟即可。

![解決方案示意圖](https://refactoring.guru/images/patterns/content/builder/builder-comic-1-en-1.5x.png)

**主管 (Director)**
你可以進一步將用於構造產品的一系列生成器步驟調用抽取到一個名為「主管」的獨立類別中。主管類別定義了執行構造步驟的**順序**，而生成器則提供這些步驟的具體實作。

![解決方案示意圖](https://refactoring.guru/images/patterns/content/builder/builder-comic-2-en-1.5x.png)

---

## 結構 (Structure)

![結構圖](https://refactoring.guru/images/patterns/diagrams/builder/structure.png)

1.  **生成器 (Builder)**：介面宣告在所有類型生成器中通用的產品構造步驟。
2.  **具體生成器 (Concrete Builders)**：提供構造過程的不同實作。具體生成器也可以構造不遵循通用介面的產品。
3.  **產品 (Products)**：是最終生成的物件。由不同生成器構造的產品無需屬於同一類別層次結構或介面。
4.  **主管 (Director)**：類別定義調用構造步驟的順序，這樣你就可以建立和重用特定的產品配置。
5.  **客戶端 (Client)**：必須將某個生成器物件與主管類別關聯。

---

## 虛擬碼 (Pseudocode)

此範例展示了如何使用**生成器**模式在建立不同配置的汽車（Car）及其對應的使用手冊（Manual）時重用相同的物件構造程式碼。

![生成器模式虛擬碼範例](https://refactoring.guru/images/patterns/diagrams/builder/example-en-1.5x.png)

作為一個生成器，它能讓你分步驟地建立複雜物件。生成器不允許其他物件在構造過程中存取正在建立的產品。主管類別（Director）定義了構造步驟的順序，而生成器則實作了這些步驟。最終，客戶端從生成器中獲取完整的產品實例。

```php
<?php

// 使用 Builder 模式只有在你的產品相當複雜且需要大量設定時才有意義。
// 以下兩個產品雖然相關，但沒有共同的介面。
class Car
{
    // 汽車可以有 GPS、行車電腦和若干座位。
    // 不同型號的汽車（跑車、SUV、敞篷車）可能安裝或啟用不同的功能。
}

class Manual
{
    // 每輛汽車都應該有與其設定對應的使用手冊，描述所有功能。
}

// 建造者介面指定建立產品物件的不同部件的方法。
interface Builder
{
    public function reset(): void;
    public function setSeats(int $number): void;
    public function setEngine(Engine $engine): void;
    public function setTripComputer(bool $enabled): void;
    public function setGPS(bool $enabled): void;
}

// 具體建造者類別遵循建造者介面，
// 並提供建造步驟的具體實作。你的程式可能有多個不同實作的建造者變體。
class CarBuilder implements Builder
{
    private Car $car;

    // 全新的建造者實例應包含一個空白產品物件，供後續組裝使用。
    public function __construct()
    {
        $this->reset();
    }

    // reset 方法清空正在建造的物件。
    public function reset(): void
    {
        $this->car = new Car();
    }

    // 所有生產步驟都作用於同一個產品實例。
    public function setSeats(int $number): void
    {
        // 設定汽車的座位數量。
    }

    public function setEngine(Engine $engine): void
    {
        // 安裝指定的引擎。
    }

    public function setTripComputer(bool $enabled): void
    {
        // 安裝行車電腦。
    }

    public function setGPS(bool $enabled): void
    {
        // 安裝全球定位系統。
    }

    // 具體建造者應提供自己的方法來擷取結果。
    // 這是因為各種建造者可能建立完全不同且不遵循相同介面的產品。
    // 因此，此類方法無法在建造者介面中宣告。
    //
    // 通常，在將最終結果回傳給客戶端後，建造者實例預期可以開始生產另一個產品。
    // 這就是為什麼通常的做法是在 getProduct 方法結尾呼叫 reset 方法。
    // 然而，此行為並非強制，你也可以讓建造者等待客戶端明確的 reset 呼叫後再處理前一個結果。
    public function getProduct(): Car
    {
        $product = $this->car;
        $this->reset();
        return $product;
    }
}

// 與其他創建型模式不同，Builder 讓你建構不遵循共同介面的產品。
class CarManualBuilder implements Builder
{
    private Manual $manual;

    public function __construct()
    {
        $this->reset();
    }

    public function reset(): void
    {
        $this->manual = new Manual();
    }

    public function setSeats(int $number): void
    {
        // 記錄汽車座位功能。
    }

    public function setEngine(Engine $engine): void
    {
        // 新增引擎說明。
    }

    public function setTripComputer(bool $enabled): void
    {
        // 新增行車電腦說明。
    }

    public function setGPS(bool $enabled): void
    {
        // 新增 GPS 說明。
    }

    public function getProduct(): Manual
    {
        // 回傳手冊並重置建造者。
        $product = $this->manual;
        $this->reset();
        return $product;
    }
}

// 指揮者只負責以特定順序執行建造步驟。
// 當需要按照特定順序或設定生產產品時很有幫助。
// 嚴格來說，指揮者類別是可選的，因為客戶端可以直接控制建造者。
class Director
{
    // 指揮者與客戶端程式碼傳入的任何建造者實例合作。
    // 這樣一來，客戶端程式碼可以改變最終組裝的產品類型。
    // 指揮者可以使用相同的建造步驟建構多個產品變體。
    public function constructSportsCar(Builder $builder): void
    {
        $builder->reset();
        $builder->setSeats(2);
        $builder->setEngine(new SportEngine());
        $builder->setTripComputer(true);
        $builder->setGPS(true);
    }

    public function constructSUV(Builder $builder): void
    {
        // ...
    }
}

// 客戶端程式碼建立建造者物件，將其傳入指揮者，然後啟動建造流程。
// 最終結果從建造者物件取得。
class Application
{
    public function makeCar(): void
    {
        $director = new Director();

        $carBuilder = new CarBuilder();
        $director->constructSportsCar($carBuilder);
        $car = $carBuilder->getProduct();

        $manualBuilder = new CarManualBuilder();
        $director->constructSportsCar($manualBuilder);
        // 最終產品通常從建造者物件取得，
        // 因為指揮者不知道且不依賴具體的建造者和產品。
        $manual = $manualBuilder->getProduct();
    }
}


// 使用範例
$app = new Application();
$app->makeCar();
```

---

## 適用範圍 (Applicability)

*   **消除「重疊構造函數 (Telescoping Constructor)」**：當你有一個包含十個可選參數的構造函數時，使用生成器可以讓你分步驟構建物件，只調用你需要的步驟。
*   **建立產品的不同表示形式**：例如，使用相同的構造過程來建造木屋或石屋。
*   **構造組合樹或其他複雜物件**：生成器讓你可以在構造步驟運行期間不暴露未完成的產品，這能防止客戶端獲取到不完整的結果。

---

## 如何實現 (How to Implement)

1.  清晰地定義通用的構造步驟。
2.  在基礎生成器介面中宣告這些步驟。
3.  為每個產品表示建立具體生成器類別，並實作其構造步驟。
4.  實作獲取結果的方法（注意：不同產品可能沒有共同介面，因此此方法通常不在生成器介面中）。
5.  考慮建立主管類別來封裝構造產品的多種方式。
6.  客戶端建立生成器和主管物件，並將生成器傳遞給主管進行構造。

---

## 優缺點 (Pros and Cons)

| 優點 | 缺點 |
| :--- | :--- |
| ✓ 可以分步構造物件，暫緩步驟或遞迴運行步驟。 | ✗ 由於該模式需要編寫多個新類別，程式碼的整體複雜度會增加。 |
| ✓ 生成不同表示形式的產品時，可以重用相同的構造程式碼。 | |
| ✓ **單一職責原則**。可以將複雜的構造程式碼從產品的業務邏輯中分離出來。 | |

---

## 與其他模式的關係 (Relations with Other Patterns)

*   許多設計從**工廠方法**（較簡單，可透過子類別進行客製化）開始，隨後演化為**抽象工廠**、**原型模式**或**生成器模式**（更靈活，但更複雜）。
*   **抽象工廠 (Abstract Factory)** 專注於建立一系列相關物件家族並立即返回產品；**生成器** 專注於分步構造複雜物件，並在最後一步才返回產品。
*   你可以使用**生成器**來構建**組合模式 (Composite)** 樹，因為構造步驟可以遞迴執行。
*   可以結合使用**生成器**和**橋接模式 (Bridge)**：主管類別充當抽象部分（Abstraction），而不同的生成器充當實作部分（Implementation）。
*   **抽象工廠**、**生成器**和**原型模式**都可以實作為**單例模式 (Singleton)**。
*   **生成器**模式可以返回一個**疊代器 (Iterator)**，以便客戶端在構造過程中遍歷產品的元件。

---

## 程式碼範例 (Code Examples)

### PHP 範例

#### 概念範例

```php
<?php

namespace RefactoringGuru\Builder\Conceptual;

/**
 * 生成器介面宣告了建立產品物件不同部分的方法。
 */
interface Builder
{
    public function producePartA(): void;

    public function producePartB(): void;

    public function producePartC(): void;
}

/**
 * 具體生成器類別遵循生成器介面，並提供建築步驟的具體實作。
 * 你的程式可以有多個不同的生成器變體。
 */
class ConcreteBuilder1 implements Builder
{
    private $product;

    /**
     * 一個新的生成器實例應包含一個空白產品物件，用於後續組裝。
     */
    public function __construct()
    {
        $this->reset();
    }

    public function reset(): void
    {
        $this->product = new Product1();
    }

    /**
     * 所有生產步驟都使用同一個產品實例。
     */
    public function producePartA(): void
    {
        $this->product->parts[] = "PartA1";
    }

    public function producePartB(): void
    {
        $this->product->parts[] = "PartB1";
    }

    public function producePartC(): void
    {
        $this->product->parts[] = "PartC1";
    }

    /**
     * 具體生成器通常會提供自己的方法來獲取結果。
     * 這是因為不同類型的生成器可能會建立完全不同且不遵循相同介面的產品。
     */
    public function getProduct(): Product1
    {
        $result = $this->product;
        $this->reset();

        return $result;
    }
}

/**
 * 只有當產品非常複雜且需要大量配置時，使用生成器模式才有意義。
 */
class Product1
{
    public $parts = [];

    public function listParts(): void
    {
        echo "產品零件: " . implode(', ', $this->parts) . "\n\n";
    }
}

/**
 * 主管僅負責按特定順序執行建築步驟。
 */
class Director
{
    private $builder;

    public function setBuilder(Builder $builder): void
    {
        $this->builder = $builder;
    }

    public function buildMinimalViableProduct(): void
    {
        $this->builder->producePartA();
    }

    public function buildFullFeaturedProduct(): void
    {
        $this->builder->producePartA();
        $this->builder->producePartB();
        $this->builder->producePartC();
    }
}

/**
 * 客戶端程式碼建立生成器物件，將其傳遞給主管，然後啟動建築過程。
 */
function clientCode(Director $director)
{
    $builder = new ConcreteBuilder1();
    $director->setBuilder($builder);

    echo "標準基礎產品：\n";
    $director->buildMinimalViableProduct();
    $builder->getProduct()->listParts();

    echo "標準全功能產品：\n";
    $director->buildFullFeaturedProduct();
    $builder->getProduct()->listParts();

    echo "自定義產品：\n";
    $builder->producePartA();
    $builder->producePartC();
    $builder->getProduct()->listParts();
}

$director = new Director();
clientCode($director);
```

#### Output.txt: 執行結果

```text
標準基礎產品：
產品零件: PartA1

標準全功能產品：
產品零件: PartA1, PartB1, PartC1

自定義產品：
產品零件: PartA1, PartC1
```

#### 實戰範例

此範例展示了如何使用生成器模式來建立不同類型（MySQL 與 PostgreSQL）的 SQL 查詢語句。

```php
<?php

namespace RefactoringGuru\Builder\RealWorld;

/**
 * 生成器介面宣告了一組用於建立 SQL 查詢的方法。
 */
interface SQLQueryBuilder
{
    public function select(string $table, array $fields): SQLQueryBuilder;

    public function where(string $field, string $value, string $operator = '='): SQLQueryBuilder;

    public function limit(int $start, int $offset): SQLQueryBuilder;

    public function getSQL(): string;
}

/**
 * 具體生成器：MySQL 查詢生成器。
 */
class MysqlQueryBuilder implements SQLQueryBuilder
{
    protected $query;

    protected function reset(): void
    {
        $this->query = new \stdClass();
    }

    public function select(string $table, array $fields): SQLQueryBuilder
    {
        $this->reset();
        $this->query->base = "SELECT " . implode(", ", $fields) . " FROM " . $table;
        $this->query->type = 'select';

        return $this;
    }

    public function where(string $field, string $value, string $operator = '='): SQLQueryBuilder
    {
        if (!in_array($this->query->type, ['select', 'update', 'delete'])) {
            throw new \Exception("WHERE can only be added to SELECT, UPDATE OR DELETE");
        }
        $this->query->where[] = "$field $operator '$value'";

        return $this;
    }

    public function limit(int $start, int $offset): SQLQueryBuilder
    {
        if (!in_array($this->query->type, ['select'])) {
            throw new \Exception("LIMIT can only be added to SELECT");
        }
        $this->query->limit = " LIMIT " . $start . ", " . $offset;

        return $this;
    }

    public function getSQL(): string
    {
        $query = $this->query;
        $sql = $query->base;
        if (!empty($query->where)) {
            $sql .= " WHERE " . implode(' AND ', $query->where);
        }
        if (isset($query->limit)) {
            $sql .= $query->limit;
        }
        $sql .= ";";
        return $sql;
    }
}

/**
 * 具體生成器：PostgreSQL 查詢生成器。
 */
class PostgresQueryBuilder extends MysqlQueryBuilder
{
    public function limit(int $start, int $offset): SQLQueryBuilder
    {
        parent::limit($start, $offset);
        $this->query->limit = " LIMIT " . $start . " OFFSET " . $offset;

        return $this;
    }
}

/**
 * 測試。
 */
function clientCode(SQLQueryBuilder $queryBuilder)
{
    $query = $queryBuilder
        ->select("users", ["name", "email", "password"])
        ->where("age", "18", ">")
        ->where("age", "30", "<")
        ->limit(10, 20)
        ->getSQL();

    echo $query;
}

echo "測試 MySQL 查詢生成器：\n";
clientCode(new MysqlQueryBuilder());

echo "\n\n測試 PostgreSQL 查詢生成器：\n";
clientCode(new PostgresQueryBuilder());
```

#### Output.txt: 執行結果

```text
測試 MySQL 查詢生成器：
SELECT name, email, password FROM users WHERE age > '18' AND age < '30' LIMIT 10, 20;

測試 PostgreSQL 查詢生成器：
SELECT name, email, password FROM users WHERE age > '18' AND age < '30' LIMIT 10 OFFSET 20;
```

### Python 範例

#### 概念範例

```python
from __future__ import annotations
from abc import ABC, abstractmethod
from typing import Any


class Builder(ABC):
    """
    生成器介面宣告了建立產品物件不同部分的方法。
    """
    @property
    @abstractmethod
    def product(self) -> None:
        pass

    @abstractmethod
    def produce_part_a(self) -> None:
        pass

    @abstractmethod
    def produce_part_b(self) -> None:
        pass

    @abstractmethod
    def produce_part_c(self) -> None:
        pass


class ConcreteBuilder1(Builder):
    """
    具體生成器類別遵循生成器介面，並提供建築步驟的具體實作。
    """
    def __init__(self) -> None:
        self.reset()

    def reset(self) -> None:
        self._product = Product1()

    @property
    def product(self) -> Product1:
        product = self._product
        self.reset()
        return product

    def produce_part_a(self) -> None:
        self._product.add("零件 A1")

    def produce_part_b(self) -> None:
        self._product.add("零件 B1")

    def produce_part_c(self) -> None:
        self._product.add("零件 C1")


class Product1():
    """
    只有當產品非常複雜且需要大量配置時，使用生成器模式才有意義。
    """
    def __init__(self) -> None:
        self.parts = []

    def add(self, part: Any) -> None:
        self.parts.append(part)

    def list_parts(self) -> None:
        print(f"產品零件: {', '.join(self.parts)}", end="")


class Director:
    """
    主管僅負責按特定順序執行建築步驟。
    """
    def __init__(self) -> None:
        self._builder = None

    @property
    def builder(self) -> Builder:
        return self._builder

    @builder.setter
    def builder(self, builder: Builder) -> None:
        self._builder = builder

    def build_minimal_viable_product(self) -> None:
        self.builder.produce_part_a()

    def build_full_featured_product(self) -> None:
        self.builder.produce_part_a()
        self.builder.produce_part_b()
        self.builder.produce_part_c()


if __name__ == "__main__":
    director = Director()
    builder = ConcreteBuilder1()
    director.builder = builder

    print("標準基礎產品：")
    director.build_minimal_viable_product()
    builder.product.list_parts()

    print("\n\n標準全功能產品：")
    director.build_full_featured_product()
    builder.product.list_parts()

    print("\n\n自定義產品：")
    builder.produce_part_a()
    builder.produce_part_c()
    builder.product.list_parts()
```

#### Output.txt: 執行結果

```text
標準基礎產品：
產品零件: 零件 A1

標準全功能產品：
產品零件: 零件 A1, 零件 B1, 零件 C1

自定義產品：
產品零件: 零件 A1, 零件 C1
```
