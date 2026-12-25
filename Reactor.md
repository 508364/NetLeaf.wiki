# Reactor 与无锁队列（事件层基础设施）

## 概述

NetLeaf 核心库内置一层平台无关的事件层 `nl_reactor` 与一个有界无锁队列 `nl_mpmc_ring`，用于把“每连接一个阻塞线程”逐步改造成“固定事件线程 + 无锁跨线程投递”的模型。

两者位于核心库 `libnetleaf`，头文件为 `src/common/nl_reactor.h` 与 `src/common/nl_mpmc_ring.h`，符号已导出，扩展库可直接使用。

> 说明：本页描述的只是公共底座。除已列出的模块外，现有 HTTP/HTTPS/WS/H2 服务端与 Web 引擎仍保持各自的线程模型，尚未全部迁移到事件层。

---

## 无锁 MPMC 环

### 语义

- **有界**：容量必须给定，内部向上取到 2 的幂。
- **无锁**：`push` / `pop` 全程 CAS，无互斥量、无系统调用，也不会阻塞调用线程。
- **不丢数据**：队满时 `push` 返回 `NL_RING_FULL` 由调用方决定重试或降级，而不是静默丢弃。
- **不管理生命周期**：队列只搬运调用方给的 `void*`，元素何时释放由调用方负责。
- **关闭语义**：`close` 后拒绝新元素入队；消费者仍可取完剩余元素，之后得到 `NL_RING_CLOSED`。

### API

```c
int    nl_ring_init(nl_mpmc_ring_t* q, size_t capacity);
void   nl_ring_destroy(nl_mpmc_ring_t* q);

int    nl_ring_push(nl_mpmc_ring_t* q, void* item);
int    nl_ring_pop(nl_mpmc_ring_t* q, void** item);

void   nl_ring_close(nl_mpmc_ring_t* q);
int    nl_ring_is_closed(const nl_mpmc_ring_t* q);

size_t nl_ring_size(const nl_mpmc_ring_t* q);
size_t nl_ring_capacity(const nl_mpmc_ring_t* q);
```

返回值：

| 值 | 含义 |
|----|------|
| `NL_RING_OK` | 成功 |
| `NL_RING_EMPTY` | 队列为空 |
| `NL_RING_FULL` | 队列已满 |
| `NL_RING_CLOSED` | 队列已关闭 |
| `NL_RING_ERROR` | 参数或分配错误 |

### 使用约束

- `nl_ring_destroy` 必须在所有生产者与消费者都停止后调用，否则可能释放仍在使用中的槽位。
- `nl_ring_size` 是瞬时快照，并发场景下只能作为参考值（例如水位监控），不能用于同步判断。

---

## Reactor

### 线程模型

每个 reactor 有且只有一个 **owner 线程**：

- `nl_reactor_add` / `nl_reactor_mod` / `nl_reactor_del` 必须在 owner 线程调用，IO 回调也只会在 owner 线程执行。因此连接状态机在回调中读写自己的数据不需要加锁。
- 其它线程只能通过 `nl_reactor_post`、`nl_reactor_call_later`、`nl_reactor_call_every` 投递任务；投递路径经无锁环 + 后端唤醒，不会阻塞 owner。
- `nl_reactor_stop` 可以从任意线程调用，并立即唤醒正在等待的 owner。

### API

```c
/* 生命周期 */
int  nl_reactor_create(nl_reactor_t** out, size_t max_events);
void nl_reactor_destroy(nl_reactor_t* r);

/* 事件注册（owner 线程） */
int  nl_reactor_add(nl_reactor_t* r, nl_reactor_fd_t fd, uint32_t events,
                    nl_reactor_io_cb cb, void* user_data);
int  nl_reactor_mod(nl_reactor_t* r, nl_reactor_fd_t fd, uint32_t events);
int  nl_reactor_del(nl_reactor_t* r, nl_reactor_fd_t fd);

/* 事件循环 */
int  nl_reactor_run_once(nl_reactor_t* r, int timeout_ms);
void nl_reactor_stop(nl_reactor_t* r);

/* 跨线程投递 */
int  nl_reactor_post(nl_reactor_t* r, nl_reactor_task_cb cb, void* user_data);

/* 定时器 */
uint64_t nl_reactor_call_later(nl_reactor_t* r, int delay_ms,
                               nl_reactor_task_cb cb, void* user_data);
uint64_t nl_reactor_call_every(nl_reactor_t* r, int interval_ms,
                               nl_reactor_task_cb cb, void* user_data);
int      nl_reactor_cancel_timer(nl_reactor_t* r, uint64_t id);

int64_t nl_reactor_now_ms(void);
```

