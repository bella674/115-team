# 作業 4：
### 智慧拚團購物App

---

## 1. UML 類別圖（Class Diagram）

本類別圖涵蓋前端畫面／服務層（Flutter）與後端領域模型／API 服務層（FastAPI + SQLAlchemy），呈現使用者、拼團商品、拼團房、聊天訊息、跟團紀錄與 QR Code 揪團之間的結構關係。

```mermaid
classDiagram
    direction TB

    class AuthController {
        +String jwtToken
        +login(username, password) bool
        +saveToken(token) void
        +logout() void
        +isAuthenticated() bool
    }

    class GroupProduct {
        +int id
        +String title
        +String category
        +double groupPrice
        +int targetCount
        +int currentCount
        +getProgressRatio() double
    }

    class GroupRoom {
        +String roomId
        +int productId
        +String status
        +DateTime expiresAt
        +int memberCount
        +isExpired(now) bool
        +getRemainingTime() Duration
    }

    class ChatMessage {
        +String messageId
        +String roomId
        +int senderId
        +String senderName
        +String content
        +DateTime createdAt
    }

    class UserGroupMembership {
        +int userId
        +String roomId
        +DateTime joinedAt
        +joinRoom(userId, roomId) void
        +getUserGroups() List~GroupRoom~
    }

    class QrShareService {
        +generateRoomQrPayload(roomId) String
        +parseQrPayload(rawText) String
        +joinByQrCode(rawText) GroupRoom
    }

    class ApiClient {
        +String baseUrl = "[http://127.0.0.1:8080](http://127.0.0.1:8080)"
        +postLogin(payload) AuthResponse
        +getProducts(category, keyword) List~GroupProduct~
        +getRoomDetail(roomId) GroupRoom
        +getMyGroups() List~GroupRoom~
        +postJoinRoom(roomId) void
    }

    AuthController --> ApiClient : 攜帶 JWT 請求
    ApiClient --> GroupProduct : 查詢與篩選
    ApiClient --> GroupRoom : 讀取房間與 expires_at
    ApiClient --> UserGroupMembership : 串接 GET /users/me/groups
    GroupProduct "1" --> "0..*" GroupRoom : 開啟拼團房
    GroupRoom "1" --> "0..*" ChatMessage : 包含聊天訊息
    UserGroupMembership "0..*" --> "1" GroupRoom : 記錄跟團房間
    QrShareService --> GroupRoom : 產生與解析 roomId
```

## 2. 使用案例循序圖與活動圖

以下針對 **UC-01（帳號登入與維持狀態）**、**UC-03（進入拼團房聊天與看進度）** 與 **UC-04（產生與掃描 QR Code 入團）** 各提供循序圖與活動圖。

---

### 2.1 UC-01：帳號登入與維持狀態

#### 循序圖（Sequence Diagram）

