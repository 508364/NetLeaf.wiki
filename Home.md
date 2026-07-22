# NetLeaf v2.2.2

高性能跨平台网络库，支持TCP/UDP/HTTP/HTTP2/HTTP3，以及内联HTML/Vue响应式Web服务器。

## 快速链接

- [快速入门](Quickstart.md)
- [安装指南](Installation.md)
- [功能特性](Features.md)
- [API参考](API-Reference.md)
- [示例代码](Examples.md)
- [问题排查](Troubleshooting.md)
- [扩展库开发](Extension.md) - 第三方扩展库开发指南

## 附加模块

- [Auto-complete](Auto-complete.md) - 自动补全charset和Vue引入
- [Auto-route](Auto-route.md) - 自动路由建议
- [ErrorPage](ErrorPage.md) - 自定义错误页面模板
- [IPC](IPC.md) - 进程间通讯服务
- [LinkAgg](LinkAgg.md) - 同端口链路聚合
- [Lang](Lang.md) - 多语言错误消息
- [Vue](Vue.md) - Vue.js后端支持
- [Extension](Extension.md) - 扩展库开发指南

## 主要特性

- ✅ 跨平台支持（Windows/Linux/macOS）
- ✅ 多架构支持（x86, x64, ARM, ARM64, RISC-V, etc.）
- ✅ HTTP/1.1 + HTTP/2 + HTTP/3 (QUIC)
- ✅ TCP + UDP 套接字
- ✅ WebSocket 支持
- ✅ JSON + TOML 解析
- ✅ 响应式 Web UI（Vue.js）
- ✅ 变量硬编码（服务器端变量替换）
- ✅ 自定义编码设置
- ✅ 完整日志系统
- ✅ 系统信息组件（懒加载）
- ✅ 全局懒加载支持
- ✅ 模块启停功能
- ✅ 多线程优化
- ✅ IPC通讯服务（Windows Named Pipe/Linux Unix Domain Socket）
- ✅ 同端口链路聚合（负载均衡）
- ✅ 统一模块接口
- ✅ 多语言错误消息（无限语言支持）
- ✅ ASan内存检测支持
- ✅ 动态扩展库系统（自动加载）
- ✅ HTTP重定向（301/302运行时切换）
- ✅ 文件热加载（修改外部HTML/Vue/JSON后刷新立即生效）
- ✅ 智能检测（nl_web_add_html/vue/json自动识别URL/文件/静态内容）

## 更新日志

### v2.2.1

**新增功能 - IPC通讯服务:**
- Windows Named Pipe 支持
- Linux Unix Domain Socket 支持
- 服务端监听和客户端连接
- 跨进程数据传输
- 线程安全设计

**新增功能 - 同端口链路聚合:**
- 单端口监听，多后端转发
- 负载均衡策略: Round Robin, Random, Least Connections, Weighted Round Robin
- 支持 HTTP 和 IPC 后端
- 同端口路由聚合

**统一模块接口:**
- 模块信息结构 `nl_module_info_t`
- 模块注册/注销 API
- 模块版本、能力、平台支持查询
- 统一的模块管理 API

**多语言错误消息 (netleaf_lang):**
- 无限语言支持（en_us, zh_cn, ja_jp, ko_kr 等）
- 语言代码格式强制 `xx_xx`（忽略大小写）
- 分开注册语言和错误消息
- 自定义语言代码和错误码注册
- 多文件支持（一个库多个语言文件）
- 多库共享文件（需显示声明）
- 错误码重复检测
- 异步加载支持
- 跨平台：Windows / Linux / macOS

**Bug修复:**
- 修复边缘触发 epoll 循环读取问题
- 修复 socket 双重关闭问题
- 修复内存泄漏问题
- 修复缓冲区溢出问题
- 修复线程安全问题

**性能优化:**
- 启用 LTO 链接时优化
- qsort 替换 bubble sort
- 移除 usleep(100ms) 忙等待，改用 poll
- 添加安全加固编译标志
- 构建系统优化（OBJECT库避免重复编译）

**构建系统更新:**
- CMake选项: `BUILD_IPC`, `BUILD_LINKAGG`
- ASan支持: `BUILD_ASAN`

### v2.2.0

**新增功能 - macOS平台支持:**
- 完整的macOS实现（kqueue事件机制）
- iconv编码转换
- pthread懒加载机制
- sysctl系统信息获取

**新增功能 - Auto-complete模块:**
- 自动补全HTML中缺失的charset和viewport标签
- 自动检测Vue代码并添加CDN引用
- 支持灵活的启用/禁用方式
- 支持单独控制charset和Vue功能

**新增功能 - Auto-route模块:**
- 智能路由匹配（Levenshtein距离算法）
- 多策略评分（路径段匹配、前缀共有、段数相同）
- 404时自动给出路由建议
- 支持通配符模式匹配

**新增功能 - ErrorPage模块:**
- 自定义错误页面模板
- 强制预留变量区域
- 支持条件块
- 可与Auto-route联动显示路由建议

**构建系统更新:**
- CMake选项: `BUILD_AUTOCOMPLETE`, `BUILD_AUTOROUTE`, `BUILD_ERRORPAGE`
- 所有附加模块默认一起构建，共用主库版本号
- macOS交叉编译toolchain支持

### v2.1.6

**新增功能 - 编码动态适配:**
- `nl_web_enable_auto_encoding()` - 启用自动编码协商
- `nl_encoding_convert()` - 编码转换函数
- `nl_encoding_detect()` - 自动检测字符串编码
- `nl_encoding_get_system_default()` - 获取系统默认编码
- 支持UTF-8/GBK/GB2312/GB18030/Big5等8种编码
- 自动解析客户端Accept-Charset请求头
- 运行时自动转码响应内容

**全场景支持:**
- ✅ 控制台输出
- ✅ Web响应
- ✅ HTML页面
- ✅ Vue组件
- ✅ JSON响应
- ✅ TOML响应

**性能优化:**
- ✅ 懒加载机制：功能拉起使用后自动下线，减少内存占用
- ✅ 智能优化：仅对非ASCII字符进行转码，减少性能开销

**编译器修复:**
- 默认使用UTF-8编码编译，解决中文乱码问题

### v2.1.5

**新增功能:**
- `nl_sys_info_get_os_name()` - 获取操作系统名称
- `nl_sys_info_get_architecture()` - 获取系统架构
- `nl_sys_info_get_cpu_model()` - 获取CPU型号
- `nl_sys_info_get_total_ram()` - 获取总内存
- `nl_sys_info_get_runtime_version()` - 获取运行库版本
- `nl_sys_info_set_ram_unit()` - 设置RAM进制（1000/1024）
- `nl_lazy_enable()` - 全局启用/禁用懒加载
- `nl_lazy_preload_module()` - 预加载指定模块
- `nl_lazy_stop_module()` - 停止指定模块并释放资源
- `nl_lazy_set_thread_count()` - 设置线程池大小
- 全局懒加载支持（7个模块）
- RAM进制配置（Linux默认1000，Windows默认1024）
- 多线程优化（默认4线程，可配置1-256）

**安全更新:**
- `nl_web_stop_by_port()` 只能停止本库启动的端口

**[旧版本](../CHANGELOG.md)**

---

**作者**: 508364
**版本**: 2.2.2
**许可**: MIT License