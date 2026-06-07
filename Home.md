# NetLeaf v2.1.0

高性能跨平台网络库，支持TCP/UDP/HTTP/HTTP2/HTTP3，以及内联HTML/Vue响应式Web服务器。

## 快速链接

- [快速入门](Quickstart.md)
- [安装指南](Installation.md)
- [功能特性](Features.md)
- [API参考](API-Reference.md)
- [示例代码](Examples.md)
- [问题排查](Troubleshooting.md)
- [贡献指南](Contributing.md)

## 主要特性

- ✅ 跨平台支持（Windows/Linux）
- ✅ 多架构支持（x86, x64, ARM, ARM64, RISC-V, etc.）
- ✅ HTTP/1.1 + HTTP/2 + HTTP/3 (QUIC)
- ✅ TCP + UDP 套接字
- ✅ WebSocket 支持
- ✅ JSON + TOML 解析
- ✅ 响应式 Web UI（Vue.js）
- ✅ 变量硬编码（服务器端变量替换）
- ✅ 自定义编码设置
- ✅ 完整日志系统

## 更新日志

### v2.1.0 (2024-01-15)

**新增功能:**
- 内联网页变量替换功能
- 服务器端变量硬编码（用户F12看不到原始变量名）
- `nl_web_set_encoding()` - 设置响应编码
- `nl_web_add_html_with_vars()` - 带变量的HTML页面
- `nl_web_add_vue_with_vars()` - 带变量的Vue页面
- 自动检测交叉编译工具链
- 增强的日志系统

**安全更新:**
- 完善的空指针检查
- 缓冲区溢出防护
- 字符串格式化安全

---

**作者**: 508364  
**版本**: 2.1.0  
**许可**: MIT License