```mermaid
sequenceDiagram
    actor User as 使用者
    participant UI as Flutter 登入畫面
    participant Auth as AuthController / ApiClient
    participant API as FastAPI 後端 (:8080)
    participant DB as SQLAlchemy 資料庫

    User->>UI: 輸入帳號與密碼並點擊登入
    UI->>Auth: login(username, password)
    Auth->>API: POST /auth/login
    API->>DB: 查詢使用者帳號與驗證密碼
    alt 驗證成功
        DB-->>API: 回傳使用者資料
        API-->>Auth: 200 OK (JWT Token)
        Auth->>Auth: saveToken(jwtToken)
        Auth-->>UI: 登入成功，維持已登入狀態
        UI-->>User: 進入主畫面
    else 帳密錯誤或連線失敗
        API-->>Auth: 401 Unauthorized / 連線逾時
        Auth-->>UI: 回傳錯誤訊息
        UI-->>User: 顯示提示並引導重新輸入
    end
```
#### 活動圖（Activity Diagram）
```mermaid
flowchart TD
    Start(["開始：開啟 App 進入登入頁"]) --> Input["輸入帳號與密碼"]
    Input --> Submit["點擊登入按鈕"]
    Submit --> SendReq["送出登入請求至 FastAPI (:8080)"]
    SendReq --> CheckConn{"後端連線與帳密是否有效？"}
    CheckConn -- "否" --> ShowErr["顯示錯誤或連線失敗提示"]
    ShowErr --> Input
    CheckConn -- "是" --> SaveJWT["保存 JWT 權杖並維持登入狀態"]
    SaveJWT --> EnterApp["進入拼團主畫面"]
    EnterApp --> End(["結束"])
```
### 2.2 UC-03：進入拼團房聊天與看進度
#### 循序圖（Sequence Diagram）
```mermaid
sequenceDiagram
    actor User as 使用者
    participant RoomUI as Flutter 拼團房畫面
    participant ApiClient as ApiClient (含 JWT)
    participant API as FastAPI 後端 (:8080)
    participant DB as SQLAlchemy 資料庫

    User->>RoomUI: 進入指定 roomId 拼團房
    RoomUI->>ApiClient: 請求房間詳情與歷史訊息 (roomId)
    ApiClient->>API: GET /rooms/{roomId} (Bearer JWT)
    API->>DB: 查詢 GroupRoom 與 ChatMessage
    DB-->>API: 回傳價格、進度、expires_at 與訊息
    API-->>ApiClient: 200 OK
    ApiClient-->>RoomUI: 渲染價格、進度條、截止時間與聊天室
    RoomUI-->>User: 顯示拼團房資訊與聊天內容

    User->>RoomUI: 輸入訊息並點擊送出
    RoomUI->>ApiClient: 發送聊天訊息 (roomId, content)
    ApiClient->>API: POST /rooms/{roomId}/messages
    API->>DB: 寫入新訊息並更新房間狀態
    DB-->>API: 儲存成功
    API-->>ApiClient: 201 Created
    ApiClient-->>RoomUI: 更新聊天列表與同步進度
    RoomUI-->>User: 即時顯示新訊息
```
#### 活動圖（Activity Diagram）
```mermaid
flowchart TD
    Start(["開始：取得 roomId 進入拼團房"]) --> LoadRoom["載入房間價格、進度條、expires_at 與聊天紀錄"]
    LoadRoom --> CheckExp{"房間是否已過 expires_at？"}
    CheckExp -- "是" --> ShowExpired["顯示已截止狀態並限制跟團／送出"]
    ShowExpired --> End(["結束"])
    CheckExp -- "否" --> ChatLoop["瀏覽聊天內容與即時進度"]
    ChatLoop --> Action{"使用者操作"}
    Action -- "輸入並送出訊息" --> SendMsg["送出訊息至後端並更新聊天室"]
    SendMsg --> ChatLoop
    Action -- "離開拼團房" --> End
```
### 2.3 UC-04：產生與掃描 QR Code 入團
#### 循序圖（Sequence Diagram）
```mermaid
sequenceDiagram
    actor Host as 揪團者
    actor Joiner as 掃碼加入者
    participant HostUI as 揪團者拼團房 (qr_flutter)
    participant JoinUI as 加入者掃碼頁 (mobile_scanner)
    participant QrSvc as QrShareService
    participant API as FastAPI 後端 (:8080)
    participant DB as SQLAlchemy 資料庫

    Host->>HostUI: 點擊分享 QR Code
    HostUI->>QrSvc: generateRoomQrPayload(roomId)
    QrSvc-->>HostUI: 回傳房間 QR 內容
    HostUI-->>Host: 顯示 QR Code 畫面

    Joiner->>JoinUI: 開啟相機掃描 QR Code
    JoinUI->>QrSvc: parseQrPayload(rawText)
    alt QR Code 有效且房間未過期
        QrSvc-->>JoinUI: 取得目標 roomId
        JoinUI->>API: POST /rooms/{roomId}/join (Bearer JWT)
        API->>DB: 新增 UserGroupMembership 並更新人數
        DB-->>API: 加入成功
        API-->>JoinUI: 200 OK (GroupRoom)
        JoinUI-->>Joiner: 跳轉進入對應拼團房聊天室
    else QR Code 無效或房間已截止
        QrSvc-->>JoinUI: 解析失敗或狀態無效
        JoinUI-->>Joiner: 顯示無效／已截止提示並允許重掃
    end
```

#### 活動圖（Activity Diagram）
```mermaid
flowchart TD
    Start(["開始：QR Code 揪團流程"]) --> Role{"選擇操作"}
    Role -- "揪團者分享" --> GenQR["於房內產生包含 roomId 的 QR Code (qr_flutter)"]
    GenQR --> ShowQR["顯示 QR Code 供同件掃描"]
    ShowQR --> End(["結束"])

    Role -- "成員掃碼入團" --> ScanQR["開啟掃碼器掃描 QR Code (mobile_scanner)"]
    ScanQR --> ValidQR{"條碼內容有效且未截止？"}
    ValidQR -- "否" --> RetryScan["提示無效或已過期，引導重新掃描"]
    RetryScan --> ScanQR
    ValidQR -- "是" --> JoinRoom["呼叫後端加入房間並寫入跟團紀錄"]
    JoinRoom --> EnterRoom["跳轉至目標拼團房聊天室"]
    EnterRoom --> End
```
