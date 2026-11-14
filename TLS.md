# TLS 加密模块（TLS2 / TLS3 扩展）

## 概述

NetLeaf 的 TLS 能力由两个**独立可选扩展**提供，均基于 mbedTLS：

| 扩展 | 头文件 | 库名 | mbedTLS 版本 | 支持协议 | 构建选项 |
|------|--------|------|--------------|----------|----------|
| TLS2 | `include/netleaf_tls2.h` | `netleaf_tls2` | 2.28.10 LTS | TLS 1.0 ~ 1.3 | `BUILD_TLS`（默认 OFF） |
| TLS3 | `include/netleaf_tls3.h` | `netleaf_tls3` | 3.x | TLS 1.2 / 1.3 | `BUILD_TLS3`（默认 ON） |

两者 API 形态一致，仅前缀不同（`nl_tls2_*` / `nl_tls3_*`），可按需启用其一或同时启用。

- 纯 HTTP 模块 `netleaf_http` **不依赖 TLS**；需要加密时启用 HTTPS 扩展 `netleaf_https`。
- 两个扩展均为动态库（DLL/SO/DYLIB），通过扩展系统注册，可被主库及其它扩展调用。

---

## 特性

- TLS 1.2 / 1.3（TLS2 扩展向下兼容 TLS 1.0 / 1.1）
- 服务端与客户端双向支持（握手、收发、优雅关闭）
- 证书 / 私钥 / CA 链加载，客户端证书校验（`set_verify`）
- SNI（主机名设置 + 服务端 SNI 回调）、ALPN 协商
- PSK 密钥、CRL、会话票据 / 会话缓存（`get_session` / `set_session` / `session_reused`）
- DTLS 开关（`set_dtls`）
- 密码套件自定义（`set_ciphersuites`）
- **非阻塞异步模式**（v3.0.1 新增，见下文）
- 协议版本 / 密码套件查询（`get_proto_version` / `get_ciphersuite`）

---

## API 参考（以 TLS3 为例，TLS2 将 `nl_tls3_` 换成 `nl_tls2_`）

### 生命周期与配置

```c
int         nl_tls3_init(void);
const char* nl_tls3_version(void);
int         nl_tls3_is_available(void);

nl_tls3_ctx_t* nl_tls3_create(void);
void           nl_tls3_destroy(nl_tls3_ctx_t* ctx);

int nl_tls3_configure(nl_tls3_ctx_t* ctx, const nl_tls3_config_t* cfg);
int nl_tls3_set_verify(nl_tls3_ctx_t* ctx, int verify_peer);
int nl_tls3_set_hostname(nl_tls3_ctx_t* ctx, const char* hostname);
int nl_tls3_set_dtls(nl_tls3_ctx_t* ctx, int enable);
int nl_tls3_set_alpn(nl_tls3_ctx_t* ctx, const char* const* protocols);
const char* nl_tls3_get_alpn(nl_tls3_ctx_t* ctx);
int nl_tls3_set_ciphersuites(nl_tls3_ctx_t* ctx, const int* ciphersuites);
int nl_tls3_set_psk(nl_tls3_ctx_t* ctx, const unsigned char* psk, ...);
int nl_tls3_set_crl(nl_tls3_ctx_t* ctx, const char* crl_file);
int nl_tls3_set_session_tickets(nl_tls3_ctx_t* ctx, int enable);
int nl_tls3_set_session_cache(nl_tls3_ctx_t* ctx, int max_entries);
int nl_tls3_add_cert(nl_tls3_ctx_t* ctx, const char* name, ...);
int nl_tls3_set_sni_callback(nl_tls3_ctx_t* ctx, nl_tls3_sni_cb cb, void* user_data);
```

### 握手与数据传输

```c
int nl_tls3_handshake(nl_tls3_ctx_t* ctx, int sock);                       // 同步阻塞
int nl_tls3_handshake_ex(nl_tls3_ctx_t* ctx, int sock, int timeout_ms);    // 带超时

int nl_tls3_send(nl_tls3_ctx_t* ctx, const void* buf, size_t len);
int nl_tls3_recv(nl_tls3_ctx_t* ctx, void* buf, size_t len);
int nl_tls3_close(nl_tls3_ctx_t* ctx);
```

### 会话与查询

```c
int         nl_tls3_get_session(nl_tls3_ctx_t* ctx, nl_tls3_session_t** out);
int         nl_tls3_set_session(nl_tls3_ctx_t* ctx, const nl_tls3_session_t* session);
void        nl_tls3_session_free(nl_tls3_session_t* session);
int         nl_tls3_session_reused(const nl_tls3_ctx_t* ctx);
int         nl_tls3_is_active(const nl_tls3_ctx_t* ctx);
const char* nl_tls3_get_peer_cert(nl_tls3_ctx_t* ctx);
const char* nl_tls3_get_proto_version(nl_tls3_ctx_t* ctx);
const char* nl_tls3_get_ciphersuite(nl_tls3_ctx_t* ctx);
const char* nl_tls3_strerror(int err);
```

---

