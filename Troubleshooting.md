# 问题排查|Troubleshooting

## 常见问题

### 1. 编译错误

**问题**: 找不到编译器

**解决方案**:
- Windows: 在 Visual Studio Developer Command Prompt 中运行
- Linux: 安装 build-essential 和 cmake

```bash
sudo apt install build-essential cmake
```

### 2. 端口被占用

**问题**: `bind: Address already in use`

**解决方案**:
- 更换端口号
- 关闭占用该端口的进程

```bash
# Linux/Mac
lsof -i :8080
kill -9 <PID>

# Windows
netstat -ano | findstr :8080
taskkill /F /PID <PID>
```

### 3. 变量未替换

**问题**: 页面显示 `{{<var>xxx</var>}}` 而不是实际值

**解决方案**:
- 确保使用 `nl_web_add_html_with_vars` 或 `nl_web_add_vue_with_vars`
- 检查变量名是否匹配
- 确保变量数组和值数组长度一致

### 4. 编码问题

**问题**: 中文显示乱码

**解决方案**:
```c
// 设置响应编码为UTF-8
nl_web_set_encoding(server, "UTF-8");
```

### 5. 交叉编译失败

**问题**: 找不到交叉编译工具链

**解决方案**:
```bash
# 安装交叉编译工具链
sudo apt install gcc-aarch64-linux-gnu gcc-arm-linux-gnueabihf gcc-riscv64-linux-gnu
```

### 6. 内存泄漏

**问题**: 长时间运行内存增长

**解决方案**:
- 使用 `nl_web_destroy` 释放服务器资源
- 使用 `nl_json_destroy` 释放JSON对象

### 7. 日志不显示

**问题**: 调试日志看不到输出

**解决方案**:
```c
// 设置日志级别为DEBUG
nl_log_set_level(NL_LOG_DEBUG);

// 或启用调试模式
nl_debug_enable(1);
```

## 调试技巧

### 启用调试模式

```c
#include "netleaf.h"

int main() {
    // 启用调试模式
    nl_debug_enable(1);
    
    // 创建服务器
    nl_web_server_t* server = nl_web_create(8080);
    
    // 启动服务器
    nl_web_start(server);
    
    while (1) sleep(1);
    return 0;
}
```

### 自定义日志回调

```c
void my_log_callback(nl_log_level_t level, const char* msg, void* user_data) {
    const char* levels[] = {"DEBUG", "INFO", "WARN", "ERROR"};
    printf("[%s] %s\n", levels[level], msg);
}

int main() {
    nl_log_set_callback(my_log_callback, NULL);
    // ...
}
```

## 支持

如果您遇到问题，请检查：
1. 是否安装了必要的依赖
2. 是否使用正确的构建命令
3. 是否有足够的权限

## 报告问题

请提供以下信息：
- 操作系统版本
- 编译命令
- 错误日志
- 代码示例

### 8. musl 构建失败或测试异常

**问题**: 使用 `musl-gcc` 构建时找不到 `timeval`、`fd_set` 或链接报 `__getauxval`

**解决方案**:
- 安装 `musl-tools`：`sudo apt install musl-tools`
- 使用 CMake 配置：`cmake -B build-musl -DCMAKE_C_COMPILER=musl-gcc -DCMAKE_BUILD_TYPE=Release -DBUILD_TESTS=ON`
- Linux ARM64 下 CMake 会自动添加 `-mno-outline-atomics`，避免 Ubuntu `musl-gcc` 链接 glibc 目标 `libgcc` 的 `lse-init.o` 引用 `__getauxval`
- 若仍失败，请确认使用的是系统提供的 `musl-gcc` 且未混用手工 `CFLAGS`

### 9. chunked 上传返回 400 或连接被关闭

**问题**: 客户端发送 `Transfer-Encoding: chunked` 或同时发送 `Content-Length` 与 `Transfer-Encoding` 时收到 400

**解决方案**:
- `Content-Length` 与任意 `Transfer-Encoding` 同现会被拒绝并关闭连接，这是防请求走私的安全行为
- 仅接受 HTTP/1.1 单一 `Transfer-Encoding: chunked`；重复 TE、编码链、块扩展和 Trailer 尾字段不支持
- 分块请求体采用有界缓冲：legacy/Web 事件引擎上限约 8 KiB；需要较大上传时使用 nlh 明文/TLS 接口，默认上限 64 MiB
- 等待响应后再复用连接，不要在零长度终止块之后紧接着发送下一个请求
