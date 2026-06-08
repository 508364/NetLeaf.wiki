# 功能特性|Features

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

### 7. 系统信息组件（懒加载）

获取非敏感的系统信息，采用懒加载机制。

```c
#include "netleaf.h"

int main() {
    // 获取系统信息（首次调用时懒加载）
    const char* os_name = nl_sys_info_get_os_name();
    const char* arch = nl_sys_info_get_architecture();
    const char* cpu = nl_sys_info_get_cpu_model();
    int64_t ram = nl_sys_info_get_total_ram();
    const char* runtime = nl_sys_info_get_runtime_version();
    
    printf("OS: %s\n", os_name);
    printf("Architecture: %s\n", arch);
    printf("CPU: %s\n", cpu);
    printf("Total RAM: %lld bytes\n", (long long)ram);
    printf("Runtime: %s\n", runtime);
    
    return 0;
}
```

**RAM进制配置:**
- `NL_RAM_UNIT_DECIMAL (1000)`: Linux默认，符合SI标准
- `NL_RAM_UNIT_BINARY (1024)`: Windows默认，传统二进制

### 8. 全局懒加载

所有组件支持懒加载机制，仅在首次使用时加载。

```c
#include "netleaf.h"

int main() {
    // 预加载特定模块
    nl_lazy_preload_module(NL_LAZY_MODULE_HTTP);
    
    // 检查模块状态
    if (nl_lazy_is_module_loaded(NL_LAZY_MODULE_HTTP)) {
        printf("HTTP模块已加载\n");
    }
    
    // 停止模块释放资源
    nl_lazy_stop_module(NL_LAZY_MODULE_HTTP);
    
    return 0;
}
```

**支持懒加载的模块:**
- `NL_LAZY_MODULE_HTTP` - HTTP服务器
- `NL_LAZY_MODULE_WEBSOCKET` - WebSocket
- `NL_LAZY_MODULE_TCP` - TCP通信
- `NL_LAZY_MODULE_UDP` - UDP通信
- `NL_LAZY_MODULE_TOML` - TOML解析
- `NL_LAZY_MODULE_JSON` - JSON解析
- `NL_LAZY_MODULE_SYSINFO` - 系统信息

### 9. 多线程优化

```c
// 设置线程池大小（1-256）
nl_lazy_set_thread_count(8);

// 获取当前线程池大小
int threads = nl_lazy_get_thread_count();
```

**线程池建议:**
- **IO密集型**: 推荐设置较大线程数（如CPU核心数的2倍）
- **CPU密集型**: 推荐设置为CPU核心数

## 安全特性

- ✅ 空指针检查
- ✅ 缓冲区溢出防护
- ✅ 字符串格式化安全
- ✅ 数组边界检查
- ✅ 内存管理安全
- ✅ 只能停止本库启动的端口