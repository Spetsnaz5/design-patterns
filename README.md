| Pattern          | 分類         | 解決問題             | 何時使用（判斷條件）       | 核心概念        | 常見實務例子                |
| ---------------- | ---------- | ---------------- | ---------------- | ----------- | --------------------- |
| Factory Method   | Creational | 建立物件不應寫死         | 需要依條件建立不同 class  | 將 new 延遲到子類 | 支付方式、物流策略             |
| Abstract Factory | Creational | 需要建立一整組相關物件      | 有「產品家族」          | 工廠生產一組物件    | Windows UI / Mac UI   |
| Builder          | Creational | 建立物件步驟複雜         | constructor 參數很多 | 分步建構物件      | Laravel Query Builder |
| Prototype        | Creational | new 成本高          | clone 比建立快       | 複製物件        | config template       |
| Singleton        | Creational | 系統只允許一個 instance | 全域共享資源           | 單一 instance | logger、config         |

| Pattern   | 分類         | 解決問題          | 何時使用（判斷條件）              | 核心概念                            | 常見實務例子                 |
| --------- | ---------- | ------------- | ----------------------- | ------------------------------- | ---------------------- |
| Adapter   | Structural | interface 不相容 | 整合舊系統 / 第三方 API         | 轉換 interface                    | ERP API adapter        |
| Bridge    | Structural | 類別爆炸 (A×B)    | 兩個維度變化                  | abstraction 與 implementation 分離 | Notification × Channel |
| Composite | Structural | 樹狀結構操作        | part 與 whole 相同操作       | 統一介面                            | File system            |
| Decorator | Structural | 動態增加功能        | 不想修改原 class             | wrapper 增強功能                    | logging / caching      |
| Facade    | Structural | subsystem 太複雜 | 想提供簡單 API               | 封裝複雜系統                          | Laravel Facade         |
| Flyweight | Structural | 物件數量太多        | 有大量共享資料                 | 共享 state                        | 字元物件                   |
| Proxy     | Structural | 控制物件存取        | lazy loading / security | 代理物件                            | ORM lazy loading       |


| Pattern                 | 分類         | 解決問題          | 何時使用（判斷條件）       | 核心概念                    | 常見實務例子             |
| ----------------------- | ---------- | ------------- | ---------------- | ----------------------- | ------------------ |
| Chain of Responsibility | Behavioral | 多個 handler    | request 逐層處理     | handler chain           | middleware         |
| Command                 | Behavioral | request 需要物件化 | queue / undo     | command object          | job queue          |
| Iterator                | Behavioral | 遍歷集合          | 不暴露內部結構          | iterator                | foreach            |
| Mediator                | Behavioral | 物件耦合太高        | 多物件互相依賴          | 中介協調                    | chatroom           |
| Memento                 | Behavioral | 需要保存狀態        | undo / history   | snapshot                | editor undo        |
| Observer                | Behavioral | 一對多通知         | event system     | publish/subscribe       | event listener     |
| State                   | Behavioral | 複雜狀態判斷        | if else state 太多 | 狀態物件                    | 訂單狀態               |
| Strategy                | Behavioral | 多種演算法         | 需要可替換策略          | algorithm encapsulation | 排序策略               |
| Template Method         | Behavioral | 流程固定但步驟不同     | 演算法框架相同          | 子類覆寫部分步驟                | framework skeleton |
| Visitor                 | Behavioral | 新增操作但不改 class | AST / compiler   | double dispatch         | AST traversal      |
