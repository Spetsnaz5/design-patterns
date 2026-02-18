# Prototype 設計模式

## 1. Intent (意圖)
![prototype](../images/prototype.png)
原型模式 (Prototype) 是一種創建型設計模式，它能讓你複製現有的物件，而無需使程式碼依賴它們所屬的類別。

## 2. Problem (問題)
![prototype-problem](../images/prototype-problem.png)
直接複製一個物件時，常會遇到兩個主要困難：
1. **私有欄位限制**：物件內部的私有欄位（private fields）無法從外部直接讀取，導致無法完全複製物件的狀態。
2. **具體類別耦合**：當你只知道物件的介面（Interface）而不知道其具體類別時，無法使用 `new` 運算子建立相同類型的物件。

## 3. 如何實作 (How to Implement)
1. **建立原型介面**：建立一個原型介面，並在其中宣告 `clone` 方法。
2. **實作複製建構子**：在類別中定義一個特殊的「複製建構子」，將其所有欄位值（包括私有的）複製到新實體中。
3. **實作 `clone` 方法**：在每個具體類別中實作 `clone` 方法。
4. **使用原型註冊表 (選填)**：建立一個集中的原型註冊表，用來儲存和檢索常用的原型物件。

## 4. Structure (物件結構)

```text
+-----------------------+           +-----------------------+
| <<interface>>         |           |        Client         |
|       Prototype       |           |                       |
+-----------------------+           +-----------------------+
| + clone(): Prototype  |<----------| - prototype: Prototype|
+-----------+-----------+           +-----------+-----------+
            ^                                   |
            |                                   |
+-----------+-----------+                       |
|   ConcretePrototype   |                       |
+-----------------------+<----------------------+
| - field1              |
+-----------------------+
| + clone(): Prototype  |
+-----------------------+
```

**詳細解說：**
1.  **Prototype (原型介面)**：宣告克隆方法。
2.  **Concrete Prototype (具體原型)**：實作克隆方法。
3.  **Client (客戶端)**：可以透過呼叫實作了原型介面的物件的克隆方法來生成物件的副本。

## 5. Applicability (適用性)
當您需要複製物件而不依賴其具體類別時（特別是在處理來自第三方的程式碼時），請使用原型模式。此外，如果您想減少專門用於物件初始化的子類別數量（透過複製預先配置好的原型），此模式也非常適用。

### 使用場景範例 (PHP)

**場景一：形狀克隆 (Shape Cloning)**
假設你有一個形狀類別層次結構。你希望能夠在不依賴具體類別（如圓形或矩形）的情況下，複製現有的形狀物件。

```php
/**
 * 基礎形狀原型 (Base Shape Prototype)
 */
abstract class Shape {
    public $x;
    public $y;
    public $color;

    // 複製建構子 (Copy Constructor)
    public function __construct($source = null) {
        if ($source instanceof Shape) {
            $this->x = $source->x;
            $this->y = $source->y;
            $this->color = $source->color;
        }
    }

    abstract public function clone(): Shape;
}

/**
 * 矩形原型 (Rectangle Prototype)
 */
class Rectangle extends Shape {
    public $width;
    public $height;

    public function __construct($source = null) {
        parent::__construct($source);
        if ($source instanceof Rectangle) {
            $this->width = $source->width;
            $this->height = $source->height;
        }
    }

    public function clone(): Shape {
        return new Rectangle($this);
    }
}

/**
 * 圓形原型 (Circle Prototype)
 */
class Circle extends Shape {
    public $radius;

    public function __construct($source = null) {
        parent::__construct($source);
        if ($source instanceof Circle) {
            $this->radius = $source->radius;
        }
    }

    public function clone(): Shape {
        return new Circle($this);
    }
}

// 客戶端使用
$circle = new Circle();
$circle->x = 10;
$circle->y = 10;
$circle->radius = 20;

$anotherCircle = $circle->clone();
```

## 6. Pseudocode (範例)

### PHP 範例