事件标志：`NL_REACTOR_READ`、`NL_REACTOR_WRITE`、`NL_REACTOR_ERROR`。

返回码：`NL_REACTOR_OK`、`NL_REACTOR_FAIL`、`NL_REACTOR_STOPPED`。

### 事件循环

`nl_reactor_run_once` 的单轮顺序为：取走投递队列 → 清理唤醒通道 → 计算最近的定时器到期时间作为等待上限 → 等待后端事件 → 再次取走队列 → 执行到期定时器。

- `timeout_ms` 为负数表示一直等到有事件或收到 `stop`。
- 有定时器时，等待超时不会超过最近的到期时间，因此定时器精度不受事件到来频率影响。
- 返回值 `NL_REACTOR_STOPPED` 表示该 reactor 已停止，调用方应退出循环。

典型用法：

```c
nl_reactor_t* r = NULL;
nl_reactor_create(&r, 4096);

for (;;) {
    int rc = nl_reactor_run_once(r, -1);
    if (rc == NL_REACTOR_STOPPED) break;   /* stop 已被调用 */
}

nl_reactor_destroy(r);
```

### 定时器

- 一次性与周期定时器共用接口，返回非 0 的 timer id；`0` 表示创建失败。
- 周期定时器在回调返回后自动重新排期；若本轮已经超期较多，会以当前时间为基准重新计时，避免补偿式连发。
- `nl_reactor_cancel_timer` 支持在定时器自身的回调内取消自己。
- 取消一个已经执行完（一次性）或已被取消的 id 会返回错误，调用方不应把它当作异常。

### 平台后端

| 平台 | 实现 | 唤醒通道 |
|------|------|----------|
| Linux | `epoll` | 非阻塞管道（`pipe2(O_CLOEXEC)`） |
| macOS | `kqueue` | 非阻塞管道 |
| Windows | `WSAPoll` | 回环 TCP socket 对 |

上层接口完全一致。iOS/Android 走的是各自已有的平台实现，不在本层覆盖范围内。

### 内存与开销

- 跨线程投递的每个任务会分配一个小对象，由 reactor 在执行后释放。无锁的是队列推进与唤醒，不是“零分配”。
- reactor 的 watch 表使用哈希桶链表，`max_events` 主要影响桶数量，不是硬上限；后端事件数组容量独立设定。
- 定时器链表在 owner 线程内按到期时间有序插入，取消是 O(n)。

---

## 回归测试

`test/test_reactor.c`（`ctest` 名称 `ReactorRingTest`）覆盖：

- 环：容量取整、FIFO 顺序、满/空边界、关闭语义。
- 环并发：4 个生产者各 10000 条，断言全量收到、无重复、无丢失。
- reactor：socket 读事件注册与派发、重复注册拒绝、删除事件。
- 定时器：一次性触发、周期触发后在回调内自取消。
- 线程归属：断言回调确实运行在 owner 线程。
- 跨线程：1000 次 `post` 全部执行且无投递失败；跨线程 `stop` 后 `run_once` 立即返回 `STOPPED`，不需要等满超时。

---

## 已接入事件层的模块

### 明文 HTTP/1.1、h2c 与 H2 WebSocket 服务端（Linux）

明文 `nl_http_server`（未挂载 TLS）在 Linux 上的监听 fd 与每个连接都注册到 reactor：accept、读写与协议推进都在 owner 线程回调中完成，不再为每个连接创建线程。按监听配置选择 H1 或 H2 增量状态机：

