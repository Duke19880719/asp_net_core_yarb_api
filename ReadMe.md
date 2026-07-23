# ASP.NET Core + YARP (Yet Another Reverse Proxy)

## 專案介紹

本專案示範如何使用 **YARP（Yet Another Reverse Proxy）** 建立一個 **API Gateway**。

Client 不會直接呼叫真正的 API，而是先呼叫 YARP，再由 YARP 將 Request 轉送到後端 API。

流程如下：

```text
Client
    │
    ▼
ASP.NET Core + YARP
    │
    ▼
Load Balancer
    │
 ┌──┴────┬────┐
 ▼       ▼    ▼
API1    API2  API3
```

YARP 可以做到：

- Reverse Proxy（反向代理）
- API Gateway（API 閘道）
- Load Balance（負載平衡）
- URL Rewrite（URL 重寫）
- Health Check（健康檢查）
- Failover（故障切換）

---

# 安裝 YARP

建立 ASP.NET Core Empty 專案

```bash
dotnet new web -n YarpDemo
```

安裝 YARP 套件

```bash
dotnet add package Yarp.ReverseProxy
```

或是在 Visual Studio 中：

```
NuGet
    ↓
Yarp.ReverseProxy
    ↓
Install
```

安裝完成後即可使用：

```csharp
builder.Services.AddReverseProxy();
```

---

# Program.cs

```csharp
var builder = WebApplication.CreateBuilder(args);

// =====================================
// 註冊 YARP Reverse Proxy
// =====================================
//
// AddReverseProxy()
// 建立 Reverse Proxy 所需要的所有服務。
//
// LoadFromConfig()
// 從 appsettings.json 的 ReverseProxy 區段
// 載入所有 Route、Cluster、Destination 設定。
//
builder.Services
    .AddReverseProxy()
    .LoadFromConfig(
        builder.Configuration.GetSection("ReverseProxy")
    );

// Swagger
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();

var app = builder.Build();


// =====================================
// Middleware Pipeline
// =====================================

if (app.Environment.IsDevelopment())
{
    app.UseSwagger();
    app.UseSwaggerUI();
}

// HTTP 自動導向 HTTPS
app.UseHttpsRedirection();


// =====================================
// 啟用 Reverse Proxy
// =====================================
//
// 所有符合 Route 規則的 Request
// 都會交給 YARP 進行轉送。
//
app.MapReverseProxy();

app.Run();
```

---

## Program.cs 執行流程

```text
Program.cs
      │
      ▼
AddReverseProxy()
      │
      ▼
讀取 appsettings.json
      │
      ▼
建立 Reverse Proxy
      │
      ▼
等待 Client Request
      │
      ▼
MapReverseProxy()
      │
      ▼
開始代理所有符合條件的 Request
```

---

# appsettings.json

YARP 的所有設定都放在：

```json
ReverseProxy
```

整體架構如下：

```text
ReverseProxy
│
├── Routes
│
└── Clusters
      │
      └── Destinations
```

---

# Routes

Routes 負責：

> 決定哪些 Request 要交給哪個 Cluster。

```json
"Routes": {

  "yarb-route": {

    "ClusterId": "yarb-cluster",

    "Match": {
      "Path": "/api/yarb/{**catch-all}"
    },

    "Transforms": [
      {
        "PathRemovePrefix": "/api/yarb"
      }
    ]

  }

}
```

---

## Route Name

```json
"yarb-route"
```

只是 Route 的名稱，可以自由命名，例如：

```
api-route
proxy-route
demo-route
```

---

## ClusterId

```json
"ClusterId": "yarb-cluster"
```

代表這條 Route 最後要交給：

```
yarb-cluster
```

去處理。

流程：

```text
Client
   │
   ▼
Route
   │
   ▼
Cluster
```

---

## Match

```json
"Match": {

    "Path": "/api/yarb/{**catch-all}"

}
```

表示只有：

```
/api/yarb/*
```

