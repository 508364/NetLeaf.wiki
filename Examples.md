# 示例代码|Examples

## 1. 基本Web服务器

```c
#include "netleaf.h"

int main() {
    nl_web_server_t* server = nl_web_create(8080);
    nl_web_add_html(server, "/", "<h1>Hello World</h1>");
    nl_web_start(server);
    
    while (1) sleep(1);
    return 0;
}
```

## 2. 变量硬编码

```c
#include "netleaf.h"

int main() {
    nl_web_server_t* server = nl_web_create(8080);
    
    // 设置UTF-8编码
    nl_web_set_encoding(server, "UTF-8");
    
    // 用户信息
    const char* vars[] = {"name", "user_id", "role"};
    const char* values[] = {"张三", "1001", "管理员"};
    
    nl_web_add_html_with_vars(server, "/user",
        "<!DOCTYPE html>\n"
        "<html>\n"
        "<head><title>用户资料</title></head>\n"
        "<body>\n"
        "  <h1>{{<var>name</var>}}</h1>\n"
        "  <p>ID: {{<var>user_id</var>}}</p>\n"
        "  <p>角色: {{<var>role</var>}}</p>\n"
        "</body></html>",
        vars, values, 3);
    
    nl_web_start(server);
    while (1) sleep(1);
    return 0;
}
```

## 3. Vue页面带变量

```c
#include "netleaf.h"

int main() {
    nl_web_server_t* server = nl_web_create(8080);
    
    const char* vars[] = {"company", "year"};
    const char* values[] = {"NetLeaf科技", "2024"};
    
    nl_web_add_vue_with_vars(server, "/dashboard",
        "<h1>{{<var>company</var>}} - 管理面板</h1>\n"
        "<p>年份: {{<var>year</var>}}</p>\n"
        "<div class=\"counter\">\n"
        "  <button @click=\"count++\">+</button>\n"
        "  <span>{{ count }}</span>\n"
        "  <button @click=\"count--\">-</button>\n"
        "</div>",
        vars, values, 2);
    
    nl_web_start(server);
    while (1) sleep(1);
    return 0;
}
```

## 4. 日志系统

```c
#include "netleaf.h"

int main() {
    // 启用调试模式
    nl_debug_enable(1);
    
    // 输出日志
    nl_log_debug("调试信息 - 服务器启动");
    nl_log_info("一般信息 - 配置加载成功");
    nl_log_warn("警告 - 内存使用率偏高");
    nl_log_error("错误 - 连接失败");
    
    return 0;
}
```

## 5. 预设UI组件

```c
#include "netleaf.h"

int main() {
    nl_web_server_t* server = nl_web_create(8080);
    
    // 添加计数器
    nl_web_add_counter(server, "/counter", "点击计数器");
    
    // 添加数据面板
    nl_web_add_dashboard(server, "/dashboard", "数据分析");
    
    // 添加表单
    const char* fields[] = {"name", "email", "message"};
    nl_web_add_form(server, "/contact", "联系我们", fields, 3);
    
    // 添加待办列表
    nl_web_add_todo(server, "/todo", "待办事项");
    
    nl_web_start(server);
    while (1) sleep(1);
    return 0;
}
```

## 6. 快捷函数

```c
#include "netleaf.h"

int main() {
    // 一行代码启动服务器
    nl_serve_dashboard(8080, "我的面板");
    
    return 0;
}
```

## 7. 编码动态适配（v2.1.6新增）

```c
#include "netleaf.h"

int main() {
    // 创建服务器
    nl_web_server_t* server = nl_web_create(8080);
    
    // 启用自动编码协商（见人说人话，见鬼说鬼话）
    nl_web_enable_auto_encoding(server, 1);
    
    // 设置回退编码（客户端未指定时使用）
    nl_web_set_fallback_encoding(server, "UTF-8");
    
    // 添加页面（内部始终使用UTF-8）
    nl_web_add_html(server, "/", "<h1>你好，世界！</h1>");
    
    // 添加JSON响应（自动转码）
    nl_web_add_json(server, "/api/data", "{\"message\": \"你好世界\"}");
    
    // 服务器会自动根据客户端Accept-Charset头转换编码
    // 例如：GBK客户端会收到GBK编码的响应
    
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

## 8. 编码转换

```c
#include "netleaf.h"
#include <stdio.h>

int main() {
    const char* utf8_str = "你好世界";
    
    // UTF-8转GBK
    char* gbk_str = nl_encoding_convert(utf8_str, strlen(utf8_str), "UTF-8", "GBK");
    printf("GBK: %s\n", gbk_str);
    free(gbk_str);
    
    // 自动检测编码
    const char* detected = nl_encoding_detect(utf8_str, strlen(utf8_str));
    printf("检测到编码: %s\n", detected);
    
    // 获取系统默认编码
    const char* sys_enc = nl_encoding_get_system_default();
    printf("系统默认编码: %s\n", sys_enc);
    
    return 0;
}
```