- `enable_http2 = 0`（HTTP/1.1，同端口 H1 WebSocket）：使用增量连接状态机 `nl_http_h1_conn_*`（见 `netleaf_http_internal.h`）。调用方 `feed` 已收到的字节，再从输出缓冲 `output/consume` 写回 socket，内部不调用阻塞 recv/send。keep-alive、400/413/431/414、`Expect: 100-continue`、H1 WS 升级与文件响应行为与阻塞版一致；文件响应仅在待发水位低于 64KB 时续读一块。
- `enable_http2 = 1`（h2c，同端口 RFC 8441 H2 WebSocket）：使用增量连接状态机 `nl_http_h2_conn_*`。调用方 `feed` 已收到的字节（可任意分片），preface 校验后发送服务端 SETTINGS，再按帧头拆包调用既有 `h2_process_frame`；协议输出进入输出缓冲，由调用方写回 socket。Extended CONNECT 与 H2 WS 沿用既有逐流发送队列与窗口流控。
- 两种状态机的输出队列上限均为 16MB 作背压保护；同端口 H1/H2 由 `enable_http2` 在启动前决定，不能混用。
- 注意：handler 在 owner 线程执行，长时间阻塞的 handler 会阻塞该监听上其余连接；需要慢处理时应自行卸载到其他线程再 `nl_reactor_post` 回来。

### HTTPS / WSS 服务端（Linux，需显式开启）

当 TLS 传输操作表（`nl_http_tls_ops_t`）提供可选的非阻塞回调 `start_nb / handshake_nb / alpn_nb / recv_nb / send_nb / close_nb` 时（`netleaf_https` 扩展已实现），Linux 上的 `nl_https_server` 也可走 reactor 事件路径：accept 后 `start_nb` 建 TLS 会话，事件回调推进握手并按 `WANT_READ/WANT_WRITE` 切换读写关注，握手完成后按 ALPN 选 H1 或 H2 增量状态机，收发经 `recv_nb/send_nb`。

- 开启方式：设置环境变量 `NETLEAF_HTTP_EVENT_TLS=1`（非空且不以 `0` 开头）后再启动服务端。
- 默认关闭：事件路径下同步 handler 在 owner 线程执行，长时间阻塞的 handler 会阻塞该监听上其余连接（例如慢响应的 HTTPS 上游）。在业务 handler 异步化之前，默认仍走原每连接线程路径以保持并发语义兼容。
- 尚未迁移：macOS/Windows 的明文 HTTP 服务端与 TLS 路径仍为每连接线程；Linux 默认（未设置环境变量时）的 HTTPS/WSS 也仍为每连接线程。

### 访问日志异步通道（无锁双环）

访问日志（`nl_log_acc` / `nl_log_acc_line`）生产侧完成格式化后，经基于 `nl_mpmc_ring` 的**数据环 + 空闲槽环**交给后台线程批量写出：生产者从空闲环取槽、写内容、发布到数据环；后台 `drain`（或 `nl_log_flush`）从数据环取槽、按 16KB 批量写 stderr/文件后归还空闲槽。

- 槽对象（4096 × 240B）启动时一次性分配，热路径不取锁、不 malloc。
- 空闲槽耗尽（等效满环）时原子累加丢弃计数，drain 后以 ERROR 汇总报出；超长行（>240B）保持同步写；callback 模式同步分发、级别过滤与文件 sink 语义不变。
- 唤醒仍节流到 1ms（32 位原子 CAS）；后台线程 5ms 条件变量超时兜底；锁仅用于首次启动、后台等待与 fork 子进程重置，不保护环数据。
- fork 子进程销毁继承的双环并懒重启（槽池保留），保持“环内容归父进程”的语义。

## 后续方向

1. 迁移 macOS 与 Windows 的明文 HTTP/1.1 服务端到同一状态机 + reactor 后端；并完善 macOS/Windows 的 TLS 非阻塞适配。
2. Web 引擎的非阻塞上游连接建立（`connect` 非阻塞化）、TLS/H2 隧道状态机与迁移队列无锁化。
3. MQTT / IPC / LinkAgg / 懒加载的事件化与无锁队列。
4. 通用 `nl_log` 同步路径与同步客户端封装的无锁/异步化（访问日志异步通道已无锁化）。

每一步都会单独给出测试结果与文档更新。