開頭的 URL 才會由 YARP 接管。

例如：

```
/api/yarb/posts

/api/yarb/users

/api/yarb/comments/5
```

都符合。

但：

```
/home

/api/order

/login
```

則不符合。

---

## catch-all

```text
{**catch-all}
```

代表：

**後面的所有路徑全部接收。**

例如：

```
/api/yarb/posts
```

取得：

```
posts
```

---

```
/api/yarb/posts/5
```

取得：

```
posts/5
```

---

```
/api/yarb/users/100/photo
```

取得：

```
users/100/photo
```

---

# Transform

```json
"Transforms": [

    {

        "PathRemovePrefix": "/api/yarb"

    }

]
```

作用：

轉送之前先修改 URL。

例如 Client 呼叫：

```
GET /api/yarb/posts
```

YARP 先移除：

```
/api/yarb
```

變成：

```
/posts
```

再送給真正的 API。

流程如下：

```text
Client
    │
    │ /api/yarb/posts
    ▼
Remove Prefix
    │
    ▼
/posts
    │
    ▼
Destination API
```

---

# Clusters

Cluster 可以理解成：

**提供相同服務的一群 Server。**

例如：

```text
Order API

Server1

Server2

Server3
```

三台都可以處理相同 API。

YARP 會根據負載平衡策略，決定送去哪一台。

---

## Cluster Name

```json
"yarb-cluster"
```

Route 的：

```json
ClusterId
```

就是對應到這裡。

流程：

```text
Route
   │
   ▼
yarb-cluster
   │
   ▼
Destinations
```

---

# LoadBalancingPolicy

```json
"LoadBalancingPolicy": "RoundRobin"
```

表示使用：

**Round Robin（輪詢法）**

假設有三台 Server：

```text
Server1

Server2

Server3
```

Request 分配如下：

```text
Request1 → Server1

Request2 → Server2

Request3 → Server3

Request4 → Server1

Request5 → Server2

Request6 → Server3
```

每台 Server 平均分配流量。

---

YARP 還支援其他策略：

| 策略 | 說明 |
|------|------|
| RoundRobin | 輪流分配（最常用） |
| Random | 隨機分配 |
| LeastRequests | 優先分配給目前請求數最少的 Server |
| PowerOfTwoChoices | 從兩台隨機 Server 中選負載較低者 |
| FirstAlphabetical | 永遠選名稱排序第一台 |

---

# Destinations

真正要轉送的 API Server。

```json
"Destinations": {

    "server1": {
        "Address": "https://jsonplaceholder.typicode.com/"
    },

    "server2": {
        "Address": "https://apimocker.com/"
    },

    "server3": {
        "Address": "https://api.mockfly.dev/hub/"
    }

}
```

代表目前 Cluster 共有三台 API Server。

YARP 會依照：

```
LoadBalancingPolicy
```

選擇其中一台進行轉送。

---

# Request 執行流程

假設 Client 呼叫：

```
GET /api/yarb/posts
```

整個流程如下：

```text
Client
        │
        │ GET /api/yarb/posts
        ▼
Match Route
        │
        ▼
Remove Prefix
        │
        │ /posts
        ▼
Cluster
        │
        ▼
RoundRobin
        │
        ▼
Server1
        │
        ▼
https://jsonplaceholder.typicode.com/posts
```

下一個 Request：

```
Server2
```

第三個：

```
Server3
```

第四個：

```
Server1
```

如此循環。

---

測試url : https://localhost:7280/api/yarb/

# 本專案重點

本專案展示了 YARP 最基本且最常見的使用方式：

- Reverse Proxy（反向代理）
- Configuration-based Routing（設定式路由）
- URL Transform（URL 重寫）
- Cluster（叢集）
- Load Balancing（負載平衡）

這種架構也是實務上建置 **API Gateway**、**微服務（Microservices）** 與 **BFF（Backend for Frontend）** 時，YARP 最典型的應用方式。