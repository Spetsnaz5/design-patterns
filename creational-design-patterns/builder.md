# Builder 設計模式

## 1. Intent (意圖)
![builder](../images/builder.png)
生成器模式 (Builder) 是一種創建型設計模式，它能讓你分步驟建立複雜物件。該模式允許你使用相同的建立程式碼生成不同類型和形式的物件。

## 2. Problem (問題)
![builder-problem](../images/builder-problem.png)
當一個物件需要經過繁瑣的步驟才能建立完成，且其中包含許多選填的欄位或巢狀物件時。如果使用傳統的建構子，會導致建構子參數過多（伸縮建構子/Telescoping Constructor），或者建立一個包含大量未使用參數的臃腫子類別。例如，建立一棟房子可能需要考慮是否有車庫、游泳池、花園或雕像，並非每棟房子都需要所有功能。

## 3. 如何實作 (How to Implement)
1. **定義建立步驟**：明確所有產品變體通用的建立步驟。
2. **宣告生成器介面**：在基礎生成器介面中宣告這些步驟。
3. **實作具體生成器**：為每個產品變體建立具體生成器類別，並實作其建立步驟。
4. **獲取產品方法**：在具體生成器中實作一個獲取最後產品的方法（注意：產品不一定要有通用的介面）。
5. **考慮主管類別 (Director)**：建立一個主管類別，負責定義呼叫建立步驟的順序，以生產常用的產品配置。
6. **客戶端呼叫**：客戶端同時建立生成器與主管物件。客戶端將生成器交給主管，主管執行建立過程，最後客戶端從生成器獲取成品。

## 4. Structure (物件結構)

```text
+-----------------------+           +-----------------------+
|       Director        |           |<<interface>> Builder  |
+-----------------------+           +-----------------------+
| - builder: Builder    |           | + reset()             |
+-----------------------+           | + buildStepA()        |
| + construct()         |           | + buildStepB()        |
+-----------+-----------+           +-----------+-----------+
            |                                   ^
            |           +-----------------------+-----------+
            |           |           ConcreteBuilder         |
            |           +-----------------------+-----------+
            +---------->| + buildStepA()                    |
                        | + buildStepB()                    |
                        | + getResult(): Product            |
                        +-----------------------------------+
```

**詳細解說：**
1.  **Builder (生成器介面)**：宣告所有具體生成器通用的產品建立步驟。
2.  **Concrete Builders (具體生成器)**：提供建立步驟的不同實作。具體生成器也可以製造不遵循通用介面的產品。
3.  **Products (產品)**：最終生成的物件。產品不一定需要屬於同一類別層次結構或介面。
4.  **Director (主管類別)**：定義呼叫建立步驟的順序，以此建立特定的產品配置。非必要，適合建立標準流程
5.  **Client (客戶端)**：必須將某個生成器物件與主管類別關聯。通常透過主管類別建構子的參數進行一次性關聯，之後主管類別就能使用生成器物件完成後續所有的建立工作。

## 5. Applicability (適用性)
當您想要避免「伸縮建構子」（即建構子參數過多）時，請使用生成器模式。此外，當您希望使用相同的程式碼建立不同形式的產品（例如不同材質的房子），或是需要建立複雜物件（如組合樹）時，此模式也非常適用。

### 使用場景範例 (PHP)

**場景一：SQL 查詢產生器 (SQL Query Builder)**
建立一個 SQL 查詢語句涉及多個部分：`SELECT`, `WHERE`, `LIMIT`, `ORDER BY` 等。

```php
interface SQLQueryBuilder {
    public function select(string $table, array $fields): SQLQueryBuilder;
    public function where(string $field, string $value, string $operator = '='): SQLQueryBuilder;
    public function limit(int $start, int $offset): SQLQueryBuilder;
    public function getSQL(): string;
}
```

## 6. Pseudocode (範例)

### PHP 範例

