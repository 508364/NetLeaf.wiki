# LinkAgg 模块

## 概述

LinkAgg（Link Aggregation）提供“同端口链路聚合 + 反向数据池”能力：一个监听端口承接所有接入请求，再按端点分发给后端节点。

从 v3.0.1 开始采用**反向拉取模型**：

- NetLeaf 只负责把接入请求按端点放入**数据池**（每端点一个 FIFO 队列），不再主动向宿主派发；
- 服务端宿主程序主动调用 `nl_lagg_pull()`（进程内）或通过 IPC 数据池服务（跨进程）拉取属于自己的请求，处理完回送响应；
- 客户端等待响应有超时限制：**超时后重试一次**，仍超时则把该端点标记为**异常**并返回 503；宿主再次成功拉取/响应后自动恢复健康。

HTTP 后端（`NL_BACKEND_HTTP`）仍然采用直接转发，适合传统上游服务；拉取型后端（`NL_BACKEND_IPC`）才是数据池模式。

---

## 平台支持

| 平台 | 状态 | 说明 |
|------|------|------|
| Windows | ✅ | 数据池 IPC 端点：`\\.\pipe\netleaf_lagg_<port>` |
| Linux | ✅ | 数据池 IPC 端点：`/tmp/netleaf_lagg_<port>.sock` |
| macOS | ✅ | IPC 以 TCP 回环实现，数据池端点为 `127.0.0.1:<自动分配端口>` |

三平台共享同一份核心实现（`src/linkagg/netleaf_linkagg_core.c`），平台差异仅收敛在少量 socket/线程适配代码中，不再维护三份重复实现。

---

## 限制

| 限制项 | 值 | 说明 |
|--------|-----|------|
| 最大后端数量 | 512 | `NL_LINKAGG_MAX_BACKENDS` |
| 端口 ID 格式 | `xxx.xxx` | 必须恰好包含一个点号 |
| 单请求上限 | 8 MB | 超过上限的连接会被拒绝 |
| 默认拉取超时 | 2000 ms | `nl_lagg_set_pull_timeout` 可调 |
| 默认重试次数 | 1 | 超时后重试一次 |

### 端口 ID

```c
nl_lagg_set_port_id(la, "api.users");   // ✅
nl_lagg_set_port_id(la, "apiusers");    // ❌ -10 格式错误
```

同一进程内 ID 必须唯一，冲突返回 `-9`。

---

## API 参考

### 生命周期

```c
nl_lagg_server_t* nl_lagg_create(int port);
void nl_lagg_destroy(nl_lagg_server_t* server);
int  nl_lagg_start(nl_lagg_server_t* server);   // 非阻塞：启动内部监听线程后立即返回
void nl_lagg_stop(nl_lagg_server_t* server);
```

### 后端管理

```c
// HTTP 直连后端（host:port）
int nl_lagg_add_http_backend(nl_lagg_server_t* server, const char* host, int port, int weight);

// 拉取型节点，endpoint 是宿主拉取时使用的端点名称
int nl_lagg_add_ipc_backend(nl_lagg_server_t* server, const char* endpoint, int weight);

int nl_lagg_remove_backend(nl_lagg_server_t* server, const char* endpoint);
void nl_lagg_set_policy(nl_lagg_server_t* server, nl_lagg_policy_t policy);
```

### 宿主拉取（反向数据池）

```c
// 拉取归属于 endpoint 的请求；NULL / "*" 表示任意端点。超时返回 NULL。
nl_lagg_request_t* nl_lagg_pull(nl_lagg_server_t* server, const char* endpoint, int timeout_ms);

// 读取请求信息（生命周期由句柄管理，勿自行释放）
int          nl_lagg_request_get_id(nl_lagg_request_t* req, uint64_t* out_id);
const char*  nl_lagg_request_get_endpoint(nl_lagg_request_t* req);
const void*  nl_lagg_request_get_data(nl_lagg_request_t* req, size_t* out_len);

// 回送响应（内部拷贝）；成功返回 NL_LINKAGG_OK
int  nl_lagg_request_respond(nl_lagg_request_t* req, const void* data, size_t len);
// 放弃请求（客户端会收到 503）
void nl_lagg_request_free(nl_lagg_request_t* req);
```

> 每次成功 `nl_lagg_pull` 后必须调用 `nl_lagg_request_respond` 或 `nl_lagg_request_free`，
> 否则请求条目会一直被引用（客户端也会在超时后返回 503）。

