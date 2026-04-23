# 策略模式 (Strategy)

![策略模式](https://refactoring.guru/images/patterns/content/strategy/strategy-2x.png)

## 意圖 (Intent)

**策略**是一種行為設計模式，它能讓你定義一系列演算法，並將每種演算法分別封裝在獨立的類別中，以使它們可以相互替換。

---

## 問題 (Problem)

假設你正在開發一款導航應用程式。最初版本僅支援路線規劃功能，讓使用者能快速找到開車前往目的地的最快路徑。

但隨著時間的推移，你計畫在應用程式中加入「步行」、「騎車」和「搭乘大眾運輸」等導航選項。

每次新增一種路徑規劃演算法，導航類別的體積就會增加一倍。最終，該類別將變得非常臃腫且難以維護。而且，在開發過程中，對某個演算法的修改可能會影響到其他不相關的演算法。

![問題示意圖](https://refactoring.guru/images/patterns/content/strategy/strategy-comic-1-en-1.5x.png?id=b952bc8d43f5e4e0db81b8e3c62dc205)

---

## 解決方案 (Solution)

策略模式建議將完成某項特定任務的所有不同演算法抽取到各自的類別中，這些類別被稱為**策略 (Strategy)**。

原始類別（稱為**上下文 Context**）不再直接實作演算法，而是儲存一個指向策略物件的引用。上下文不負責選擇演算法，而是由用戶端將所需的策略物件傳遞給它。

如此一來，上下文類別就變得與具體演算法無關。它僅透過通用介面與策略物件進行互動。這讓你可以隨時新增或修改演算法，而無需修改上下文。

---

## 結構 (Structure)

![結構圖](https://refactoring.guru/images/patterns/diagrams/strategy/structure.png)

1.  **上下文 (Context)**：儲存指向具體策略物件的引用，並透過策略介面與之通訊。
2.  **策略 (Strategy)**：介面宣告了所有具體策略都必須實作的演算法方法。
3.  **具體策略 (Concrete Strategies)**：實作演算法的不同變體。
4.  **用戶端 (Client)**：建立特定的策略物件並將其傳遞給上下文。

---

## 虛擬碼 (Pseudocode)

在本範例中，**策略**模式用於導航應用程式中，讓使用者能在不同的路線規劃方式之間切換。

![策略模式虛擬碼範例](https://refactoring.guru/images/patterns/diagrams/strategy/example.png)

導航器（上下文）不直接實作任何路線規劃演算法。相反，它持有一個策略物件的引用，並將實際的路線計算委派給它。這讓你可以在執行時動態切換策略（例如從開車路線切換為步行路線），而無需修改導航器本身的程式碼。

```php
<?php

// 策略介面宣告所有支援版本演算法的通用操作。
// 上下文使用此介面呼叫由具體策略定義的演算法。
interface Strategy
{
    public function execute(int $a, int $b): int;
}

// 具體策略在遵循策略基礎介面的同時實作演算法。
// 介面使它們在上下文中可相互替換。
class ConcreteStrategyAdd implements Strategy
{
    public function execute(int $a, int $b): int
    {
        return $a + $b;
    }
}

class ConcreteStrategySubtract implements Strategy
{
    public function execute(int $a, int $b): int
    {
        return $a - $b;
    }
}

class ConcreteStrategyMultiply implements Strategy
{
    public function execute(int $a, int $b): int
    {
        return $a * $b;
    }
}

// 上下文定義客戶端感興趣的介面。
class Context
{
    // 上下文持有一個指向某個策略物件的引用。
    // 上下文不知道策略的具體類別。
    // 它應該透過策略介面與所有策略互動。
    private Strategy $strategy;

    // 通常，上下文透過建構函數接受策略，
    // 並提供一個設定器以便在執行時切換策略。
    public function setStrategy(Strategy $strategy): void
    {
        $this->strategy = $strategy;
    }

    // 上下文將部分工作委派給策略物件，
    // 而不是自行實作演算法的多個版本。
    public function executeStrategy(int $a, int $b): int
    {
        return $this->strategy->execute($a, $b);
    }
}

// 客戶端程式碼選擇一個具體策略並將其傳遞給上下文。
// 客戶端應了解各策略之間的差異，以便做出正確的選擇。
class ExampleApplication
{
    public function main(): void
    {
        $context = new Context();

        // 讀取第一個數字。
        // 讀取最後一個數字。
        // 從使用者輸入讀取所需的操作。

        if ($action === "addition") {
            $context->setStrategy(new ConcreteStrategyAdd());
        }

        if ($action === "subtraction") {
            $context->setStrategy(new ConcreteStrategySubtract());
        }

        if ($action === "multiplication") {
            $context->setStrategy(new ConcreteStrategyMultiply());
        }

        $result = $context->executeStrategy($firstNumber, $secondNumber);

        // 列印結果。
    }
}

// 使用範例
$app = new ExampleApplication();
$app->main();
```

---

## 適用範圍 (Applicability)

*   **當你想在一個物件內部使用多種演算法變體，並想在執行時切換演算法時。**
*   **當你有許多僅在執行某些行為時略有不同的相似類別時。**
*   **如果演算法中包含不應讓用戶端知道的敏感數據或實作細節。**
*   **當類別中包含大量條件語句用於在多個演算法變體之間進行切換時。**

---

## 如何實現 (How to Implement)

1.  在上下文類別中找到經常發生變更的演算法（或者在運行時選擇演算法的條件語句）。
2.  宣告該演算法所有變體通用的策略介面。
3.  將演算法逐一抽取到各自的具體策略類別中。
4.  在上下文類別中，添加一個成員變數用於儲存策略物件的引用。提供一個設定器來更改該變數。上下文應僅透過策略介面與策略物件互動。
5.  客戶端必須將策略物件與上下文關聯，以使其能以預期的方式執行任務。

---

## 優缺點 (Pros and Cons)

| 優點 | 缺點 |
| :--- | :--- |
| ✓ 可以在執行時切換演算法。 | ✗ 如果演算法極少發生改變，那麼應用該模式可能會顯得過度設計。 |
| ✓ **開閉原則**。無需修改上下文即可引入新策略。 | ✗ 用戶端必須了解不同策略之間的區別，才能選擇合適的策略。 |
| ✓ 可以將演算法的實作細節與使用演算法的程式碼隔離。 | ✗ 現代程式語言（如 PHP）支援函數指標或匿名函數，這通常能以更簡單的方式實作策略模式。 |

---

## 與其他模式的關係 (Relations with Other Patterns)

*   **橋接模式 (Bridge)**、**狀態模式 (State)**、**策略**（在某種程度上還包括**適配器 (Adapter)**）模式的結構非常相似。但是，它們在解決不同的問題。
*   **策略**與**命令模式 (Command)** 看起来很像，但它們的意圖不同。你可以使用命令將任何操作轉換為物件，而策略則通常用於描述完成某件事的不同演算法。
*   **裝飾模式 (Decorator)** 可讓你更改物件的外表，**策略**則可讓你更改物件的本質。
*   **範本方法模式 (Template Method)** 基於繼承機制：它讓你在子類別中擴展演算法的部分內容。**策略**基於組合機制：你可以透過提供不同的策略來改變物件的部分行為。

---

## 程式碼範例 (Code Examples)

### PHP 範例

#### 概念範例

```php
<?php

namespace RefactoringGuru\Strategy\Conceptual;

/**
 * 上下文 (Context) 定義了客戶端感興趣的介面。
 */
class Context
{
    private $strategy;

    public function __construct(Strategy $strategy)
    {
        $this->strategy = $strategy;
    }

    public function setStrategy(Strategy $strategy)
    {
        $this->strategy = $strategy;
    }

    public function doSomeBusinessLogic(): void
    {
        echo "Context: 使用策略對數據進行排序（不確定具體是如何實現的）\n";
        $result = $this->strategy->doAlgorithm(["a", "b", "c", "d", "e"]);
        echo implode(",", $result) . "\n";
    }
}

/**
 * 策略 (Strategy) 介面。
 */
interface Strategy
{
    public function doAlgorithm(array $data): array;
}

/**
 * 具體策略 (Concrete Strategies)。
 */
class ConcreteStrategyA implements Strategy
{
    public function doAlgorithm(array $data): array
    {
        sort($data);

        return $data;
    }
}

class ConcreteStrategyB implements Strategy
{
    public function doAlgorithm(array $data): array
    {
        rsort($data);

        return $data;
    }
}

/**
 * 用戶端程式碼。
 */
$context = new Context(new ConcreteStrategyA());
echo "Client: 策略被設定為正常排序。\n";
$context->doSomeBusinessLogic();

echo "\n";

echo "Client: 策略被設定為反向排序。\n";
$context->setStrategy(new ConcreteStrategyB());
$context->doSomeBusinessLogic();
```

#### Output.txt: 執行結果

```text
Client: 策略被設定為正常排序。
Context: 使用策略對數據進行排序（不確定具體是如何實現的）
a,b,c,d,e

Client: 策略被設定為反向排序。
Context: 使用策略對數據進行排序（不確定具體是如何實現的）
e,d,c,b,a
```

#### 實戰範例

此範例展示了如何使用策略模式來實作多種支付方式（信用卡、PayPal、虛擬貨幣），讓購物車在不修改核心程式碼的情況下支援新的支付手段。

```php
<?php

namespace RefactoringGuru\Strategy\RealWorld;

/**
 * 策略介面：支付方式。
 */
interface PaymentStrategy
{
    public function pay(int $amount): void;
}

/**
 * 具體策略：信用卡支付。
 */
class CreditCardPayment implements PaymentStrategy
{
    public function pay(int $amount): void 
    { 
        echo "已使用信用卡支付了 $amount 元。\n"; 
    }
}

/**
 * 具體策略：PayPal 支付。
 */
class PayPalPayment implements PaymentStrategy
{
    public function pay(int $amount): void 
    { 
        echo "已使用 PayPal 支付了 $amount 元。\n"; 
    }
}

/**
 * 上下文：購物車。
 */
class ShoppingCart
{
    private $strategy;

    public function setPaymentStrategy(PaymentStrategy $s) 
    { 
        $this->strategy = $s; 
    }
    
    public function checkout(int $amount) 
    { 
        $this->strategy->pay($amount); 
    }
}

/**
 * 測試。
 */
$cart = new ShoppingCart();

echo "選擇信用卡支付：\n";
$cart->setPaymentStrategy(new CreditCardPayment());
$cart->checkout(1000);

echo "\n選擇 PayPal 支付：\n";
$cart->setPaymentStrategy(new PayPalPayment());
$cart->checkout(500);
```

#### Output.txt: 執行結果

```text
選擇信用卡支付：
已使用信用卡支付了 1000 元。

選擇 PayPal 支付：
已使用 PayPal 支付了 500 元。
```

### Python 範例

#### 概念範例

```python
from __future__ import annotations
from abc import ABC, abstractmethod
from typing import List


class Context():
    """
    上下文 (Context) 類別。
    """

    def __init__(self, strategy: Strategy) -> None:
        self._strategy = strategy

    @property
    def strategy(self) -> Strategy:
        return self._strategy

    @strategy.setter
    def strategy(self, strategy: Strategy) -> None:
        self._strategy = strategy

    def do_some_business_logic(self) -> None:
        print("Context: 使用策略對數據進行排序（不確定具體是如何實現的）")
        result = self._strategy.do_algorithm(["a", "b", "c", "d", "e"])
        print(",".join(result))


class Strategy(ABC):
    """
    策略 (Strategy) 介面。
    """

    @abstractmethod
    def do_algorithm(self, data: List):
        pass


class ConcreteStrategyA(Strategy):
    def do_algorithm(self, data: List) -> List:
        return sorted(data)


class ConcreteStrategyB(Strategy):
    def do_algorithm(self, data: List) -> List:
        return sorted(data, reverse=True)


if __name__ == "__main__":
    context = Context(ConcreteStrategyA())
    print("Client: 策略被設定為正常排序。")
    context.do_some_business_logic()
    print()

    print("Client: 策略被設定為反向排序。")
    context.strategy = ConcreteStrategyB()
    context.do_some_business_logic()
```

#### Output.txt: 執行結果

```text
Client: 策略被設定為正常排序。
Context: 使用策略對數據進行排序（不確定具體是如何實現的）
a,b,c,d,e

Client: 策略被設定為反向排序。
Context: 使用策略對數據進行排序（不確定具體是如何實現的）
e,d,c,b,a
```
