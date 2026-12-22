# 安装指南 | Installation

本页面提供 NetLeaf 在各平台上的详细安装说明。

---

## 目录 | Table of Contents

- [Windows 安装](#windows-安装)
- [Linux 安装](#linux-安装)
- [macOS 安装](#macos-安装)
- [TLS/SSL 构建](#tlsssl-构建)
- [MQTT 构建](#mqtt-构建)
- [集成到项目](#集成到项目)
- [验证安装](#验证安装)

---

## Windows 安装

### 系统要求 | System Requirements

- **操作系统**: Windows 10 1809+, Windows 11, Windows Server 2019+
- **编译器**: MSYS2/MinGW-w64 或 LLVM-MinGW（MSVC 已移除）
- **构建工具**: CMake 3.20 或更高版本
- **架构支持**: x86 (Win32), x64, ARM64

### 安装步骤 | Installation Steps

#### 1. 安装 MinGW 工具链

安装 [MSYS2](https://www.msys2.org/) 的 MinGW-w64 工具链，或使用 LLVM-MinGW。将编译器 bin 目录加入 `PATH`。

#### 2. 安装 CMake

下载并安装 [CMake](https://cmake.org/download/)，或使用 MSYS2 提供的 CMake。

#### 3. 克隆项目 | Clone the Repository

```powershell
git clone https://github.com/508364/NetLeaf.git
cd NetLeaf
```

#### 4. 构建项目 | Build the Project

**方式一：使用批处理脚本 (推荐)**

```powershell
# 构建所有架构 (x86, x64, ARM64)
.\build_all-Clang.bat all

# 或构建单个架构
.\build_all-Clang.bat x64
.\build_all-Clang.bat x86
.\build_all-Clang.bat arm64
```

**方式二：手动 CMake**

```powershell
cmake -B build -G "MinGW Makefiles" ^
    -DCMAKE_C_COMPILER=x86_64-w64-mingw32-clang.exe ^
    -DCMAKE_MAKE_PROGRAM=C:\msys64\mingw64\bin\make.exe ^
    -DBUILD_TESTS=ON
cmake --build build --config Release
ctest --test-dir build --output-on-failure
```

---

## Linux 安装

### 系统要求 | System Requirements

- **操作系统**: Ubuntu 20.04+, Debian 11+, CentOS 8+, 或其他现代 Linux 发行版
- **编译器**: GCC 8+ 或 Clang 10+
- **构建工具**: CMake 3.20+, Make
- **C 库**: glibc（默认）或 musl libc
- **架构支持**: x64, ARM64 等

### 安装步骤 | Installation Steps

#### 1. 安装依赖 | Install Dependencies

**Ubuntu/Debian:**
```bash
sudo apt update
sudo apt install -y build-essential cmake git
# 可选：musl 构建工具
sudo apt install -y musl-tools
```

**CentOS/RHEL:**
```bash
sudo yum install -y gcc gcc-c++ make cmake git
```

#### 2. 克隆项目 | Clone the Repository

```bash
git clone https://github.com/508364/NetLeaf.git
cd NetLeaf
```

#### 3. 构建项目 | Build the Project

**方式一：使用 Shell 脚本**

```bash
chmod +x build_all.sh
./build_all.sh
```

**方式二：手动 CMake（glibc）**

```bash
cmake -B build -DCMAKE_BUILD_TYPE=Release -DBUILD_TESTS=ON
cmake --build build -j
ctest --test-dir build --output-on-failure
```

**方式三：手动 CMake（musl）**

```bash
cmake -B build-musl -DCMAKE_C_COMPILER=musl-gcc \
      -DCMAKE_BUILD_TYPE=Release -DBUILD_TESTS=ON
cmake --build build-musl -j
ctest --test-dir build-musl --output-on-failure
```

在 Linux ARM64 非 glibc 环境下，CMake 会自动检测并添加 `-mno-outline-atomics`，用于避免 Ubuntu `musl-gcc` 链接 glibc 目标 `libgcc` 时的 `__getauxval` 依赖，无需手工传参。

**使用 WSL (Windows Subsystem for Linux):**

```powershell
.\build_wsl.sh
```

---

## macOS 安装

### 系统要求 | System Requirements

- **操作系统**: macOS 10.15+ (Catalina or later)
- **编译器**: Xcode 12+ 或 osxcross (交叉编译)
- **构建工具**: CMake 3.15+
- **架构支持**: x64, ARM64 (Apple Silicon)

### 安装步骤 | Installation Steps

#### 方式一：使用 osxcross 交叉编译 (推荐)

在 Linux/WSL 环境下使用 osxcross 工具链进行交叉编译：

```bash
# 确保 osxcross 已安装
# 参考: https://github.com/tpoechtrager/osxcross

# 构建所有 macOS 架构
chmod +x build_macos.sh
./build_macos.sh
```

#### 方式二：直接在 macOS 上构建

```bash
# 安装 Xcode 命令行工具
xcode-select --install

# 安装 Homebrew (如果未安装)
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# 安装 CMake
brew install cmake

# 构建项目
mkdir build_macos
cd build_macos
cmake ..
make -j$(sysctl -n hw.ncpu)
```

### 注意事项 | Notes

- **IPC 模块**: macOS 使用 TCP 回环实现，可用
- **LinkAgg 模块**: macOS 可用（依赖 IPC）
- **Vue 模块**: 完全支持
- **其他模块**: 完全支持

---

## TLS/SSL 构建

### 系统要求 | System Requirements

- **mbedTLS**: 已内置于 `third-party/mbedtls/` 目录
- **编译器**: 支持 C99 标准的编译器
- **可选依赖**: OpenSSL (仅在使用外部 TLS 库时需要)

### 构建 TLS 扩展

TLS 拆分为两个独立扩展，按需启用：

| 选项 | 默认 | 产物 | mbedTLS | 协议 |
|------|------|------|---------|------|
| `BUILD_TLS3` | ON | `netleaf_tls3` | 3.x | TLS 1.2 / 1.3 |
| `BUILD_TLS` | OFF | `netleaf_tls2` | 2.28.10 LTS | TLS 1.0 ~ 1.3 |

```powershell
# 同时构建两套 TLS 扩展
mkdir build_with_tls
cd build_with_tls
cmake .. -DBUILD_TLS3=ON -DBUILD_TLS=ON -DBUILD_MQTT=ON
cmake --build . --config Release
```

### 构建输出

编译完成后，将生成以下文件：

| 文件 | 说明 |
|------|------|
| `netleaf_tls3.dll` / `libnetleaf_tls3.so` / `libnetleaf_tls3.dylib` | TLS3 扩展（mbedTLS 3.x，默认启用） |
| `netleaf_tls2.dll` / `libnetleaf_tls2.so` / `libnetleaf_tls2.dylib` | TLS2 扩展（mbedTLS 2.28.10，`BUILD_TLS=ON`） |
| `netleaf_mqtt.dll` (Windows) | MQTT 客户端模块（`BUILD_TLS=ON` 时附带 MQTT over TLS） |
| `libnetleaf_mqtt.so` (Linux) | MQTT 客户端模块（含 TLS） |
| `libnetleaf_mqtt.dylib` (macOS) | MQTT 客户端模块（含 TLS） |

> MQTT / MQTT 服务端的 TLS 支持跟随 `BUILD_TLS`（内部链接 `netleaf_tls2` + mbedTLS 2.28.10）。

---

## MQTT 构建

### 基础构建（不含 TLS）

```powershell
# 仅构建 MQTT 核心功能
mkdir build_mqtt_no_tls
cd build_mqtt_no_tls
cmake .. -DBUILD_MQTT=ON -DBUILD_TLS=OFF
cmake --build . --config Release
```

### 完整构建（含 TLS）

```powershell
# 构建 MQTT + TLS 完整版本
mkdir build_mqtt_full
cd build_mqtt_full
cmake .. -DBUILD_MQTT=ON -DBUILD_TLS=ON
cmake --build . --config Release
```

### 构建选项说明

| 选项 | 默认值 | 说明 |
|------|--------|------|
| `BUILD_MQTT` | ON | 构建 MQTT 客户端模块 |
| `BUILD_TLS` | OFF | 构建 TLS/SSL 加密扩展（MQTT 会依赖此选项） |
| `BUILD_TESTING` | ON | 构建测试程序 |
| `BUILD_EXAMPLES` | ON | 构建示例程序 |

---

## 集成到项目 | Integrate into Your Project

### 使用 CMake (推荐)

将 NetLeaf 作为子模块或复制到您的项目中，然后在您的 `CMakeLists.txt` 中添加：

```cmake
# 添加 NetLeaf 子目录
add_subdirectory(path/to/NetLeaf)

# 链接到您的目标（使用动态库）
target_link_libraries(your_target PRIVATE netleaf_core)
```

### 直接链接库文件

构建 NetLeaf 后，将以下文件添加到您的项目中：

| 平台 | 包含目录 | 动态库文件 |
|------|---------|-----------|
| Windows x64 | `include/` | `build_x64/bin/Release/netleaf.dll` |
| Windows x86 | `include/` | `build_x86/bin/Release/netleaf.dll` |
| Windows ARM64 | `include/` | `build_arm64/bin/Release/netleaf.dll` |
| Linux x64 | `include/` | `build_linux/bin/libnetleaf.so` |
| macOS x64 | `include/` | `build_macos_x64/bin/libnetleaf.dylib` |
| macOS ARM64 | `include/` | `build_macos_arm64/bin/libnetleaf.dylib` |

---

## 验证安装 | Verify Installation

### 运行测试 | Run Tests

构建完成后，运行简单服务器验证：

```powershell
# Windows
cd build_x64
.\bin\Release\simple_server.exe

# Linux
cd build_wsl
./bin/simple_server

# macOS
cd build_macos_x64
./bin/simple_server
```

访问 http://localhost:8080 确认服务器正常运行。

### 编译您的第一个程序 | Compile Your First Program

创建一个简单的测试文件 `test.c`：

```c
#include "netleaf.h"
#include <stdio.h>

int main() {
    nl_web_server_t* server = nl_web_create(8080);
    if (!server) {
        printf("Failed to create server\n");
        return 1;
    }
    
    nl_web_add_html(server, "/", "<h1>Hello NetLeaf!</h1>");
    
    printf("Server running on http://localhost:8080\n");
    nl_web_start(server);
    
    // 事件循环
    while (1) {
        nl_modules_tick();
    }
    
    nl_web_destroy(server);
    nl_modules_shutdown();
    return 0;
}
```

编译并运行：

**Windows (MSVC):**
```powershell
cl test.c /I include /link build_x64/lib/Release/netleaf.lib
.\test.exe
```

**Linux (GCC):**
```bash
gcc test.c -I include -L build_wsl/lib -lnetleaf -o test
./test
```

---

## 常见问题 | FAQ

### Q: 构建时提示找不到 CMake？
**A:** 确保 CMake 已安装并添加到系统 PATH 环境变量中。

### Q: Linux 上编译错误提示缺少头文件？
**A:** 确保安装了完整的 build-essential 或开发工具包。

### Q: 如何使用调试版本？
**A:** 将 CMake 构建配置改为 Debug：
```powershell
cmake --build . --config Debug
```

---

[返回主页](./Home)
