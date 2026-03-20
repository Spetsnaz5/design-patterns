# 適配器模式 (Adapter)

![適配器](https://refactoring.guru/images/patterns/content/adapter/adapter-en.png)

## 意圖 (Intent)

**適配器**是一種結構型設計模式，它能使介面不相容的物件能夠相互合作。

---

## 問題 (Problem)

假設你正在開發一款股票市場監測應用程式。應用程式會從多個來源下載 XML 格式的股票數據，然後向使用者顯示精美的圖表。

在某個階段，你決定在應用程式中加入一個第三方智慧分析函式庫。但有一個問題：分析函式庫僅能處理 JSON 格式的數據。

![問題示意圖](https://refactoring.guru/images/patterns/diagrams/adapter/problem-en.png)

你可以修改分析函式庫，使其支援 XML 格式。但這可能會損壞依賴該函式庫的現有程式碼。甚至你可能根本無法存取該函式庫的原始碼，從而無法對其進行修改。

---

## 解決方案 (Solution)

你可以建立一個**適配器**。這是一個特殊的物件，能夠轉換物件的介面，使其能與其他物件進行互動。

適配器封裝了一個物件，以隱藏複雜的轉換過程。被封裝的物件甚至察覺不到適配器的存在。例如，你可以使用一個將所有數據轉換為 JSON 格式的適配器來封裝運行 XML 的物件，以支持分析函式庫。

適配器不僅可以轉換不同格式的數據，還可以協助具有不同介面的物件進行合作。它的運作方式如下：
1. 適配器實現與其中一個現有物件相容的介面。
2. 現有物件可以使用該介面安全地呼叫適配器的方法。
3. 適配器接收到呼叫後，會將請求傳遞給第二個物件，但會以其預期的格式和順序進行轉換。

![解決方案示意圖](https://refactoring.guru/images/patterns/diagrams/adapter/solution-en.png)

有時你甚至可以建立一個雙向適配器，允許呼叫在兩個方向上進行轉換。

---

## 結構 (Structure)

### 物件適配器 (Object Adapter)
這種實作使用了物件組合原則：適配器實作了其中一個物件的介面，並封裝了另一個物件。

![結構圖](https://refactoring.guru/images/patterns/diagrams/adapter/structure-object-adapter.png)

1.  **用戶端 (Client)**：包含應用程式現有業務邏輯的類別。
2.  **用戶端介面 (Client Interface)**：描述了其他類別與用戶端程式碼合作時必須遵循的協定。
3.  **服務 (Service)**：中有一些功能強大但介面不相容的類別（通常是第三方或遺留系統）。
4.  **適配器 (Adapter)**：是一個可以同時與用戶端和服務互動的類別：它實作了用戶端介面，同時封裝了服務物件。適配器接收到透過用戶端介面發出的呼叫後，會將其轉換為對封裝服務物件的相應呼叫。
5.  **用戶端程式碼**：只需透過介面與適配器互動即可，無需與具體的適配器類別耦合。如此一來，你就可以在不修改現有程式碼的情況下，向程式中加入新的適配器。

---

## 虛擬碼 (Pseudocode)

此範例展示了如何使用**適配器**模式讓方釘（SquarePeg）能夠放入圓孔（RoundHole）中。

![適配器模式虛擬碼範例](https://refactoring.guru/images/patterns/diagrams/adapter/example.png)

適配器將方釘的寬度轉換為圓孔所需的圓釘半徑。圓孔僅能接受實作了圓釘介面的物件，而方釘則具有完全不同的介面。透過建立一個適配器來封裝方釘物件，我們可以在不修改原始方釘或圓孔類別的情況下，讓它們協同工作。

```php
<?php

// 假設你有兩個介面相容的類別：RoundHole 和 RoundPeg。
class RoundHole
{
    private float $radius;

    public function __construct(float $radius)
    {
        $this->radius = $radius;
    }

    public function getRadius(): float
    {
        // 回傳圓孔半徑。
        return $this->radius;
    }

    public function fits(RoundPeg $peg): bool
    {
        return $this->getRadius() >= $peg->getRadius();
    }
}

class RoundPeg
{
    private float $radius;

    public function __construct(float $radius)
    {
        $this->radius = $radius;
    }

    public function getRadius(): float
    {
        // 回傳圓釘半徑。
        return $this->radius;
    }
}

// 但有一個不相容的類別：SquarePeg。
class SquarePeg
{
    private float $width;

    public function __construct(float $width)
    {
        $this->width = $width;
    }

    public function getWidth(): float
    {
        // 回傳方釘寬度。
        return $this->width;
    }
}

// 適配器類別讓你可以將方釘放入圓孔中。
// 它繼承 RoundPeg 類別，讓適配器物件能作為圓釘使用。
class SquarePegAdapter extends RoundPeg
{
    // 實際上，適配器內含一個 SquarePeg 類別的實例。
    private SquarePeg $peg;

    public function __construct(SquarePeg $peg)
    {
        $this->peg = $peg;
    }

    public function getRadius(): float
    {
        // 適配器偽裝成一個圓釘，
        // 其半徑能夠容納被包裝的方釘。
        return $this->peg->getWidth() * sqrt(2) / 2;
    }
}

// 客戶端程式碼。
$hole = new RoundHole(5);
$rpeg = new RoundPeg(5);
$hole->fits($rpeg); // true

$smallSqpeg = new SquarePeg(5);
$largeSqpeg = new SquarePeg(10);
// $hole->fits($smallSqpeg); // 無法編譯（類型不相容）

$smallSqpegAdapter = new SquarePegAdapter($smallSqpeg);
$largeSqpegAdapter = new SquarePegAdapter($largeSqpeg);
$hole->fits($smallSqpegAdapter); // true
$hole->fits($largeSqpegAdapter); // false
```

---

## 適用範圍 (Applicability)

*   **當你希望使用某個"現有類別"，但其介面與你的程式碼不相容時。**
    適配器模式讓你建立一個中間層類別，作為程式碼與遺留類別、第三方類別或任何具有奇怪介面類別之間的轉換器。
*   **當你想要復用幾個現有的子類別，但這些子類別缺乏某些共同的功能，且你無法在超類別中添加這些功能時。**
    你可以將缺少的功能放入適配器類別中，並將其與子類別組合在一起。這與**裝飾模式 (Decorator)** 非常相似。

---

## 如何實現 (How to Implement)

1.  確保至少有兩個介面不相容的類別。
2.  宣告用戶端介面，描述用戶端如何與服務互動。
3.  建立適配器類別並實作用戶端介面。
4.  在適配器類別中添加一個成員變數用於保存服務物件。通常透過構造函數進行初始化。
5.  在適配器類別中實作用戶端介面的所有方法。適配器應將實際工作委派給服務物件，並負責處理介面或數據格式的轉換。
6.  用戶端必須透過用戶端介面使用適配器。

---

## 優缺點 (Pros and Cons)

| 優點 | 缺點 |
| :--- | :--- |
| ✓ **單一職責原則**。你可以將介面或數據轉換程式碼從應用程式的業務邏輯中分離。 | ✗ 由於需要引入一系列新的介面和類別，程式碼整體的複雜度會增加。 |
| ✓ **開閉原則**。只要用戶端程式碼透過介面與適配器互動，你就能在不修改現有程式碼的情況下，向應用程式中加入新的適配器。 | |

---

## 與其他模式的關係 (Relations with Other Patterns)

*   **適配器**可以為"現有物件"提供不同的介面，**裝飾模式 (Decorator)** 則能為物件提供加強的介面。此外，裝飾模式支援遞迴組合，適配器則不能。
*   **適配器**能為被封裝物件提供不同的介面，**代理模式 (Proxy)** 能為物件提供相同的介面，**裝飾**則能為物件提供加強的介面。
*   **外觀模式 (Facade)** 為現有物件定義了一個新的介面，**適配器**則試圖運用現有的介面。適配器通常只封裝一個物件，外觀通常用於整個子系統。
*   **橋接模式 (Bridge)**、**狀態模式 (State)**、**策略模式 (Strategy)**（在某種程度上還包括**適配器**）模式的結構非常相似。最後，它們都是基於組合模式的。但是，它們在解決不同的問題。

---

## 程式碼範例 (Code Examples)

### PHP 範例

#### 概念範例

```php
<?php

namespace RefactoringGuru\Adapter\Conceptual;

/**
 * 目標 (Target) 定義了用戶端程式碼使用的特定領域介面。
 */
class Target
{
    public function request(): string
    {
        return "Target: 預設的目標行為。";
    }
}

/**
 * 受配者 (Adaptee) 包含一些有用的行為，但其介面與現有的用戶端程式碼不相容。
 * 受配者在用戶端程式碼使用它之前需要進行一些適配。
 */
class Adaptee
{
    public function specificRequest(): string
    {
        return ".eetpadA eht fo roivaheb laicepS";
    }
}

/**
 * 轉接器 (Adapter) 使受配者的介面與目標的介面相容。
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
        return "Adapter: (翻譯後) " . strrev($this->adaptee->specificRequest());
    }
}

/**
 * 用戶端程式碼支援所有遵循 Target 介面的類別。
 */
function clientCode(Target $target)
{
    echo $target->request();
}

echo "Client: 我可以與 Target 物件正常工作：\n";
$target = new Target();
clientCode($target);
echo "\n\n";

$adaptee = new Adaptee();
echo "Client: Adaptee 類別的介面很奇怪。你看，我不理解它：\n";
echo "Adaptee: " . $adaptee->specificRequest();
echo "\n\n";

echo "Client: 但我可以透過 Adapter 與它協作：\n";
$adapter = new Adapter($adaptee);
clientCode($adapter);
echo "\n";
```

#### Output.txt: 執行結果

```text
Client: 我可以與 Target 物件正常工作：
Target: 預設的目標行為。

Client: Adaptee 類別的介面很奇怪。你看，我不理解它：
Adaptee: .eetpadA eht fo roivaheb laicepS

Client: 但我可以透過 Adapter 與它協作：
Adapter: (翻譯後) Special behavior of the Adaptee.
```

#### 實戰範例

此範例展示了如何使用轉接器模式，讓原本只支援 Email 通知的系統，能夠無縫整合並發送 Slack 訊息。

```php
<?php

namespace RefactoringGuru\Adapter\RealWorld;

/**
 * 目標介面：通知。
 */
interface Notification
{
    public function send(string $title, string $message);
}

/**
 * 具體類別：Email 通知。
 */
class EmailNotification implements Notification
{
    private $adminEmail;

    public function __construct(string $adminEmail)
    {
        $this->adminEmail = $adminEmail;
    }

    public function send(string $title, string $message): void
    {
        echo "發送 Email 至 {$this->adminEmail}：$title - $message\n";
    }
}

/**
 * 受配者：Slack 服務。
 */
class SlackApi
{
    private $login;
    private $apiKey;

    public function __construct(string $login, string $apiKey)
    {
        $this->login = $login;
        $this->apiKey = $apiKey;
    }

    public function logIn(): void
    {
        echo "已登入 Slack 帳號：$this->login\n";
    }

    public function sendMessage(string $chatId, string $message): void
    {
        echo "發送訊息至 Slack 頻道 {$chatId}：$message\n";
    }
}

/**
 * 轉接器：讓 Slack 介面符合 Notification 介面。
 */
class SlackNotification implements Notification
{
    private $slack;
    private $chatId;

    public function __construct(SlackApi $slack, string $chatId)
    {
        $this->slack = $slack;
        $this->chatId = $chatId;
    }

    public function send(string $title, string $message): void
    {
        $slackMessage = "#" . $title . "# " . strip_tags($message);
        $this->slack->logIn();
        $this->slack->sendMessage($this->chatId, $slackMessage);
    }
}

/**
 * 測試。
 */
function clientCode(Notification $notification)
{
    echo $notification->send("系統警報", "您的伺服器 CPU 使用率過高！");
}

echo "使用 Email 通知：\n";
$email = new EmailNotification("admin@example.com");
clientCode($email);

echo "\n使用 Slack 通知：\n";
$slackApi = new SlackApi("example.com", "XXXXXX");
$notification = new SlackNotification($slackApi, "dev-alerts");
clientCode($notification);
```

#### Output.txt: 執行結果

```text
使用 Email 通知：
發送 Email 至 admin@example.com：系統警報 - 您的伺服器 CPU 使用率過高！

使用 Slack 通知：
已登入 Slack 帳號：example.com
發送訊息至 Slack 頻道 dev-alerts：#系統警報# 您的伺服器 CPU 使用率過高！
```

### Python 範例

#### 概念範例

```python
class Target:
    """
    目標 (Target) 定義了用戶端程式碼使用的特定領域介面。
    """

    def request(self) -> str:
        return "Target: 預設的目標行為。"


class Adaptee:
    """
    受配者 (Adaptee) 包含一些有用的行為，但其介面與現有的用戶端程式碼不相容。
    """

    def specific_request(self) -> str:
        return ".eetpadA eht fo roivaheb laicepS"


class Adapter(Target, Adaptee):
    """
    轉接器 (Adapter) 透過多重繼承使受配者的介面與目標的介面相容。
    """

    def request(self) -> str:
        return f"Adapter: (翻譯後) {self.specific_request()[::-1]}"


def client_code(target: "Target") -> None:
    """
    用戶端程式碼支援所有遵循 Target 介面的類別。
    """

    print(target.request(), end="")


if __name__ == "__main__":
    print("Client: 我可以與 Target 物件正常工作：")
    target = Target()
    client_code(target)
    print("\n")

    adaptee = Adaptee()
    print("Client: Adaptee 類別的介面很奇怪。你看，我不理解它：")
    print(f"Adaptee: {adaptee.specific_request()}")
    print("\n")

    print("Client: 但我可以透過 Adapter 與它協作：")
    adapter = Adapter()
    client_code(adapter)
```

#### Output.txt: 執行結果

```text
Client: 我可以與 Target 物件正常工作：
Target: 預設的目標行為。

Client: Adaptee 類別的介面很奇怪。你看，我不理解它：
Adaptee: .eetpadA eht fo roivaheb laicepS

Client: 但我可以透過 Adapter 與它協作：
Adapter: (翻譯後) Special behavior of the Adaptee.
```
