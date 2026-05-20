# ZhuLong - 烛龙终端安全工具箱

> 🐉 便携式 | 静态编译 | 零依赖 | 纯 Win32 API

ZhuLong（烛龙）是一款面向安全研究人员的终端安全分析工具箱，提供 PE 文件结构分析、内存异常扫描、AES-256 数据加解密、进程行为监控四大核心能力。所有模块均为纯 C++ 实现，静态链接，单文件可执行，无需安装任何运行时环境。

---

## 📦 功能模块

### 1. PE 文件结构分析 (`pe`)

深度解析 PE 文件的内部结构，快速识别可疑特征。

**支持解析的内容：**

| 结构 | 说明 |
|------|------|
| DOS Header | MZ 签名验证、`e_lfanew` 偏移 |
| NT Header | PE 签名、PE32/PE32+ 自动识别 |
| File Header | 机器类型（x86/x64/ARM64）、节区数量、时间戳、文件特征 |
| Optional Header | 链接器版本、映像大小、入口点、子系统类型、DLL 特征（ASLR/DEP/CFG 等） |
| Section Headers | 所有节区名称、虚拟地址、大小、原始偏移、内存属性（R/W/X） |
| Import Table | 按 DLL 分组列出所有导入函数，支持按序号导入 |
| Export Table | 导出函数名称、序号、RVA 地址 |

**典型用途：**
- 🔴 快速鉴别可疑文件（异常入口点、可写代码段、注入相关 API 导入）
- 🟢 分析自己的产品是否意外导出敏感符号
- 🟡 判断文件架构（32/64 位）、子系统类型（GUI/控制台）

### 2. 内存异常扫描 (`memscan`)

扫描进程的虚拟内存空间，检测异常内存页属性。

**检测逻辑：**

| 内存属性 | 风险等级 | 说明 |
|----------|----------|------|
| RWX（可读可写可执行） | 🔴 高危 | 正常程序几乎不会使用，常见于 shellcode 注入 |
| RX + 未映射文件 | 🟡 可疑 | 可执行但无对应磁盘文件，可能是反射式加载 |
| 大块私有可执行内存 | 🟡 可疑 | 可能是动态生成的代码 |

### 3. AES-256-CBC 加解密 (`aes`)

自研 AES-256 算法实现，CBC 模式，PKCS7 填充，避免第三方加密库特征。

| 参数 | 值 |
|------|-----|
| 算法 | AES-256 |
| 模式 | CBC（密码分组链接） |
| 填充 | PKCS7 |
| 密钥派生 | SHA-256(用户密码) → 256-bit 密钥 |
| IV 生成 | 随机 16 字节，存储在密文头部 |

### 4. 进程行为监控 (`procmon`)

监控指定进程的运行时行为，包括 DLL 加载、线程创建、内存分配。

---

## 🚀 使用方法

### 控制台版

```cmd
ZhuLong.exe pe C:\Windows\notepad.exe
ZhuLong.exe memscan 0
ZhuLong.exe aes enc secret.txt MySecretKey123
ZhuLong.exe procmon 5678 30
ZhuLong.exe about
```

### GUI 版

双击 `ZhuLongGUI.exe` 启动，在底部输入框输入命令参数，点击「运行」。

---

## 📁 目录结构

```
ZhuLong/
├── build/
│   ├── ZhuLong.exe        # 控制台版
│   └── ZhuLongGUI.exe     # GUI 版 (带龙焰图标)
├── src/
│   ├── main.cpp           # 控制台入口
│   ├── gui_main.cpp       # GUI 入口
│   ├── pe_analyzer.cpp/h  # PE 分析
│   ├── mem_scanner.cpp/h  # 内存扫描
│   ├── aes_crypto.cpp/h   # AES 加解密
│   ├── proc_monitor.cpp/h # 进程监控
│   └── zhulong.ico        # 龙焰图标
├── build_gui.ps1          # 一键编译脚本
└── README.md              # 本文档
```

---

## 🔧 编译

```powershell
powershell -ExecutionPolicy Bypass -File build_gui.ps1
```

需要 Visual Studio 2022 BuildTools (x64)。编译产物输出到 `build/` 目录。

---

## 🐉 Logo

烛龙使用龙焰图标作为品牌标识（`src/zhulong.ico`），已集成到 GUI 窗口标题栏和任务栏图标。

---

## ⚠️ 许可与免责

- 本工具**仅限安全研究与授权测试使用**
- 使用本工具对未授权目标进行扫描或分析属于违法行为
- 请遵守当地法律法规，确保在授权范围内使用