```php
<?php

namespace RefactoringGuru\Prototype\Conceptual;

/**
 * The example class that has cloning ability. We'll see how the values of field
 * with different types will be cloned.
 * 
 * 具有克隆能力的範例類別。我們將看到不同類型的欄位值如何被克隆。
 */
class Prototype
{
    public $primitive;
    public $component;
    public $circularReference;

    /**
     * PHP has built-in cloning support. You can `clone` an object without
     * defining any special methods as long as it has only primitive fields.
     * Fields containing objects are cloned as references.
     * 
     * PHP 具有內建的克隆支援。只要物件只有原始類型欄位，你就可以在不定義任何
     * 特殊方法的情況下 `clone` 該物件。
     */
    public function __construct()
    {
    }

    /**
     * To clone nested objects, you'll have to use the `__clone` magic method.
     * 
     * 要克隆巢狀物件，你必須使用 `__clone` 魔術方法。
     */
    public function __clone()
    {
        $this->component = clone $this->component;

        // Cloning an object that has a nested object with backreference
        // requires special treatment.
        // 
        // 克隆具有指向父物件的巢狀物件需要特殊處理。
        $this->circularReference = clone $this->circularReference;
        $this->circularReference->prototype = $this;
    }
}

class ComponentWithBackReference
{
    public $prototype;

    /**
     * @param Prototype $prototype
     */
    public function __construct(Prototype $prototype)
    {
        $this->prototype = $prototype;
    }
}

/**
 * The client code.
 */
function clientCode()
{
    $p1 = new Prototype();
    $p1->primitive = 245;
    $p1->component = new \DateTime();
    $p1->circularReference = new ComponentWithBackReference($p1);

    $p2 = clone $p1;
    if ($p1->primitive === $p2->primitive) {
        echo "Primitive field values have been carried over to a clone. Yay!\n";
    }
    if ($p1->component === $p2->component) {
        echo "Simple component has not been cloned. Booo!\n";
    } else {
        echo "Simple component has been cloned. Yay!\n";
    }
}

clientCode();
```

### Python 範例

```python
import copy


class SelfReferencingEntity:
    def __init__(self):
        self.parent = None

    def set_parent(self, parent):
        self.parent = parent


class SomeComponent:
    """
    Python provides its own interface of Prototype via `copy.copy` and
    `copy.deepcopy` functions. And any class that wants to implement custom
    implementations have to override `__copy__` and `__deepcopy__` member
    functions.
    
    Python 透過 `copy.copy` 和 `copy.deepcopy` 函數提供自己的原型介面。
    """

    def __init__(self, some_int, some_list_of_objects, some_circular_ref):
        self.some_int = some_int
        self.some_list_of_objects = some_list_of_objects
        self.some_circular_ref = some_circular_ref

    def __copy__(self):
        """
        Create a shallow copy. This method will be called when someone calls
        `copy.copy` with this object and the returned value is returned as the
        shallow copy.
        
        建立淺拷貝。
        """

        # First, let's create copies of the nested objects.
        some_list_of_objects = copy.copy(self.some_list_of_objects)
        some_circular_ref = copy.copy(self.some_circular_ref)

        # Then, let's clone the object itself, using the prepared clones of the
        # nested objects.
        new = self.__class__(
            self.some_int, some_list_of_objects, some_circular_ref
        )
        new.__dict__.update(self.__dict__)

        return new

    def __deepcopy__(self, memo=None):
        """
        Create a deep copy. This method will be called when someone calls
        `copy.deepcopy` with this object and the returned value is returned as
        the deep copy.
        
        建立深拷貝。
        """
        if memo is None:
            memo = {}

        # First, let's create copies of the nested objects.
        some_list_of_objects = copy.deepcopy(self.some_list_of_objects, memo)
        some_circular_ref = copy.deepcopy(self.some_circular_ref, memo)

        # Then, let's clone the object itself, using the prepared clones of the
        # nested objects.
        new = self.__class__(
            self.some_int, some_list_of_objects, some_circular_ref
        )
        new.__dict__ = copy.deepcopy(self.__dict__, memo)

        return new


if __name__ == "__main__":

    list_of_objects = [1, {1, 2, 3}, [1, 2, 3]]
    circular_ref = SelfReferencingEntity()
    component = SomeComponent(23, list_of_objects, circular_ref)
    circular_ref.set_parent(component)

    shallow_copied_component = copy.copy(component)
    deep_copied_component = copy.deepcopy(component)
    
    print("Prototype demonstration finished.")
```

## 7. Pros and Cons (優點和缺點)

**優點：**
*   你可以克隆物件而無需與它們具體的類別相耦合。
*   你可以克隆預定義的原型，避免重複的初始化程式碼。
*   你可以更方便地建立複雜物件。

**缺點：**
*   當克隆包含循環引用的複雜物件時，實作可能會非常棘手。
