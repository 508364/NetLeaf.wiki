# 快速入门|Quickstart

## 安装

### Windows

```cmd
build.bat          // 默认x64
build.bat x86      // 32位
build.bat arm64    // ARM64
```

### Linux/WSL

```bash
./build.sh         # 默认x64
./build.sh x86     # 32位
./build.sh arm     # ARM
./build.sh arm64   # ARM64
```

### 全架构构建

```bash
# Linux - 自动检测可用交叉编译工具链
./build_all_linux.sh

# Windows
build_all_windows.bat
```

## 第一个示例

```c
#include "netleaf.h"

int main() {
    // 创建Web服务器
    nl_web_server_t* server = nl_web_create(8080);
    
    // 添加页面
    nl_web_add_html(server, "/", "<h1>Hello NetLeaf!</h1>");
    
    // 启动服务器
    nl_web_start(server);
    
    // 保持运行
    while (1) {
#ifdef _WIN32
        Sleep(1000);
#else
        sleep(1);
#endif
    }
    
    return 0;
}
```

## 变量替换示例

```c
#include "netleaf.h"

int main() {
    nl_web_server_t* server = nl_web_create(8080);
    
    // 设置编码
    nl_web_set_encoding(server, "UTF-8");
    
    // 定义变量
    const char* vars[] = {"username", "age"};
    const char* values[] = {"张三", "25"};
    
    // 添加带变量的页面
    nl_web_add_html_with_vars(server, "/profile",
        "<h1>欢迎, {{<var>username</var>}}</h1>\n"
        "<p>年龄: {{<var>age</var>}}</p>",
        vars, values, 2);
    
    nl_web_start(server);
    
    while (1) sleep(1);
    return 0;
}
```

## 输出结果

用户访问 `/profile` 时看到的HTML：

```html
<h1>欢迎, 张三</h1>
<p>年龄: 25</p>
```

**注意**: 变量在服务器端已被硬编码替换，用户使用F12开发者工具看不到原始变量名。

## Vue.js支持

```c
#include "netleaf.h"

int main() {
    nl_web_server_t* server = nl_web_create(8080);
    
    nl_web_add_vue(server, "/app", 
        "<div>\n"
        "  <h1>{{ message }}</h1>\n"
        "  <button @click=\"count++\">点击: {{ count }}</button>\n"
        "</div>");
    
    nl_web_start(server);
    
    while (1) sleep(1);
    return 0;
}
```