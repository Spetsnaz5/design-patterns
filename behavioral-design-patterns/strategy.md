# Strategy 設計模式

## 1. Intent (意圖)
![strategy](../images/strategy.png)
策略模式 (Strategy) 是一種行為設計模式，它能讓你定義一系列演算法，並將每種演算法分別放入獨立的類別中，使它們的物件能夠相互替換。

## 2. Problem (問題)
![strategy-problem](../images/strategy-problem.png)
當一個類別需要以多種不同方式執行特定行為時，程式碼會變得臃腫且難以維護。每次新增演算法都會使主類別的規模倍增，導致難以修改或新增功能，並增加團隊合作時的合併衝突。

## 3. 如何實作 (How to Implement)
1.  在上下文類別中，識別出容易頻繁變化的演算法，或是一個龐大的條件語句。
2.  宣告一個所有演算法變體共用的策略介面。
3.  將每個演算法提取到各自的類別中，並讓它們實作策略介面。
4.  在上下文類別中，新增一個欄位來儲存策略物件的參考，並提供一個設定器來替換該欄位的值。上下文應僅透過策略介面與策略物件互動。
5.  客戶端必須將上下文與適合的策略關聯起來，以符合其預期的行為。

## 4. Structure (物件結構)

```text
+-----------------------+           +-----------------------+
|        Context        |           | <<interface>> Strategy|
+-----------------------+           +-----------------------+
| - strategy: Strategy  |---------->| + execute(data)       |
+-----------------------+           +-----------+-----------+
| + setStrategy(strat)  |                       ^
| + doSomething()       |                       |
+-----------+-----------+           +-----------+-----------+
                                    |   ConcreteStrategy    |
                                    +-----------------------+
                                    | + execute(data)       |
                                    +-----------------------+
```

**詳細解說：**
1.  **Context (上下文)**：維護指向具體策略的引用，且僅透過策略介面與該物件通訊。
2.  **Strategy (策略介面)**：是所有具體策略的通用介面。它宣告了一個方法，上下文用於執行策略。
3.  **Concrete Strategies (具體策略)**：實作了上下文所使用的演算法的不同變體。
4.  **Client (客戶端)**：建立特定的策略物件並將其傳遞給上下文。

## 5. Applicability (適用性)
當物件內部需要使用演算法的不同變體，並能在執行時切換時，可使用策略模式。它適用於存在大量相似類別，但僅在執行某些行為的方式上有所不同，或當類別包含一個龐大的條件語句來切換相同演算法的不同變體時。

### 使用場景範例 (PHP)

**場景一：不同支付方式**
電商系統支援信用卡、PayPal 等多種支付方式。

```php
interface PaymentStrategy { public function pay(int $amount): void; }
class CreditCardPayment implements PaymentStrategy { public function pay(int $amount): void { echo "Paid $amount using Credit Card.\n"; } }
class PaypalPayment implements PaymentStrategy { public function pay(int $amount): void { echo "Paid $amount using PayPal.\n"; } }

class Checkout {
    private $strategy;
    public function setPaymentStrategy(PaymentStrategy $s) { $this->strategy = $s; }
    public function pay(int $amount) { $this->strategy->pay($amount); }
}
```

## 6. Pseudocode (範例)

### PHP 範例

```php
<?php

namespace RefactoringGuru\Strategy\Conceptual;

/**
 * The Context defines the interface of interest to clients.
 * 
 * 上下文定義了客戶端感興趣的介面。
 */
class Context
{
    private $strategy;

    public function __construct(Strategy $strategy) { $this->strategy = $strategy; }

    public function setStrategy(Strategy $strategy) { $this->strategy = $strategy; }

    public function doSomeBusinessLogic(): void
    {
        echo "Context: Sorting data using the strategy\n";
        $result = $this->strategy->doAlgorithm(["a", "b", "c", "d", "e"]);
        echo implode(",", $result) . "\n";
    }
}

interface Strategy { public function doAlgorithm(array $data): array; }

class ConcreteStrategyA implements Strategy
{
    public function doAlgorithm(array $data): array { sort($data); return $data; }
}

class ConcreteStrategyB implements Strategy
{
    public function doAlgorithm(array $data): array { rsort($data); return $data; }
}

$context = new Context(new ConcreteStrategyA());
$context->doSomeBusinessLogic();
$context->setStrategy(new ConcreteStrategyB());
$context->doSomeBusinessLogic();
```

### Python 範例

```python
from __future__ import annotations
from abc import ABC, abstractmethod
from typing import List


class Context():
    """
    The Context defines the interface of interest to clients.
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
        print("Context: Sorting data using the strategy")
        result = self._strategy.do_algorithm(["a", "b", "c", "d", "e"])
        print(",".join(result))


class Strategy(ABC):
    @abstractmethod
    def do_algorithm(self, data: List):
        pass


class ConcreteStrategyA(Strategy):
    def do_algorithm(self, data: List) -> List:
        return sorted(data)


class ConcreteStrategyB(Strategy):
    def do_algorithm(self, data: List) -> List:
        return reversed(sorted(data))


if __name__ == "__main__":
    context = Context(ConcreteStrategyA())
    context.do_some_business_logic()
    context.strategy = ConcreteStrategyB()
    context.do_some_business_logic()
```

## 7. Pros and Cons (優點和缺點)

**優點：**
*   你可以在執行時切換物件內部的演算法。
*   你可以將演算法的實作細節與使用演算法的程式碼隔離開來。
*   開閉原則：你可以在不修改上下文的情況下引入新的策略。

**缺點：**
*   如果你的演算法極少發生改變，應用該模式可能會顯得過度設計。
*   客戶端必須知曉策略間的不同，以便選取適當的策略。
