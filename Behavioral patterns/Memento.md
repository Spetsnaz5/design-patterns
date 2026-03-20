# 備忘錄模式 (Memento)

![備忘錄模式](https://refactoring.guru/images/patterns/content/memento/memento-en.png)

## 意圖 (Intent)

**備忘錄**是一種行為設計模式，允許在不暴露物件實作細節的情況下保存和恢復物件之前的狀態。

---

## 問題 (Problem)

假設你正在開發一款文字編輯器。除了基本的編輯功能外，你還想實作「撤銷 (Undo)」功能。

在執行任何操作之前，你計畫擷取編輯器的所有狀態並將其儲存在歷史記錄中。但是，編輯器的狀態（如文字內容、游標位置、滾動條位置等）通常包含許多私有欄位。如果你讓其他物件直接存取這些欄位，就會破壞編輯器的封裝性。

而且，如果以後你修改了編輯器的內部結構，你還必須修改所有負責儲存備份的類別。

![問題示意圖](https://refactoring.guru/images/patterns/diagrams/memento/example.png)

---

## 解決方案 (Solution)

備忘錄模式將建立狀態快照的權力委派給狀態的所有者，即**原發器 (Originator)**。

原發器類別建立一個名為**備忘錄**的受限制物件。備忘錄物件儲存了原發器的狀態快照。除了建立它的原發器外，其他物件都不能存取備忘錄的內部數據。

**負責人 (Caretaker)**（如歷史記錄物件）負責儲存備忘錄，但它永遠不會修改備忘錄，也無法看到其中的數據。當需要撤銷操作時，負責人將備忘錄傳回給原發器，由原發器自行恢復狀態。

---

## 結構 (Structure)

![結構圖](https://refactoring.guru/images/patterns/diagrams/memento/example.png)

1.  **原發器 (Originator)**：可以產生自身狀態的快照，也可以從快照中恢復狀態。
2.  **備忘錄 (Memento)**：是儲存原發器狀態的唯讀物件。
3.  **負責人 (Caretaker)**：知道「何時」以及「為何」需要捕捉原發器的狀態，以及何時需要恢復狀態。負責人透過儲存備忘錄棧來追蹤原發器的歷史記錄。
4.  在此實作中，備忘錄類別通常嵌套在原發器內部。這讓原發器能存取備忘錄的欄位，即使這些欄位宣告為私有。

---

## 虛擬碼 (Pseudocode)

本範例結合使用**命令**模式與**備忘錄**模式，來實作一個複雜的文字編輯器「撤銷」功能。

![備忘錄模式虛擬碼範例](https://refactoring.guru/images/patterns/diagrams/memento/example.png)

命令物件在執行操作之前（如「剪下」），會呼叫編輯器（原發器）的建立快照方法。這會產生一個備忘錄物件，內含編輯器當前的狀態。命令將此備忘錄儲存在歷史記錄中。當需要「撤銷」時，負責人（歷史記錄）將最後一個備忘錄傳回給編輯器，使其恢復先前的狀態。

```php
<?php

// 原發器持有一些可能隨時間變化的重要資料。
// 它還定義了一個將狀態儲存到備忘錄的方法，
// 以及另一個從備忘錄恢復狀態的方法。
class Editor
{
    private string $text = "";
    private int $curX = 0;
    private int $curY = 0;
    private int $selectionWidth = 0;

    public function setText(string $text): void
    {
        $this->text = $text;
    }

    public function setCursor(int $x, int $y): void
    {
        $this->curX = $x;
        $this->curY = $y;
    }

    public function setSelectionWidth(int $width): void
    {
        $this->selectionWidth = $width;
    }

    // 將當前狀態儲存到備忘錄中。
    public function createSnapshot(): Snapshot
    {
        // 備忘錄是不可變物件，因此原發器
        // 透過構造函數參數將狀態傳遞給備忘錄。
        return new Snapshot(
            $this,
            $this->text,
            $this->curX,
            $this->curY,
            $this->selectionWidth
        );
    }
}

// 備忘錄類別儲存編輯器過去的狀態。
class Snapshot
{
    private Editor $editor;
    private string $text;
    private int $curX;
    private int $curY;
    private int $selectionWidth;

    public function __construct(
        Editor $editor,
        string $text,
        int $curX,
        int $curY,
        int $selectionWidth
    ) {
        $this->editor = $editor;
        $this->text = $text;
        $this->curX = $curX;
        $this->curY = $curY;
        $this->selectionWidth = $selectionWidth;
    }

    // 在某個時刻，可以使用備忘錄物件恢復編輯器的先前狀態。
    public function restore(): void
    {
        $this->editor->setText($this->text);
        $this->editor->setCursor($this->curX, $this->curY);
        $this->editor->setSelectionWidth($this->selectionWidth);
    }
}

// 命令物件可以充當負責人。在這種情況下，
// 命令在改變原發器狀態之前先取得備忘錄。
// 當請求撤銷時，它從備忘錄恢復原發器的狀態。
class Command
{
    private ?Snapshot $backup = null;

    public function makeBackup(): void
    {
        $this->backup = $this->editor->createSnapshot();
    }

    public function undo(): void
    {
        if ($this->backup !== null) {
            $this->backup->restore();
        }
    }

    // ...
}

// 使用範例
$editor = new Editor();
$editor->setText("Hello World");
$command = new Command();
$command->makeBackup();
$editor->setText("Changed text");
$command->undo();
```

---

## 適用範圍 (Applicability)

*   **當你需要建立物件狀態快照以便恢復之前狀態時（例如「撤銷」）。**
*   **當直接存取物件的欄位會破壞其封裝性時。**

---

## 如何實現 (How to Implement)

1.  確定哪個類別將充當**原發器**。
2.  建立備忘錄類別。宣告與原發器中儲存狀態的欄位對應的一組欄位。
3.  使備忘錄類別不可變。備忘錄應僅透過構造函數接受一次數據。
4.  在原發器類別中添加一個建立備忘錄的方法。
5.  在原發器類別中添加一個從備忘錄中恢復狀態的方法。
6.  負責人應知道何時請求原發器建立備忘錄、如何儲存它以及何時恢復。

---

## 優缺點 (Pros and Cons)

| 優點 | 缺點 |
| :--- | :--- |
| ✓ 可以在不破壞物件封裝性的情況下建立快照。 | ✗ 如果用戶端過於頻繁地建立備忘錄，程式將消耗大量記憶體。 |
| ✓ 可以簡化原發器的代碼，讓其無需管理備份歷史。 | ✗ 負責人必須追蹤原發器的生命週期，才能銷毀棄用的備忘錄。 |
| | ✗ 在大多數動態語言（如 PHP）中，無法保證備忘錄中的狀態不被修改。 |

---

## 與其他模式的關係 (Relations with Other Patterns)

*   你可以將**命令模式 (Command)** 與**備忘錄**結合使用。命令負責執行操作，而備忘錄則負責儲存該操作之前的狀態快照。
*   你可以將**疊代器 (Iterator)** 與**備忘錄**結合使用，以擷取當前遍歷狀態，並在需要時進行回退。
*   有時**原型模式 (Prototype)** 可以作為備忘錄的簡化替代方案。

---

## 程式碼範例 (Code Examples)

### PHP 範例

#### 概念範例

```php
<?php

namespace RefactoringGuru\Memento\Conceptual;

/**
 * 原發器 (Originator) 持有一些重要的狀態，這些狀態可能會隨時間改變。
 * 它還定義了一個方法，用於在備忘錄中保存狀態，以及另一個方法用於恢復狀態。
 */
class Originator
{
    /**
     * @var string 為簡便起見，原發器的狀態儲存在單個變數中。
     */
    private $state;

    public function __construct(string $state)
    {
        $this->state = $state;
        echo "Originator: 我的初始狀態是：{$this->state}\n";
    }

    /**
     * 原發器的業務邏輯可能會影響其內部狀態。
     */
    public function doSomething(): void
    {
        echo "Originator: 我正在做重要的事情。\n";
        $this->state = $this->generateRandomString(30);
        echo "Originator: 我的狀態已更改為：{$this->state}\n";
    }

    private function generateRandomString(int $length = 10): string
    {
        $characters = 'abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ';
        $charactersLength = strlen($characters);
        $randomString = '';
        for ($i = 0; $i < $length; $i++) {
            $randomString .= $characters[rand(0, $charactersLength - 1)];
        }

        return $randomString;
    }

    /**
     * 在備忘錄中儲存當前狀態。
     */
    public function save(): Memento
    {
        return new ConcreteMemento($this->state);
    }

    /**
     * 從備忘錄物件中恢復原發器的狀態。
     */
    public function restore(Memento $memento): void
    {
        $this->state = $memento->getState();
        echo "Originator: 我的狀態已恢復為：{$this->state}\n";
    }
}

/**
 * 備忘錄 (Memento) 介面提供了一種檢索備忘錄中繼資料（如建立日期或名稱）的方法。
 * 但是，它不向負責人暴露原發器的狀態。
 */
interface Memento
{
    public function getName(): string;

    public function getDate(): string;

    public function getState(): string;
}

/**
 * 具體備忘錄 (Concrete Memento) 包含儲存原發器狀態的基礎架構。
 */
class ConcreteMemento implements Memento
{
    private $state;

    private $date;

    public function __construct(string $state)
    {
        $this->state = $state;
        $this->date = date('Y-m-d H:i:s');
    }

    /**
     * 原發器在恢復狀態時使用此方法。
     */
    public function getState(): string
    {
        return $this->state;
    }

    /**
     * 負責人使用此方法來顯示中繼資料。
     */
    public function getName(): string
    {
        return $this->date . " / (" . substr($this->state, 0, 9) . "...)";
    }

    public function getDate(): string
    {
        return $this->date;
    }
}

/**
 * 負責人 (Caretaker) 不依賴於具體備忘錄類別。因此，它無法存取備忘錄中儲存的原發器狀態。
 * 它透過基礎備忘錄介面與所有備忘錄互動。
 */
class Caretaker
{
    /**
     * @var Memento[]
     */
    private $mementos = [];

    /**
     * @var Originator
     */
    private $originator;

    public function __construct(Originator $originator)
    {
        $this->originator = $originator;
    }

    public function backup(): void
    {
        echo "\nCaretaker: 正在儲存 Originator 的狀態...\n";
        $this->mementos[] = $this->originator->save();
    }

    public function undo(): void
    {
        if (!count($this->mementos)) {
            return;
        }

        $memento = array_pop($this->mementos);

        echo "Caretaker: 正在恢復狀態為：" . $memento->getName() . "\n";
        try {
            $this->originator->restore($memento);
        } catch (\Exception $e) {
            $this->undo();
        }
    }

    public function showHistory(): void
    {
        echo "Caretaker: 這是備忘錄列表：\n";
        foreach ($this->mementos as $memento) {
            echo $memento->getName() . "\n";
        }
    }
}

/**
 * 用戶端程式碼。
 */
$originator = new Originator("Super-duper-super-puper-ale-pale.");
$caretaker = new Caretaker($originator);

$caretaker->backup();
$originator->doSomething();

$caretaker->backup();
$originator->doSomething();

$caretaker->backup();
$originator->doSomething();

echo "\n";
$caretaker->showHistory();

echo "\nClient: 現在，讓我們回退！\n";
$caretaker->undo();

echo "\nClient: 再回退一次！\n";
$caretaker->undo();
```

#### Output.txt: 執行結果

```text
Originator: 我的初始狀態是：Super-duper-super-puper-ale-pale.

Caretaker: 正在儲存 Originator 的狀態...
Originator: 我正在做重要的事情。
Originator: 我的狀態已更改為：...

Caretaker: 這是備忘錄列表：
...

Client: 現在，讓我們回退！
Caretaker: 正在恢復狀態為：...
Originator: 我的狀態已恢復為：...
```

#### 實戰範例

此範例展示了如何使用備忘錄模式來為一個簡單的文字編輯器實作「復原 (Undo)」功能。

```php
<?php

namespace RefactoringGuru\Memento\RealWorld;

/**
 * 原發器：編輯器。
 */
class Editor
{
    private $text;

    public function setText(string $text) { $this->text = $text; }
    public function getText() { return $this->text; }

    public function save(): Memento
    {
        return new Memento($this->text);
    }

    public function restore(Memento $memento): void
    {
        $this->text = $memento->getState();
    }
}

/**
 * 備忘錄。
 */
class Memento
{
    private $state;
    public function __construct(string $state) { $this->state = $state; }
    public function getState() { return $this->state; }
}

/**
 * 負責人：歷史記錄。
 */
class History
{
    private $mementos = [];
    private $editor;

    public function __construct(Editor $editor) { $this->editor = $editor; }

    public function backup() { $this->mementos[] = $this->editor->save(); }

    public function undo()
    {
        if (!empty($this->mementos)) {
            $memento = array_pop($this->mementos);
            $this->editor->restore($memento);
        }
    }
}

/**
 * 測試。
 */
$editor = new Editor();
$history = new History($editor);

$editor->setText("第一版");
$history->backup();

$editor->setText("第二版");
$history->backup();

$editor->setText("第三版");
echo "當前文字：" . $editor->getText() . "\n";

$history->undo();
echo "第一次復原後：" . $editor->getText() . "\n";

$history->undo();
echo "第二次復原後：" . $editor->getText() . "\n";
```

#### Output.txt: 執行結果

```text
當前文字：第三版
第一次復原後：第二版
第二次復原後：第一版
```
當前文字：第三版
第一次復原後：第二版
第二次復原後：第一版
```

#### Output.txt: 執行結果

```text
Originator: 我的初始狀態是：Super-duper-super-puper-ale-pale.

Caretaker: 正在儲存 Originator 的狀態...
Originator: 我正在做重要的事情。
Originator: 我的狀態已更改為：...

Caretaker: 正在儲存 Originator 的狀態...
Originator: 我正在做重要的事情。
Originator: 我的狀態已更改為：...

Caretaker: 這是備忘錄列表：
...

Client: 現在，讓我們回退！
Caretaker: 正在恢復狀態為：...
Originator: 我的狀態已恢復為：...
```

### Python 範例

#### 概念範例

```python
from __future__ import annotations
from datetime import datetime
from random import sample
from string import ascii_letters, digits


class Originator():
    """
    原發器 (Originator)。
    """

    _state = None

    def __init__(self, state: str) -> None:
        self._state = state
        print(f"Originator: 我的初始狀態是：{self._state}")

    def do_something(self) -> None:
        print("Originator: 我正在做重要的事情。")
        self._state = self._generate_random_string(30)
        print(f"Originator: 我的狀態已更改為：{self._state}")

    def _generate_random_string(self, length: int = 10) -> str:
        return "".join(sample(ascii_letters + digits, length))

    def save(self) -> Memento:
        return ConcreteMemento(self._state)

    def restore(self, memento: Memento) -> None:
        self._state = memento.get_state()
        print(f"Originator: 我的狀態已恢復為：{self._state}")


class Memento(ABC):
    """
    備忘錄 (Memento) 介面。
    """

    @abstractmethod
    def get_name(self) -> str:
        pass

    @abstractmethod
    def get_date(self) -> str:
        pass


class ConcreteMemento(Memento):
    def __init__(self, state: str) -> None:
        self._state = state
        self._date = str(datetime.now())[:19]

    def get_state(self) -> str:
        return self._state

    def get_name(self) -> str:
        return f"{self._date} / ({self._state[0:9]}...)"

    def get_date(self) -> str:
        return self._date


class Caretaker():
    """
    負責人 (Caretaker)。
    """

    def __init__(self, originator: Originator) -> None:
        self._mementos = []
        self._originator = originator

    def backup(self) -> None:
        print("\nCaretaker: 正在儲存 Originator 的狀態...")
        self._mementos.append(self._originator.save())

    def undo(self) -> None:
        if not len(self._mementos):
            return

        memento = self._mementos.pop()
        print(f"Caretaker: 正在恢復狀態為：{memento.get_name()}")
        try:
            self._originator.restore(memento)
        except Exception:
            self.undo()

    def show_history(self) -> None:
        print("Caretaker: 這是備忘錄列表：")
        for memento in self._mementos:
            print(memento.get_name())


if __name__ == "__main__":
    originator = Originator("Super-duper-super-puper-ale-pale.")
    caretaker = Caretaker(originator)

    caretaker.backup()
    originator.do_something()

    caretaker.backup()
    originator.do_something()

    caretaker.backup()
    originator.do_something()

    print()
    caretaker.show_history()

    print("\nClient: 現在，讓我們回退！")
    caretaker.undo()

    print("\nClient: 再回退一次！")
    caretaker.undo()
```
