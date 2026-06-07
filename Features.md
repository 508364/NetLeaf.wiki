# 功能特性

## 核心功能

### 1. 跨平台支持

NetLeaf支持Windows和Linux平台，以及多种CPU架构(已验证)：

| 平台 | 架构 | 状态 |
|------|------|------|
| Windows | x64 | ✅ |
| Windows | x86 | ✅ |
| Windows | ARM64 | ✅ |
| Linux | amd64 | ✅ |
| Linux | i386 | ✅ |
| Linux | ARM | ✅ |
| Linux | ARM64 | ✅ |
| Linux | RISC-V 64 | ✅ |
| Linux | PowerPC 64 LE | ✅ |
| Linux | MIPS | ✅ |
| Linux | s390x | ✅ |

### 2. 协议支持

- **HTTP/1.1**: 完整支持
- **HTTP/2**: 多路复用、头部压缩
- **HTTP/3 (QUIC)**: 基于QUIC的下一代协议
- **WebSocket**: 实时双向通信
- **TCP/UDP**: 原始套接字支持

### 3. Web服务器功能

#### 3.1 内联网页支持

```c
// 创建Web服务器
nl_web_server_t* server = nl_web_create(8080);

// 添加HTML页面
nl_web_add_html(server, "/", "<h1>Hello World</h1>");

// 添加Vue页面
nl_web_add_vue(server, "/app", "<p>{{ message }}</p>");

// 启动服务器
nl_web_start(server);
```

#### 3.2 变量硬编码功能

**新增功能**: 服务器端变量替换，用户即使使用F12无法看到原始变量名。

```c
const char* vars[] = {"username", "user_id"};
const char* values[] = {"张三", "12345"};

nl_web_add_html_with_vars(server, "/profile",
    "<h1>欢迎, {{<var>username</var>}}</h1>\n"
    "<p>用户ID: {{<var>user_id</var>}}</p>",
    vars, values, 2);
```

**输出到客户端**:
```html
<h1>欢迎, 张三</h1>
<p>用户ID: 12345</p>
```

变量格式: `{{<var>变量名</var>}}`

#### 3.3 编码设置

```c
// 设置响应编码（默认为UTF-8）
nl_web_set_encoding(server, "UTF-8");
```

### 4. 预设UI组件

- **Counter**: 计数器组件
- **Dashboard**: 数据面板
- **Form**: 表单组件
- **Todo**: 待办事项列表
- **Chat**: 聊天界面
- **Gallery**: 图片画廊

### 5. 日志系统

```c
// 设置日志级别
nl_log_set_level(NL_LOG_DEBUG);

// 输出日志
nl_log_debug("调试信息");
nl_log_info("一般信息");
nl_log_warn("警告信息");
nl_log_error("错误信息");

// 启用调试模式
nl_debug_enable(1);
```

### 6. 数据解析

- **JSON解析**: 完整的JSON支持
- **TOML解析**: TOML配置文件支持

## 安全特性

- ✅ 空指针检查
- ✅ 缓冲区溢出防护
- ✅ 字符串格式化安全
- ✅ 数组边界检查
- ✅ 内存管理安全