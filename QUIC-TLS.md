# QUIC 扩展 `netleaf_quic` | QUIC-TLS

自研 **QUIC-TLS（RFC 9001）** 扩展库，为 **HTTP/3（QUIC）** 提供密钥调度、数据包保护、
TLS 1.3 握手与 HTTP/3（含 QPACK）。基于 mbedTLS 原语实现，**不依赖** mbedTLS 的 TLS 记录层
（mbedTLS 3.6 无 QUIC API）。

> **状态：开发暂缓（v3.0.0 起）**。原主库 H3/QUIC 纯逻辑已整体迁入本扩展
> （`quic_h3_legacy.c`，与自研 QUIC-TLS 合并）；主库只保留 HTTP/1.1 + HTTP/2，
> 当前开发重心为主库 HTTP/2 补完，本扩展暂不再推进。

---

## 构建

- CMake 选项 `BUILD_QUIC`（默认 **OFF**），**依赖 `BUILD_TLS3=ON`**（复用其 mbedTLS 3.x 目标）。

```bash
cmake -DBUILD_TLS3=ON -DBUILD_QUIC=ON ..
make -j4
```

产物：`libnetleaf_quic.{so,dll,dylib}`；头文件 `include/netleaf_quic.h`。

---

## 能力一览

| 分类 | 内容 |
|------|------|
| 密码学 / 包保护 | HKDF-Expand-Label；QUIC v1 **Initial 密钥**派生；长/短首部 **AEAD + 首部保护**（AES-GCM + ChaCha20）；包号编解码；首部保护后**动态读取 pn_len** |
| 握手 | TLS 1.3 **密钥调度**；**握手状态机**（X25519 ECDHE + transcript + Finished）；**Certificate + CertificateVerify**（ECDSA P-256）与证书链校验；**ALPN `h3`**；KeyUpdate；**quic ku keystore 更新** |
| QUIC 传输 | 变长整数；CRYPTO/STREAM 帧；Initial/Handshake/1-RTT 数据包 |
| 可靠性 | ACK 帧；packet-threshold + 时间阈值**丢包检测与重传**；NewReno 拥塞；RTT/PTO；ECN CE；持久拥塞 |
| 流控 | 连接级 + 流级窗口；MAX_DATA / MAX_STREAM_DATA |
| HTTP/3 | SETTINGS/HEADERS/DATA；**QPACK**（静态表全集 + 动态表 + 编解码器流 + 霍夫曼 + 动态表↔字段块联动） |
| 服务端 | **可运行 QUIC+H3 服务端**（UDP 回环、多连接、客户端证书校验、丢包 PTO 重传） |

---

## 公共 API 摘要

```c
/* 密钥 / 包保护 */
int nl_quic_initial_keys(const uint8_t* dcid, size_t dcid_len,
                         nl_quic_keys_t* client, nl_quic_keys_t* server);
int nl_quic_protect_packet_ex(...);      int nl_quic_unprotect_packet_ex(...);
int nl_quic_hp_unprotect(...);           int nl_quic_unprotect_payload(...);
int nl_quic_keyset_init / nl_quic_keyset_key_update;   /* quic ku */

/* TLS 1.3 密钥调度 / 握手 */
int nl_tls13_handshake_secrets / nl_tls13_application_secrets / nl_tls13_secret_to_quic_keys;
nl_tls13_conn_t* nl_tls13_conn_new(int is_server);
int nl_tls13_conn_set_cert / nl_tls13_conn_set_ca;
int nl_tls13_client_hello / nl_tls13_server_handshake / nl_tls13_client_handshake / nl_tls13_server_finish;
const char* nl_tls13_conn_alpn(const nl_tls13_conn_t*);

/* QUIC 可靠性 / 流控 */
nl_quic_recovery_t* nl_quic_recovery_new(...);   int nl_quic_recovery_on_ack(...);
nl_quic_fc_t* nl_quic_fc_new(...);               uint64_t nl_quic_fc_send_allow(...);

/* QPACK */
int nl_h3_qpack_encode_field / nl_h3_qpack_decode / nl_h3_qpack_decode_dt;
int nl_h3_huffman_encode / nl_h3_huffman_decode;

/* HTTP/3 服务端与客户端 */
nlh3_server_t* nlh3_server_create(int port, const char* cert_pem, const char* key_pem);
void nlh3_server_set_handler(nlh3_server_t*, nlh3_handler_t, void*);
int  nlh3_server_start / nlh3_server_stop / nlh3_server_destroy;
int  nlh3_client_request(host, port, method, path, out_body, cap, &out_len);
int  nlh3_client_request_ex(host, port, method, path, ca_pem, out_body, cap, &out_len);
```

---

## 可运行 HTTP/3 服务端示例

```c
#include "netleaf_quic.h"

static void on_req(const char* method, const char* path, const char* authority,
                   void* ud, char** resp_body, size_t* resp_len) {
    *resp_body = strdup("Hello h3");
    *resp_len  = strlen(*resp_body);
}

nlh3_server_t* s = nlh3_server_create(44333, cert_pem, key_pem);
nlh3_server_set_handler(s, on_req, NULL);
nlh3_server_start(s);

/* 客户端（阻塞单请求） */
char body[256]; size_t n = 0;
nlh3_client_request("127.0.0.1", 44333, "GET", "/hello", body, sizeof(body), &n);

nlh3_server_stop(s);
nlh3_server_destroy(s);
```

---

## 自测与回归

- 聚合入口 `nl_quictls_selftest_all()` 一次性运行 **11 个自测**。
- **外部 KAT**：RFC 9001 **A.1 / A.2 / A.3 / A.5**。
- ctest：`QuicTlsTest`（`-DBUILD_TESTS=ON -DBUILD_QUIC=ON`）。
  - 注：Linux 下 UDP 回环相关 2 项（`quic`/`h3srv` 握手自测）暂未通过（基线遗留），
    其余 9 项全绿；Windows 平台此前全绿。

```bash
cmake -DBUILD_TESTS=ON -DBUILD_QUIC=ON ..
ctest -R QuicTlsTest --output-on-failure
```

---

## 平台

| 平台 | 状态 |
|------|------|
| Linux | 全量构建通过（epoll 等不受影响） |
| Windows | MinGW 全部源文件**编译成目标文件 0 error**；**H3 服务端与客户端已支持**（薄可移植层：Winsock2 socket + `CreateThread`）；实机运行未验证 |
| macOS | 纯 POSIX，预期可用（未实编） |

---

## 设计参考

picotls / quicly（h2o）、ngtcp2 / nghttp3、lsquic / lsqpack、picoquic、quiche；
规范：RFC 8446 / 9000 / 9001 / 9002 / 9114 / 9204。

---

## 相关页面

- [TLS](TLS)
- [Features](Features)
- [Extension](Extension)
