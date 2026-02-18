# Adapter 設計模式

## 1. Intent (意圖)
轉接器模式 (Adapter) 是一種結構型設計模式，它能使介面不相容的物件能夠相互合作。

## 2. Problem (問題)
![adapter-problem](../images/adapter-problem.png)
當兩個物件的介面不相容時，Adapter 模式解決了它們之間無法協同工作的問題。例如，應用程式使用 XML 資料，但新的第三方函式庫卻需要 JSON 資料。直接修改函式庫或現有應用程式碼以匹配介面可能會導致問題，因為可能破壞現有功能或無法存取原始碼。

## 3. 如何實作 (How to Implement)
1. 確定至少有兩個介面不相容的類別：一個您無法更改的服務類別，以及需要使用該服務類別的客戶端類別。
2. 宣告一個客戶端介面，定義客戶端將如何與服務進行通訊。
3. 建立一個 Adapter 類別並使其遵循客戶端介面。
4. 在 Adapter 類別中添加一個欄位，用於儲存服務物件的引用，通常透過建構函式初始化。
5. 在 Adapter 類別中逐一實作客戶端介面的所有方法，將大部分實際工作委派給服務物件，同時處理介面或資料格式的轉換。
6. 確保客戶端透過客戶端介面與 Adapter 互動，這樣可以在不影響客戶端程式碼的情況下更改或擴展 Adapter。

## 4. Structure (物件結構)

```text
+-----------------------+           +-----------------------+
|        Client         |           |        Adapter        |
+-----------------------+           +-----------------------+
|                       |---------->| + request()           |
+-----------+-----------+           +-----------+-----------+
            |                                   |
            |           +-----------------------+-----------+
            |           |                Service            |
            |           +-----------------------+-----------+
            +---------->| + specificRequest()               |
                        +-----------------------------------+
```

**詳細解說：**
1.  **Client (客戶端)**：包含核心商業邏輯。
2.  **Client Interface (客戶端介面)**：描述了其他類別與客戶端程式碼合作時必須遵循的協定。
3.  **Service (服務)**：這是一個功能強大但介面不相容的類別（通常是第三方或舊有系統）。
4.  **Adapter (轉接器)**：一個同時遵循客戶端介面並封裝了服務物件的類別。

## 5. Applicability (適用性)
當您需要使用一個現有類別，但其介面與您現有的程式碼不相容時，請使用 Adapter 模式。它充當您的程式碼與舊有、第三方或介面特殊的類別之間的轉譯器。當您想重複使用多個缺乏共同功能的子類別時，也可以使用此模式，透過將它們包裝在 Adapter 中來動態添加所需功能。

### 使用場景範例 (PHP)

**場景一：整合不同的支付閘道**
假設你的系統原本只支援 PayPal，現在要加入 Stripe。

```php
interface PaymentProcessor { public function pay(float $amount): void; }
class PaypalService { public function makePayment(float $amount) { echo "Paypal: $amount\n"; } }
class StripeApi { public function charge(int $cents) { echo "Stripe: $cents\n"; } }

class StripeAdapter implements PaymentProcessor {
    private $stripe;
    public function __construct(StripeApi $s) { $this->stripe = $s; }
    public function pay(float $amount): void { $this->stripe->charge((int)($amount * 100)); }
}
```

## 6. Pseudocode (範例)

### PHP 範例

```php
<?php

namespace RefactoringGuru\Adapter\Conceptual;

/**
 * The Target defines the domain-specific interface used by the client code.
 *
 * Target 定義了客戶端程式碼使用的特定領域介面。
 */
class Target
{
    public function request(): string
    {
        return "Target: The default target's behavior.";
    }
}

/**
 * The Adaptee contains some useful behavior, but its interface is incompatible
 * with the existing client code. The Adaptee needs some adaptation before the
 * client code can use it.
 *
 * Adaptee 包含一些有用的行為，但其介面與現有的客戶端程式碼不相容。
 * 在客戶端程式碼使用它之前，Adaptee 需要進行一些適配。
 */
class Adaptee
{
    public function specificRequest(): string
    {
        return ".eetpadA eht fo roivaheb laicepS";
    }
}

/**
 * The Adapter makes the Adaptee's interface compatible with the Target's
 * interface.
 *
 * 轉接器使 Adaptee 的介面與 Target 的介面相容。
 */
class Adapter extends Target
{
    private $adaptee;

    public function __construct(Adaptee $adaptee)
    {
        $this->adaptee = $adaptee;
    }

    public function request(): string
    {
        return "Adapter: (TRANSLATED) " . strrev($this->adaptee->specificRequest());
    }
}

/**
 * The client code supports all classes that follow the Target interface.
 *
 * 客戶端程式碼支援所有遵循 Target 介面的類別。
 */
function clientCode(Target $target)
{
    echo $target->request();
}

echo "Client: I can work just fine with the Target objects:\n";
$target = new Target();
clientCode($target);
echo "\n\n";

$adaptee = new Adaptee();
echo "Client: The Adaptee class has a weird interface. See, I don't understand it:\n";
echo "Adaptee: " . $adaptee->specificRequest();
echo "\n\n";

echo "Client: But I can work with it via the Adapter:\n";
$adapter = new Adapter($adaptee);
clientCode($adapter);
```

### Python 範例

```python
class Target:
    """
    The Target defines the domain-specific interface used by the client code.
    
    Target 定義了客戶端程式碼使用的特定領域介面。
    """

    def request(self) -> str:
        return "Target: The default target's behavior."


class Adaptee:
    """
    The Adaptee contains some useful behavior, but its interface is incompatible
    with the existing client code. The Adaptee needs some adaptation before the
    client code can use it.
    
    Adaptee 包含一些有用的行為，但其介面與現有的客戶端程式碼不相容。
    """

    def specific_request(self) -> str:
        return ".eetpadA eht fo roivaheb laicepS"


class Adapter(Target, Adaptee):
    """
    The Adapter makes the Adaptee's interface compatible with the Target's
    interface via multiple inheritance.
    
    轉接器使 Adaptee 的介面與 Target 的介面相容。
    """

    def request(self) -> str:
        return f"Adapter: (TRANSLATED) {self.specific_request()[::-1]}"


def client_code(target: "Target") -> None:
    """
    The client code supports all classes that follow the Target interface.
    
    客戶端程式碼支援所有遵循 Target 介面的類別。
    """

    print(target.request(), end="")


if __name__ == "__main__":
    print("Client: I can work just fine with the Target objects:")
    target = Target()
    client_code(target)
    print("\n")

    adaptee = Adaptee()
    print("Client: The Adaptee class has a weird interface. See, I don't understand it:")
    print(f"Adaptee: {adaptee.specific_request()}")
    print("\n")

    print("Client: But I can work with it via the Adapter:")
    adapter = Adapter()
    client_code(adapter)
```

## 7. Pros and Cons (優點和缺點)

**優點：**
*   單一職責原則：你可以將介面或資料轉換程式碼從主要業務邏輯中分離出來。
*   開閉原則：只要客戶端代碼透過客戶端介面與轉接器合作，你就能在不修改現有代碼的情況下，引入新類型的轉接器。

**缺點：**
*   由於該模式需要引入許多新的介面和類別，程式碼可能會變得比以前更加複雜。有時直接修改服務類別反而更簡單。