## 异步（非阻塞）模式

默认为**同步模式**：`handshake_ex` / `send` / `recv` 内部使用 `select` 等待直到完成，适合简单线程模型。

在高并发事件循环（epoll / kqueue / IOCP）下同步等待会阻塞线程，可开启异步模式：

```c
nl_tls3_set_nonblocking(ctx, 1);          // 开启
int state = nl_tls3_is_nonblocking(ctx);  // 查询
```

开启后：

- 底层 socket 被设为非阻塞；
- `handshake_ex` **单步推进**握手状态机，可反复调用直到成功；
- `send` / `recv` 只做一次 I/O 尝试，不内部等待；
- 需要更多 I/O 时返回**期望码**（不是错误）：

| 返回值 | 含义 |
|--------|------|
| `NL_TLS3_WANT_READ`（-20） | 需要等 socket 可读后重试 |
| `NL_TLS3_WANT_WRITE`（-21） | 需要等 socket 可写后重试 |

调用方据此把 socket 的读/写事件注册回事件循环，就绪后再次调用即可，**不会阻塞调用线程**。

```c
// 事件循环中的典型用法
nl_tls3_set_nonblocking(ctx, 1);

int ret = nl_tls3_handshake_ex(ctx, sock, 0);
if (ret == NL_TLS3_OK) {
    /* 握手完成 */
} else if (ret == NL_TLS3_WANT_READ) {
    poller_watch(sock, POLL_IN);   /* 等可读后再调用 */
} else if (ret == NL_TLS3_WANT_WRITE) {
    poller_watch(sock, POLL_OUT);  /* 等可写后再调用 */
} else {
    /* 真正的错误 */
}
```

> 同步模式下 `WANT_READ` / `WANT_WRITE` 也可能作为 mbedTLS 底层错误透出；
> 开启异步模式后它们就是正常的"稍后重试"信号。未开启异步时行为与旧版保持一致。

---

## 构建选项

| 选项 | 默认 | 说明 |
|------|------|------|
| `BUILD_TLS` | `OFF` | 构建 `netleaf_tls2`（mbedTLS 2.28.10，TLS 1.0-1.3） |
| `BUILD_TLS3` | `ON` | 构建 `netleaf_tls3`（mbedTLS 3.x，TLS 1.2/1.3） |

```bash
cmake -B build -DBUILD_TLS3=ON -DBUILD_TLS=ON   # 同时启用两套 TLS 扩展
```

> 两套扩展各自内嵌不同主版本的 mbedTLS，可在同一工程中并存。

---

## 架构

```mermaid
flowchart TD
    APP["应用 / HTTPS 扩展 (netleaf_https)"] --> T2["netleaf_tls2 (nl_tls2_*)"]
    APP --> T3["netleaf_tls3 (nl_tls3_*)"]
    T2 --> M2["mbedTLS 2.28.10 LTS"]
    T3 --> M3["mbedTLS 3.x"]
    MQTT["netleaf_mqtt_tls"] --> T3
    T3 --> S["TCP Socket"]
    T2 --> S
    style T2 fill:#ffe0b2
    style T3 fill:#c8e6c9
```

---

## 与其它模块的关系

- **HTTPS**：`netleaf_https` 负责在 HTTP 之上叠加 TLS，底层调用本扩展。
- **MQTT TLS**：`netleaf_mqtt_tls` 通过 `nl_mqtt_server_tls_accept()` 走 `handshake_ex` 完成服务端握手。
- **LinkAgg / IPC**：本身不涉及 TLS；如需加密，可在外层套 HTTPS 扩展。

---

## 最佳实践

1. **同步场景**用 `handshake_ex(ctx, sock, timeout_ms)`，避免无限阻塞；
2. **事件循环场景**用 `set_nonblocking(1)` + `WANT_READ/WANT_WRITE` 重试，不要在回调线程里做阻塞握手；
3. 服务端务必同时加载证书与私钥，且两者成对匹配，否则握手阶段即失败；
4. 客户端开启校验（`set_verify(ctx, 1)`）时应配合 `set_hostname()`，否则主机名无从校验；
5. 用完及时 `close` 解绑、`destroy` 释放上下文；`nl_tls3_close()` 不会关闭外部传入的 fd，由调用方负责 `closesocket/close`。

---

## 常见问题

### Q: `handshake()` 一直返回 INVALID_STATE？

**A:** 确认已先 `configure()` 完成配置并传入有效 socket。同步模式请使用 `handshake_ex()` 并传入超时；异步模式开启 `set_nonblocking` 后连续调用 `handshake_ex` 直到返回 `OK` / `WANT_*`。

### Q: TLS2 和 TLS3 能同时用吗？

**A:** 可以。两者是独立动态库、独立命名空间（`nl_tls2_*` / `nl_tls3_*`），对应不同主版本 mbedTLS，构建选项互相独立。

### Q: 返回 -20 / -21 是错误吗？

**A:** 不是。`WANT_READ` / `WANT_WRITE` 表示当前 I/O 未就绪，等 socket 就绪后重试即可。
