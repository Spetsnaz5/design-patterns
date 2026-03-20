# 範本方法模式 (Template Method)

![範本方法模式](https://refactoring.guru/images/patterns/content/template-method/template-method-2x.png)

## 意圖 (Intent)

**範本方法**是一種行為設計模式，它在超類別中定義了一個演算法的框架，允許子類別在不修改結構的情況下重寫演算法的特定步驟。

---

## 問題 (Problem)

假設你正在開發一款分析公司文件的應用程式。使用者可以上傳不同格式的文件（如 PDF、DOC、CSV），而你的程式碼需要從中提取有意義的數據。

你發現，無論文件格式如何，處理流程都非常相似：
1.  開啟檔案。
2.  讀取原始數據。
3.  解析數據。
4.  產生報告。
5.  關閉檔案。

雖然「解析數據」的步驟在不同格式下完全不同，但其餘步驟幾乎是一樣的。如果你為每種格式都建立一個完整的類別，程式碼中會充斥著大量的重複內容。

![問題示意圖](https://refactoring.guru/images/patterns/diagrams/template-method/problem-1.5x.png)

---

## 解決方案 (Solution)

範本方法模式建議將演算法分解為一系列步驟，然後將這些步驟轉換為方法，最後在單一的**範本方法**中呼叫這些方法。

演算法的結構（步驟的順序）被定義在超類別中。對於那些在子類別中可能有所不同的步驟，超類別將其宣告為抽象方法。

子類別可以重寫這些抽象方法，但不能修改範本方法本身。這確保了演算法的整體結構保持不變，同時允許子類別客製化特定的行為。

---

## 結構 (Structure)

![結構圖](https://refactoring.guru/images/patterns/diagrams/template-method/structure.png)

1.  **抽象類別 (Abstract Class)**：宣告了作為演算法步驟的方法，以及按特定順序呼叫這些方法的範本方法。範本方法通常被宣告為 `final` 以防止子類別重寫。
2.  **具體類別 (Concrete Classes)**：可以重寫所有步驟，但不能重寫範本方法本身。

---

## 虛擬碼 (Pseudocode)

在本範例中，**範本方法**模式為簡單策略遊戲中的不同種族 AI 定義了一個通用框架。

![範本方法模式虛擬碼範例](https://refactoring.guru/images/patterns/diagrams/template-method/example.png)

遊戲中的所有種族（如獸人或人類）都有相似的行為模式：收集資源、建造建築、訓練士兵以及發動攻擊。抽象基底類別定義了執行這些步驟的順序。對於所有種族都相同的步驟（如收集資源），基底類別提供了預設實作。而那些對於不同種族有顯著差異的步驟（如建造特定建築），則留給子類別去實作。

```php
<?php

// 抽象類別定義了包含演算法骨架的範本方法，
// 通常由對抽象原始操作的呼叫組成。
// 具體子類別實作這些操作，但保留範本方法本身不變。
abstract class GameAI
{
    // 範本方法定義演算法的骨架。
    public function turn(): void
    {
        $this->collectResources();
        $this->buildStructures();
        $this->buildUnits();
        $this->attack();
    }

    // 某些步驟可以直接在基礎類別中實作。
    public function collectResources(): void
    {
        foreach ($this->builtStructures as $s) {
            $s->collect();
        }
    }

    // 還有一些可以定義為抽象的。
    abstract public function buildStructures(): void;

    abstract public function buildUnits(): void;

    // 一個類別可以有多個範本方法。
    public function attack(): void
    {
        $enemy = $this->closestEnemy();
        if ($enemy === null) {
            $this->sendScouts($map->center);
        } else {
            $this->sendWarriors($enemy->position);
        }
    }

    abstract public function sendScouts(Position $position): void;

    abstract public function sendWarriors(Position $position): void;
}

// 具體類別必須實作基礎類別的所有抽象操作，
// 但不能覆寫範本方法本身。
class OrcsAI extends GameAI
{
    public function buildStructures(): void
    {
        if ($thereAreSomeResources) {
            // 建造農場，然後兵營，然後要塞。
        }
    }

    public function buildUnits(): void
    {
        if ($thereArePlentyOfResources) {
            if ($thereAreNoScouts) {
                // 訓練農奴，加入偵察小組。
            } else {
                // 訓練戰士，加入戰士小組。
            }
        }
    }

    // ...

    public function sendScouts(Position $position): void
    {
        if (count($this->scouts) > 0) {
            // 將偵察兵派往該位置。
        }
    }

    public function sendWarriors(Position $position): void
    {
        if (count($this->warriors) > 5) {
            // 將戰士派往該位置。
        }
    }
}

// 子類別也可以覆寫一些帶有預設實作的操作。
class MonstersAI extends GameAI
{
    public function collectResources(): void
    {
        // 怪物不收集資源。
    }

    public function buildStructures(): void
    {
        // 怪物不建造建築。
    }

    public function buildUnits(): void
    {
        // 怪物不訓練單位。
    }

    public function sendScouts(Position $position): void
    {
        // ...
    }

    public function sendWarriors(Position $position): void
    {
        // ...
    }
}

// 使用範例
$orcs = new OrcsAI();
$orcs->turn();

$monsters = new MonstersAI();
$monsters->turn();
```

---

## 適用範圍 (Applicability)

*   **當你只希望客戶端擴展某個特定演算法步驟，而不是整個演算法或其結構時。**
*   **當多個類別的演算法除一些細微不同之外幾乎完全一樣時。**

---

## 如何實現 (How to Implement)

1.  分析目標演算法，看看是否能將其分解為多個步驟。考慮哪些步驟對於所有子類別都是通用的，哪些步驟將始終是獨一無二的。
2.  建立抽象基底類別並宣告範本方法。範本方法應包含演算法的骨架。
3.  為演算法的通用步驟提供預設實作。
4.  為演算法中獨特（抽象）的步驟宣告抽象方法。
5.  考慮在演算法的關鍵位置添加鉤子。
6.  為每種演算法變體建立具體子類別。它們必須實作所有的抽象步驟，也可以重寫一些選配步驟。

---

## 優缺點 (Pros and Cons)

| 優點 | 缺點 |
| :--- | :--- |
| ✓ 你可以只重寫大演算法中的特定部分，從而減少演算法其他部分修改所帶來的影響。 | ✗ 部分客戶端可能會受到範本方法框架的限制。 |
| ✓ 你可以將重複的程式碼提取到超類別中。 | ✗ 透過子類別實作演算法可能會違反里氏替換原則。 |
| | ✗ 範本方法中的步驟越多，其維護工作就越困難。 |

---

## 與其他模式的關係 (Relations with Other Patterns)

*   **工廠方法 (Factory Method)** 是範本方法模式的一個特殊形式。同時，工廠方法可以作為大型範本方法中的一個步驟。
*   **範本方法**基於繼承機制：它讓你在子類別中擴展演算法的部分內容。**策略模式 (Strategy)** 基於組合機制：你可以透過提供不同的策略來改變物件的部分行為。

---

## 程式碼範例 (Code Examples)

### PHP 範例

#### 概念範例

```php
<?php

namespace RefactoringGuru\TemplateMethod\Conceptual;

/**
 * 抽象類別 (Abstract Class) 定義了一個範本方法，該方法包含演算法的骨架，
 * 該演算法由對（通常是）抽象原語操作的呼叫組成。
 */
abstract class AbstractClass
{
    /**
     * 範本方法定義了演算法的骨架。
     */
    final public function templateMethod(): void
    {
        $this->baseOperation1();
        $this->requiredOperations1();
        $this->baseOperation2();
        $this->hook1();
        $this->requiredOperation2();
        $this->baseOperation3();
        $this->hook2();
    }

    /**
     * 這些操作已經有了實作。
     */
    protected function baseOperation1(): void
    {
        echo "AbstractClass 說：我正在完成大部分的工作。\n";
    }

    protected function baseOperation2(): void
    {
        echo "AbstractClass 說：但我允許子類別重寫某些步驟。\n";
    }

    protected function baseOperation3(): void
    {
        echo "AbstractClass 說：無論如何，我都在做大部分的工作。\n";
    }

    /**
     * 這些操作必須由子類別實作。
     */
    abstract protected function requiredOperations1(): void;

    abstract protected function requiredOperation2(): void;

    /**
     * 這些是「鉤子」(Hooks)。子類別可以重寫它們，但這不是必須的。
     * 鉤子在演算法的關鍵位置提供了額外的擴展點。
     */
    protected function hook1(): void { }

    protected function hook2(): void { }
}

/**
 * 具體類別 (Concrete Classes) 必須實作抽象類別的所有抽象操作。
 * 它們也可以重寫某些操作，但不能重寫範本方法本身。
 */
class ConcreteClass1 extends AbstractClass
{
    protected function requiredOperations1(): void
    {
        echo "ConcreteClass1 說：實作了 RequiredOperations1。\n";
    }

    protected function requiredOperation2(): void
    {
        echo "ConcreteClass1 說：實作了 RequiredOperation2。\n";
    }
}

/**
 * 通常，具體類別只重寫抽象類別的部分操作。
 */
class ConcreteClass2 extends AbstractClass
{
    protected function requiredOperations1(): void
    {
        echo "ConcreteClass2 說：實作了 RequiredOperations1。\n";
    }

    protected function requiredOperation2(): void
    {
        echo "ConcreteClass2 說：實作了 RequiredOperation2。\n";
    }

    protected function hook1(): void
    {
        echo "ConcreteClass2 說：重寫了 Hook1。\n";
    }
}

/**
 * 用戶端程式碼呼叫範本方法來執行演算法。用戶端不需要知道
 * 它所使用的物件具體是什麼類別，只要它符合抽象類別的介面即可。
 */
function clientCode(AbstractClass $class)
{
    // ...
    $class->templateMethod();
    // ...
}

echo "Client: 相同的用戶端程式碼可以與不同的子類別一起工作：\n";
clientCode(new ConcreteClass1());
echo "\n";

echo "Client: 相同的用戶端程式碼可以與不同的子類別一起工作：\n";
clientCode(new ConcreteClass2());
```

#### Output.txt: 執行結果

```text
Client: 相同的用戶端程式碼可以與不同的子類別一起工作：
AbstractClass 說：我正在完成大部分的工作。
ConcreteClass1 說：實作了 RequiredOperations1。
AbstractClass 說：但我允許子類別重寫某些步驟。
ConcreteClass1 說：實作了 RequiredOperation2。
AbstractClass 說：無論如何，我都在做大部分的工作。

Client: 相同的用戶端程式碼可以與不同的子類別一起工作：
AbstractClass 說：我正在完成大部分的工作。
ConcreteClass2 說：實作了 RequiredOperations1。
AbstractClass 說：但我允許子類別重寫某些步驟。
ConcreteClass2 說：重寫了 Hook1。
ConcreteClass2 說：實作了 RequiredOperation2。
AbstractClass 說：無論如何，我都在做大部分的工作。
```

#### 實戰範例

此範例展示了如何使用範本方法模式來建立一個社群網路分析框架，該框架定義了分析數據的通用步驟（抓取、過濾、報告），並由子類別實作特定平台的行為。

```php
<?php

namespace RefactoringGuru\TemplateMethod\RealWorld;

/**
 * 抽象類別：社群網路。
 */
abstract class SocialNetwork
{
    private $username;
    private $password;

    public function __construct(string $username, string $password)
    {
        $this->username = $username;
        $this->password = $password;
    }

    /**
     * 範本方法。
     */
    public function post(string $message): void
    {
        if ($this->logIn($this->username, $this->password)) {
            $this->sendData($message);
            $this->logOut();
        }
    }

    abstract public function logIn(string $userName, string $password): bool;
    abstract public function sendData(string $message): void;
    abstract public function logOut(): void;
}

/**
 * 具體類別：Facebook。
 */
class Facebook extends SocialNetwork
{
    public function logIn(string $userName, string $password): bool { echo "已登入 Facebook 用戶：$userName\n"; return true; }
    public function sendData(string $message): void { echo "Facebook 已發佈訊息：$message\n"; }
    public function logOut(): void { echo "已登出 Facebook。\n"; }
}

/**
 * 具體類別：Twitter。
 */
class Twitter extends SocialNetwork
{
    public function logIn(string $userName, string $password): bool { echo "已登入 Twitter 用戶：$userName\n"; return true; }
    public function sendData(string $message): void { echo "Twitter 已發佈訊息：$message\n"; }
    public function logOut(): void { echo "已登出 Twitter。\n"; }
}

/**
 * 測試。
 */
echo "測試 Facebook 發佈：\n";
$fb = new Facebook("user1", "pass1");
$fb->post("大家好！");

echo "\n測試 Twitter 發佈：\n";
$tw = new Twitter("user2", "pass2");
$tw->post("Hello Twitter!");
```

#### Output.txt: 執行結果

```text
測試 Facebook 發佈：
已登入 Facebook 用戶：user1
Facebook 已發佈訊息：大家好！
已登出 Facebook。

測試 Twitter 發佈：
已登入 Twitter 用戶：user2
Twitter 已發佈訊息：Hello Twitter!
已登出 Twitter。
```

### Python 範例

#### 概念範例

```python
from abc import ABC, abstractmethod


class AbstractClass(ABC):
    """
    抽象類別 (Abstract Class)。
    """

    def template_method(self) -> None:
        """
        範本方法定義了演算法的骨架。
        """

        self.base_operation1()
        self.required_operations1()
        self.base_operation2()
        self.hook1()
        self.required_operations2()
        self.base_operation3()
        self.hook2()

    def base_operation1(self) -> None:
        print("AbstractClass 說：我正在完成大部分的工作。")

    def base_operation2(self) -> None:
        print("AbstractClass 說：但我允許子類別重寫某些步驟。")

    def base_operation3(self) -> None:
        print("AbstractClass 說：無論如何，我都在做大部分的工作。")

    @abstractmethod
    def required_operations1(self) -> None:
        pass

    @abstractmethod
    def required_operations2(self) -> None:
        pass

    def hook1(self) -> None:
        pass

    def hook2(self) -> None:
        pass


class ConcreteClass1(AbstractClass):
    def required_operations1(self) -> None:
        print("ConcreteClass1 說：實作了 RequiredOperations1。")

    def required_operations2(self) -> None:
        print("ConcreteClass1 說：實作了 RequiredOperations2。")


class ConcreteClass2(AbstractClass):
    def required_operations1(self) -> None:
        print("ConcreteClass2 說：實作了 RequiredOperations1。")

    def required_operations2(self) -> None:
        print("ConcreteClass2 說：實作了 RequiredOperations2。")

    def hook1(self) -> None:
        print("ConcreteClass2 說：重寫了 Hook1。")


def client_code(abstract_class: AbstractClass) -> None:
    abstract_class.template_method()


if __name__ == "__main__":
    print("Client: 相同的用戶端程式碼可以與不同的子類別一起工作：")
    client_code(ConcreteClass1())
    print("")

    print("Client: 相同的用戶端程式碼可以與不同的子類別一起工作：")
    client_code(ConcreteClass2())
```

#### Output.txt: 執行結果

```text
Client: 相同的用戶端程式碼可以與不同的子類別一起工作：
AbstractClass 說：我正在完成大部分的工作。
ConcreteClass1 說：實作了 RequiredOperations1。
AbstractClass 說：但我允許子類別重寫某些步驟。
ConcreteClass1 說：實作了 RequiredOperation2。
AbstractClass 說：無論如何，我都在做大部分的工作。

Client: 相同的用戶端程式碼可以與不同的子類別一起工作：
AbstractClass 說：我正在完成大部分的工作。
ConcreteClass2 說：實作了 RequiredOperations1。
AbstractClass 說：但我允許子類別重寫某些步驟。
ConcreteClass2 說：重寫了 Hook1。
ConcreteClass2 說：實作了 RequiredOperation2。
AbstractClass 說：無論如何，我都在做大部分的工作。
```
