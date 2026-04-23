# 設計模式 (Design Patterns)

本專案以繁體中文整理了 **GoF（Gang of Four）** 的 23 種經典設計模式，內容參考自 [Refactoring.Guru](https://refactoring.guru/design-patterns)，涵蓋意圖、問題、解決方案、結構及虛擬碼範例。

---

## 什麼是設計模式？

設計模式是軟體設計中常見問題的典型解決方案。它們就像預先製作好的藍圖，可以自訂以解決程式碼中反覆出現的設計問題。

設計模式不是可以直接複製到程式中的現成程式碼，而是解決特定問題的一般性概念。你可以遵循模式的細節並實作適合自己程式的解決方案。

---

## 模式分類

設計模式依用途分為三大類：

| 分類 | 說明 |
|------|------|
| **創建型 (Creational)** | 提供建立物件的機制，增加現有程式碼的彈性與重用性 |
| **結構型 (Structural)** | 說明如何將物件和類別組裝成更大的結構，同時保持結構的彈性和效率 |
| **行為型 (Behavioral)** | 負責物件間的高效溝通和職責委派 |

---

## 創建型模式 (Creational Patterns)

| 模式 | 簡介 |
|------|------|
| [Abstract Factory 抽象工廠](creational-patterns/Abstract%20Factory.md) | 建立一系列相關物件，且無需指定其具體類別 |
| [Builder 建造者](creational-patterns/Builder.md) | 分步驟建立複雜物件，允許使用相同的建造程序建立不同的表示 |
| [Factory Method 工廠方法](creational-patterns/Factory%20Method.md) | 在父類別中提供建立物件的介面，允許子類別改變所建立物件的類型 |
| [Prototype 原型](creational-patterns/Prototype.md) | 複製已有物件，而不讓程式碼依賴其所屬的類別 |
| [Singleton 單例](creational-patterns/Singleton.md) | 確保一個類別只有一個實例，並為其提供全域存取點 |

---

## 結構型模式 (Structural Patterns)

| 模式 | 簡介 |
|------|------|
| [Adapter 適配器](structural-patterns/Adapter.md) | 讓介面不相容的物件能夠相互合作 |
| [Bridge 橋接](structural-patterns/Bridge.md) | 將抽象部分與其實作部分分離，使二者可以獨立變化 |
| [Composite 組合](structural-patterns/Composite.md) | 將物件組合成樹狀結構，並如同使用獨立物件一樣使用它們 |
| [Decorator 裝飾器](structural-patterns/Decorator.md) | 透過將物件置於特殊封裝物件中來為原物件綁定新行為 |
| [Facade 外觀](structural-patterns/Facade.md) | 為子系統提供一個簡化的介面 |
| [Flyweight 享元](structural-patterns/Flyweight.md) | 透過共享多個物件的共同狀態，在有限的記憶體容量中載入更多物件 |
| [Proxy 代理](structural-patterns/Proxy.md) | 提供物件的替代品，以控制對原物件的存取 |

---

## 行為型模式 (Behavioral Patterns)

| 模式 | 簡介 |
|------|------|
| [Chain of Responsibility 責任鏈](behavioral-patterns/Chain%20of%20Responsibility.md) | 沿著處理者鏈傳遞請求，讓每個處理者決定是否處理該請求 |
| [Command 命令](behavioral-patterns/Command.md) | 將請求轉換為一個包含所有請求相關信息的獨立物件 |
| [Iterator 迭代器](behavioral-patterns/Iterator.md) | 在不暴露集合底層結構的情況下，遍歷集合中的所有元素 |
| [Mediator 中介者](behavioral-patterns/Mediator.md) | 減少物件之間的直接依賴，強制它們只透過中介者物件進行合作 |
| [Memento 備忘錄](behavioral-patterns/Memento.md) | 在不暴露物件實作細節的前提下，儲存和恢復物件之前的狀態 |
| [Observer 觀察者](behavioral-patterns/Observer.md) | 定義一種訂閱機制，可在物件事件發生時通知多個觀察該物件的其他物件 |
| [State 狀態](behavioral-patterns/State.md) | 在物件的內部狀態改變時改變其行為，看起來就像改變了其類別 |
| [Strategy 策略](behavioral-patterns/Strategy.md) | 定義一系列演算法，並將每種演算法分別封裝，使它們可以互換 |
| [Template Method 模板方法](behavioral-patterns/Template%20Method.md) | 在超類別中定義演算法的框架，允許子類別在不改變結構的情況下重新定義特定步驟 |
| [Visitor 訪問者](behavioral-patterns/Visitor.md) | 將演算法與其所作用的物件分離，在不修改物件的前提下為其添加新行為 |

---

## 如何使用本文件

每個模式的說明頁面包含以下章節：

- **意圖 (Intent)**：模式的核心目的
- **問題 (Problem)**：描述模式所要解決的情境
- **解決方案 (Solution)**：模式的設計思路
- **結構 (Structure)**：UML 類別圖與元件說明
- **虛擬碼 (Pseudocode)**：以 PHP 撰寫的範例程式碼
- **適用情境**：何時應該使用此模式
- **優缺點**：使用此模式的取捨

---

## 參考資料

- [Refactoring.Guru — Design Patterns](https://refactoring.guru/design-patterns)
- *Design Patterns: Elements of Reusable Object-Oriented Software* — Erich Gamma, Richard Helm, Ralph Johnson, John Vlissides（GoF）
