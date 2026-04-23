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

| 模式 | 簡介 | 場景 |
|------|------|-------------|
| [Abstract Factory 抽象工廠](creational-patterns/Abstract%20Factory.md) | 建立一系列相關物件，且無需指定其具體類別 | UI 跨平台元件庫（Windows/Mac 風格切換）、資料庫驅動抽象層（MySQL/PostgreSQL）、遊戲中不同陣營的兵種生產 |
| [Builder 建造者](creational-patterns/Builder.md) | 分步驟建立複雜物件，允許使用相同的建造程序建立不同的表示 | 建構複雜的 SQL 查詢語句、組裝設定物件（如 HTTP 請求）、文件轉換器（HTML/PDF/Markdown 輸出） |
| [Factory Method 工廠方法](creational-patterns/Factory%20Method.md) | 在父類別中提供建立物件的介面，允許子類別改變所建立物件的類型 | 框架中的物件建立（Logger、Serializer）、跨平台 UI 控制項、外掛系統中動態載入模組 |
| [Prototype 原型](creational-patterns/Prototype.md) | 複製已有物件，而不讓程式碼依賴其所屬的類別 | 遊戲中複製敵人/道具實例、複製含有大量預設值的設定物件、撤銷操作的快照機制 |
| [Singleton 單例](creational-patterns/Singleton.md) | 確保一個類別只有一個實例，並為其提供全域存取點 | 資料庫連線池、應用程式設定管理器、日誌記錄器、執行緒池 |

---

## 結構型模式 (Structural Patterns)

| 模式 | 簡介 | 場景 |
|------|------|-------------|
| [Adapter 適配器](structural-patterns/Adapter.md) | 讓介面不相容的物件能夠相互合作 | 整合第三方函式庫、舊系統與新系統的介面橋接、資料格式轉換（XML ↔ JSON）|
| [Bridge 橋接](structural-patterns/Bridge.md) | 將抽象部分與其實作部分分離，使二者可以獨立變化 | 圖形渲染引擎支援多種 API（OpenGL/Vulkan）、裝置驅動與作業系統解耦、遠端控制與裝置的組合擴展 |
| [Composite 組合](structural-patterns/Composite.md) | 將物件組合成樹狀結構，並如同使用獨立物件一樣使用它們 | 檔案系統（資料夾與檔案）、UI 元件樹（Panel 含有 Button/Label）、組織架構圖、XML/HTML DOM 樹 |
| [Decorator 裝飾器](structural-patterns/Decorator.md) | 透過將物件置於特殊封裝物件中來為原物件綁定新行為 | Java I/O Stream 層層包裝、Web Middleware（驗證、壓縮、快取）、動態為物件新增日誌或權限檢查 |
| [Facade 外觀](structural-patterns/Facade.md) | 為子系統提供一個簡化的介面 | SDK / API 封裝、簡化複雜子系統（視訊轉檔、電商下單流程）、分層架構中的 Service 層 |
| [Flyweight 享元](structural-patterns/Flyweight.md) | 透過共享多個物件的共同狀態，在有限的記憶體容量中載入更多物件 | 遊戲中大量粒子/子彈/樹木的渲染、文字編輯器中字形快取、地圖應用的圖磚重用 |
| [Proxy 代理](structural-patterns/Proxy.md) | 提供物件的替代品，以控制對原物件的存取 | 延遲載入大型資源（虛擬代理）、存取控制與權限驗證（保護代理）、遠端服務呼叫封裝（遠端代理）、快取代理 |

---

## 行為型模式 (Behavioral Patterns)

| 模式 | 簡介 | 場景 |
|------|------|-------------|
| [Chain of Responsibility 責任鏈](behavioral-patterns/Chain%20of%20Responsibility.md) | 沿著處理者鏈傳遞請求，讓每個處理者決定是否處理該請求 | Web 請求 Middleware（驗證→日誌→授權）、事件冒泡機制、客服分級處理流程、審批流程 |
| [Command 命令](behavioral-patterns/Command.md) | 將請求轉換為一個包含所有請求相關信息的獨立物件 | 文字編輯器的撤銷/重做（Undo/Redo）、任務佇列與排程系統、GUI 按鈕與選單操作解耦、巨集錄製 |
| [Iterator 迭代器](behavioral-patterns/Iterator.md) | 在不暴露集合底層結構的情況下，遍歷集合中的所有元素 | 標準集合類別的遍歷（List、Tree、Graph）、資料庫查詢結果集、社群網站好友清單分頁載入 |
| [Mediator 中介者](behavioral-patterns/Mediator.md) | 減少物件之間的直接依賴，強制它們只透過中介者物件進行合作 | 航空管制塔台協調飛機、聊天室中的訊息轉發、GUI 表單元件間的聯動（選擇國家→更新城市列表） |
| [Memento 備忘錄](behavioral-patterns/Memento.md) | 在不暴露物件實作細節的前提下，儲存和恢復物件之前的狀態 | 編輯器的 Ctrl+Z 撤銷歷史、遊戲存檔/讀檔、交易回滾機制 |
| [Observer 觀察者](behavioral-patterns/Observer.md) | 定義一種訂閱機制，可在物件事件發生時通知多個觀察該物件的其他物件 | 事件驅動系統（DOM 事件、訊息匯流排）、MVC 中 Model 通知 View 更新、即時推播通知、響應式程式設計（RxJS） |
| [State 狀態](behavioral-patterns/State.md) | 在物件的內部狀態改變時改變其行為，看起來就像改變了其類別 | 訂單狀態流轉（待付款→已付款→已出貨→完成）、網路連線狀態管理、遊戲角色狀態機（正常/受傷/死亡） |
| [Strategy 策略](behavioral-patterns/Strategy.md) | 定義一系列演算法，並將每種演算法分別封裝，使它們可以互換 | 多種排序演算法切換、電商促銷策略（折扣/滿減/買一送一）、地圖導航路線規劃（最短/最快/避收費）、不同壓縮格式 |
| [Template Method 模板方法](behavioral-patterns/Template%20Method.md) | 在超類別中定義演算法的框架，允許子類別在不改變結構的情況下重新定義特定步驟 | 資料探勘流程（開啟→解析→分析→報告）、遊戲回合流程、單元測試框架的 setUp/test/tearDown 生命週期 |
| [Visitor 訪問者](behavioral-patterns/Visitor.md) | 將演算法與其所作用的物件分離，在不修改物件的前提下為其添加新行為 | 編譯器的 AST 語法樹操作（型別檢查、程式碼生成）、XML 文件的多種匯出格式、對物件結構執行不相關的多種操作 |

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