### 超时 / 健康 / 跨进程端点

```c
// 客户端等待宿主响应的时间与重试次数（retries=1 表示超时后重试一次）
void nl_lagg_set_pull_timeout(nl_lagg_server_t* server, int timeout_ms, int retries);
int  nl_lagg_get_pull_timeout(nl_lagg_server_t* server);

// 1=正常 0=异常 -1=端点不存在
int  nl_lagg_get_backend_health(nl_lagg_server_t* server, const char* endpoint);

// 跨进程数据池端点（宿主用 netleaf_ipc 连接）
const char* nl_lagg_get_pool_endpoint(nl_lagg_server_t* server, char* buf, size_t buf_len);
int nl_lagg_set_pool_service(nl_lagg_server_t* server, int enable);  // 默认启用
```

### 策略

| 策略 | 说明 |
|------|------|
| `NL_POLICY_ROUND_ROBIN` | 轮询 |
| `NL_POLICY_RANDOM` | 随机 |
| `NL_POLICY_LEAST_CONNECTIONS` | 最小连接（按权重折算） |
| `NL_POLICY_WEIGHTED_ROUND_ROBIN` | 平滑加权轮询（SWRR） |

选择节点时优先跳过异常端点；当所有端点都异常时仍会尝试（保证宿主可通过拉取自愈）。

---

## 进程内拉取示例

```c
#include "netleaf_linkagg.h"

int main(void) {
    nl_lagg_server_t* la = nl_lagg_create(8080);
    nl_lagg_add_ipc_backend(la, "api.node", 1);
    nl_lagg_set_port_id(la, "api.users");
    nl_lagg_set_pull_timeout(la, 2000, 1);   // 2s 超时，重试一次
    nl_lagg_start(la);                        // 立即返回，内部线程监听

    for (;;) {
        nl_lagg_request_t* req = nl_lagg_pull(la, "api.node", 1000);
        if (!req) continue;                   // 本轮无请求

        size_t len = 0;
        const void* data = nl_lagg_request_get_data(req, &len);
        // data 为原始 HTTP 请求字节（含头部与请求体）
        (void)data; (void)len;

        const char* resp = "HTTP/1.1 200 OK\r\nContent-Length: 2\r\n\r\nOK";
        nl_lagg_request_respond(req, resp, strlen(resp));
    }
}
```

## 跨进程拉取（IPC 协议）

宿主进程通过 `netleaf_ipc` 连接 `nl_lagg_get_pool_endpoint()` 返回的端点。协议为文本行 + 原始字节：

```text
宿主 → NetLeaf:  FETCH <endpoint> <timeout_ms>\n
NetLeaf → 宿主:  ITEM <id> <len>\n<payload>      或  NONE\n
宿主 → NetLeaf:  RESP <id> <len>\n<payload>      或  DROP <id>\n
```

`FETCH` 可循环发送；`BYE` 用于关闭。

> Windows 命名管道已统一为字节模式（64KB 缓冲），与 Unix socket 的“原始字节流”语义一致，
> 支持任意大小的请求/响应分帧。

---

## 错误码

| 错误码 | 含义 |
|--------|------|
| `0` | 成功 |
| `-1` | 通用错误 |
| `-2` | 平台不支持 |
| `-3` | 内存分配失败 |
| `-4` | 无效参数 |
| `-5` | 端口绑定失败 |
| `-7` | 服务未启动 |
| `-8` | 超过最大后端数量 |
| `-9` | ID 冲突 |
| `-10` | ID 格式错误 |
| `-11` | 宿主响应超时（已重试） |
| `-12` | 请求已被客户端放弃 |

---

## 架构

```mermaid
flowchart TD
    C["客户端请求"] --> L["LinkAgg 监听端口"]
    L --> LB["负载均衡 + 健康状态"]
    LB --> H["HTTP 后端（直连转发）"]
    LB --> P["按端点入池（FIFO）"]
    P --> HP["宿主进程主动 pull"]
    HP --> R["respond 回送响应"]
    R --> C
    P -. 超时/重试/异常标记 .-> LB
```

---

## 线程安全

- 所有公开 API 线程安全；后端链表、数据池、健康状态由服务端互斥锁保护；
- 每个接入连接由独立线程处理，慢请求不会阻塞监听线程；
- `nl_lagg_stop()` 会等待监听线程与在途连接处理完成后返回。