```php
<?php

namespace RefactoringGuru\Builder\Conceptual;

/**
 * The Builder interface specifies methods for creating the different parts of
 * the Product objects.
 * 
 * 生成器介面指定了建立產品物件不同部分的方法。
 */
interface Builder
{
    public function producePartA(): void;

    public function producePartB(): void;

    public function producePartC(): void;
}

/**
 * The Concrete Builder classes follow the Builder interface and provide
 * specific implementations of the building steps. Your program may have several
 * variations of Builders, implemented differently.
 * 
 * 具體生成器類別遵循生成器介面並提供建築步驟的具體實作。
 */
class ConcreteBuilder1 implements Builder
{
    private $product;

    /**
     * A fresh builder instance should contain a blank product object, which is
     * used in further assembly.
     * 
     * 一個全新的生成器實體應包含一個空白產品物件，用於後續組裝。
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
     * All production steps work with the same product instance.
     * 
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
     * Concrete Builders are supposed to provide their own methods for
     * retrieving results. That's because various types of builders may create
     * entirely different products that don't follow the same interface.
     * 
     * 具體生成器應該提供自己的方法來獲取結果。
     */
    public function getProduct(): Product1
    {
        $result = $this->product;
        $this->reset();

        return $result;
    }
}

/**
 * It makes sense to use the Builder pattern only when your products are quite
 * complex and require extensive configuration.
 * 
 * 只有當產品相當複雜且需要廣泛配置時，使用生成器模式才有意義。
 */
class Product1
{
    public $parts = [];

    public function listParts(): void
    {
        echo "Product parts: " . implode(', ', $this->parts) . "\n\n";
    }
}

/**
 * The Director is only responsible for executing the building steps in a
 * particular sequence. It is helpful when producing products according to a
 * specific order or configuration. Strictly speaking, the Director class is
 * optional, since the client can control builders directly.
 * 
 * 主管類別僅負責按特定順序執行建築步驟。
 */
class Director
{
    /**
     * @var Builder
     */
    private $builder;

    /**
     * The Director works with any builder instance that the client code passes
     * to it. This way, the client code may alter the final type of the newly
     * assembled product.
     */
    public function setBuilder(Builder $builder): void
    {
        $this->builder = $builder;
    }

    /**
     * The Director can construct several product variations using the same
     * building steps.
     */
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
 * The client code creates a builder object, passes it to the director and then
 * initiates the construction process. The end result is retrieved from the
 * builder object.
 * 
 * 客戶端程式碼建立一個生成器物件，將其傳遞給主管，然後啟動建構過程。
 */
function clientCode(Director $director)
{
    $builder = new ConcreteBuilder1();
    $director->setBuilder($builder);

    echo "Standard basic product:\n";
    $director->buildMinimalViableProduct();
    $builder->getProduct()->listParts();

    echo "Standard full featured product:\n";
    $director->buildFullFeaturedProduct();
    $builder->getProduct()->listParts();

    // Remember, the Builder pattern can be used without a Director class.
    echo "Custom product:\n";
    $builder->producePartA();
    $builder->producePartC();
    $builder->getProduct()->listParts();
}

$director = new Director();
clientCode($director);
```

### Python 範例

```python
from __future__ import annotations
from abc import ABC, abstractmethod
from typing import Any


class Builder(ABC):
    """
    The Builder interface specifies methods for creating the different parts of
    the Product objects.
    
    生成器介面指定了建立產品物件不同部分的方法。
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
    The Concrete Builder classes follow the Builder interface and provide
    specific implementations of the building steps. Your program may have
    several variations of Builders, implemented differently.
    
    具體生成器類別遵循生成器介面並提供建築步驟的具體實作。
    """

    def __init__(self) -> None:
        """
        A fresh builder instance should contain a blank product object, which is
        used in further assembly.
        """
        self.reset()

    def reset(self) -> None:
        self._product = Product1()

    @property
    def product(self) -> Product1:
        """
        Concrete Builders are supposed to provide their own methods for
        retrieving results. That's because various types of builders may create
        entirely different products that don't follow the same interface.
        """
        product = self._product
        self.reset()
        return product

    def produce_part_a(self) -> None:
        self._product.add("PartA1")

    def produce_part_b(self) -> None:
        self._product.add("PartB1")

    def produce_part_c(self) -> None:
        self._product.add("PartC1")


class Product1():
    """
    It makes sense to use the Builder pattern only when your products are quite
    complex and require extensive configuration.
    
    只有當產品相當複雜且需要廣泛配置時，使用生成器模式才有意義。
    """

    def __init__(self) -> None:
        self.parts = []

    def add(self, part: Any) -> None:
        self.parts.append(part)

    def list_parts(self) -> None:
        print(f"Product parts: {', '.join(self.parts)}", end="")


class Director:
    """
    The Director is only responsible for executing the building steps in a
    particular sequence. It is helpful when producing products according to a
    specific order or configuration. Strictly speaking, the Director class is
    optional, since the client can control builders directly.
    
    主管類別僅負責按特定順序執行建築步驟。
    """

    def __init__(self) -> None:
        self._builder = None

    @property
    def builder(self) -> Builder:
        return self._builder

    @builder.setter
    def builder(self, builder: Builder) -> None:
        """
        The Director works with any builder instance that the client code passes
        to it. This way, the client code may alter the final type of the newly
        assembled product.
        """
        self._builder = builder

    """
    The Director can construct several product variations using the same
    building steps.
    """

    def build_minimal_viable_product(self) -> None:
        self.builder.produce_part_a()

    def build_full_featured_product(self) -> None:
        self.builder.produce_part_a()
        self.builder.produce_part_b()
        self.builder.produce_part_c()


if __name__ == "__main__":
    """
    The client code creates a builder object, passes it to the director and then
    initiates the construction process. The end result is retrieved from the
    builder object.
    
    客戶端程式碼建立一個生成器物件，將其傳遞給主管，然後啟動建構過程。
    """

    director = Director()
    builder = ConcreteBuilder1()
    director.builder = builder

    print("Standard basic product: ")
    director.build_minimal_viable_product()
    builder.product.list_parts()

    print("\n")

    print("Standard full featured product: ")
    director.build_full_featured_product()
    builder.product.list_parts()

    print("\n")

    # Remember, the Builder pattern can be used without a Director class.
    print("Custom product: ")
    builder.produce_part_a()
    builder.produce_part_b()
    builder.product.list_parts()
```

## 7. Pros and Cons (優點和缺點)

**優點：**
*   你可以分步驟建立物件，暫緩建立步驟或遞迴執行步驟。
*   建立不同形式的產品時，你可以複用相同的建立程式碼。
*   單一職責原則：你可以將複雜的建立程式碼從產品的業務邏輯中分離出來。

**缺點：**
*   由於該模式需要建立多個新的類別，程式碼的整體複雜度會增加。
