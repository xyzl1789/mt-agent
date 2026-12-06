<p align="center">
  <img src="assets/icon.png" width="108" alt="MT Agent Icon" />
</p>

<h1 align="center">MT Agent · MT 智能体</h1>

<p align="center">
  <strong>原生 iOS / iPadOS AI 工程工作站、按需工具链与真机逆向协作中枢</strong>
</p>

<p align="center">
  从原生项目工作区、多子代理协同、Git / GitHub 源码管理与按需编译工具链，<br>
  到 Mach-O 静态逆向分析、MCP / Skills / Plugins 生态扩展与 MT 真机动态调试联动，<br>
  让一台 iPhone 或 iPad 独立跑通理解、编码、编译、逆向与真机验证的完整工程闭环。
</p>

<p align="center">
  <a href="https://github.com/susu123oss/MT-Agent/releases/latest"><img alt="Latest Release" src="https://img.shields.io/github/v/release/susu123oss/MT-Agent?style=flat-square&label=Latest%20Release&color=0A84FF"></a>
  <img alt="iOS 15+" src="https://img.shields.io/badge/iOS-15.0%2B-111827?style=flat-square&logo=apple">
  <img alt="Architecture" src="https://img.shields.io/badge/Arch-arm64%20%7C%20arm64e-5E5CE6?style=flat-square">
  <img alt="Environment" src="https://img.shields.io/badge/Install-TrollStore%20%7C%20Rootless%20%7C%20RootHide%20%7C%20Rootful-2563EB?style=flat-square">
  <img alt="UI Language" src="https://img.shields.io/badge/UI-%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-34C759?style=flat-square">
  <img alt="与 Google Gemini 联合开发" src="https://img.shields.io/badge/Co--Built%20with-Google%20Gemini-4285F4?style=flat-square&logo=googlegemini&logoColor=white">
</p>

<p align="center">
  <a href="./README.md">English</a> · <strong>简体中文</strong>
</p>

<p align="center">
  <a href="#下载与安装">下载安装</a> ·
  <a href="#mt-智能体是什么">产品定位</a> ·
  <a href="#核心能力详解">核心能力</a> ·
  <a href="#典型工程工作流">典型工作流</a> ·
  <a href="#能力感知型-runtime-工具链中心">Runtime 中心</a> ·
  <a href="#静态逆向分析与-mt-真机动态调试联动">MT 真机联动</a> ·
  <a href="#兼容性与运行边界">兼容性</a> ·
  <a href="#循序渐进使用建议">使用建议</a> ·
  <a href="#mt-家族工具生态">家族生态</a>
</p>

> [!NOTE]
> **MT Agent（MT 智能体）** 是面向移动端的通用 AI 软件工程与逆向分析工作站，仅用于项目开发、构建自动化、逆向工程学习与已获授权的技术测试。实际可调用的工具链能力会根据当前 iOS 版本、安装环境与已启用组件动态匹配。

---

## 下载与安装

请从本仓库 [**GitHub Releases**](https://github.com/susu123oss/MT-Agent/releases) 下载与你当前设备环境匹配的安装包（往期版本归档与中英双语更新日志均在 Releases 页面维护）：

<p align="center">
  <a href="https://github.com/susu123oss/MT-Agent/releases/latest"><strong>⬇ 前往下载最新版本</strong></a>
</p>

| 环境类型 | 对应安装包 / 环境标识 | 支持系统范围 | 代表工具（按真实生态归类） | 环境特点与选包说明 |
| :--- | :--- | :--- | :--- | :--- |
| **巨魔免越狱**<br>（TrollStore） | `MT-Agent-*-Lite.tipa`<br>`arm64` 独立应用 | `iOS 15.0 – 16.6.1`<br>`16.7 RC` / `17.0` | • **TrollStore** / **TrollStore 2**<br>• *含仅装 **Bootstrap / Serotonin / NathanLR** 半越狱的设备* | 利用 CoreTrust 永久签名直装，无需完整越狱；未越狱或使用各类半越狱工具的设备均优先推荐安装此包。 |
| **无根越狱**<br>（Rootless） | `MT-Agent-*-rootless.deb`<br>`iphoneos-arm64`（`/var/jb`） | `iOS 15.0` 及以上 | • **Dopamine**（原版无根）<br>• **palera1n（Rootless）** / **meowbrek2**<br>• **XinaA15 v2** / **Fugu15 Max** | iOS 15+ 主流标准越狱；不改动系统密封根分区（SSV），越狱文件独立存放在 `/var/jb` 下，兼顾完整权限与系统稳定。 |
| **隐根越狱**<br>（RootHide） | `MT-Agent-*-roothide.deb`<br>`iphoneos-arm64e`（`.jbroot`） | `iOS 15.0` 及以上<br>（`arm64e` 设备） | • **Dopamine (RootHide)**<br>• **Relaxin** / **Relaxin Lite** | 基于随机化 `.jbroot` 路径隔离越狱文件，原生隐藏越狱环境以规避应用检测，需安装 `iphoneos-arm64e` 专用包。 |
| **有根越狱**<br>（Rootful） | `MT-Agent-*-rootful.deb`<br>传统有根路径（`/Applications`） | `iOS 15.0` 及以上<br>（如 `palera1n` FakeFS 模式） | • **palera1n（Rootful / FakeFS）** | 传统有根打包规范（包标识为 `iphoneos-arm`），通过 Sileo / Cydia / Zebra 安装。 |

> [!IMPORTANT]
> - **快速选包对照**：没越狱装了巨魔（或使用 `Bootstrap` / `Serotonin` / `NathanLR` 半越狱）选 **`-Lite.tipa`**；原版无根 `Dopamine` / `palera1n` / `XinaA15 v2` 选 **`-rootless.deb`**；隐根越狱 `Dopamine (RootHide)` / `Relaxin`（包管理器显示 `iphoneos-arm64e`）选 **`-roothide.deb`**；FakeFS 有根环境选 **`-rootful.deb`**。请勿跨环境混装。
> - **关于 Lite 轻量架构**：正式发行默认采用 **Lite** 形态，安装包体积轻巧、日常更新迅速；大型编译与逆向环境（`Codex Runtime`、`Node.js`、`Python`、`Theos`、`ReverseTools` 等）均在应用内 **Runtime 中心** 按需一键下载校验，且升级主应用时已安装的 Runtime 环境完整保留。

---

## MT 智能体是什么

移动端常见的聊天工具大多停留在「复制代码片段 → 获取文字回答 → 回到电脑手动操作」。**MT 智能体**把完整的 Codex 自主工程代理直接放进 iPhone / iPad 的本地工作区里：

| 阶段 | 核心目标 | MT 智能体提供的技术手段 |
| :--- | :--- | :--- |
| **1. 理解现场** | 围绕真实工程上下文工作 | 跨文件源码检索、崩溃日志与图片附件读取、Git 变更感知，以及按工作区隔离的持久化 **项目记忆** |
| **2. 规划与并行** | 拆解大型跨模块任务 | 交互式任务计划、实时待办进度追踪、运行中排队消息引导与编辑，以及多 **子代理（Subagents）** 并行调研 |
| **3. 编码与构建** | 在手机端直接产出可用包体 | 原地修改源码，调用 `Theos / CMake / Ninja / Node.js / Python` 完成本机编译、代码保护配置与 `.deb / .tipa` 打包 |
| **4. 静态逆向** | 理清陌生二进制内部结构 | 内置 `ReverseTools`（`radare2` 与 Mach-O / ObjC / Swift / 签名权限 / 注入工具），自动暂存大体积目标并保护上下文 |
| **5. 真机动态验证** | 结合运行态事实定位根因 | 通过原生 **MCP** 直连 [**MT 内存工具**](https://github.com/susu123oss/MemoryToolkit-Release)（`53` 个实时工具），联动内存、符号树、断点、寄存器与 ARM64 反汇编 |
| **6. 版本与交付** | 闭环代码提交与产物分享 | 内置可视化 Git 暂存与 Diff 审查、统一 GitHub 账号凭据管理、远端推送拉取及安装包一键分享 |

整条链路贯通后，一台随身携带的 iPhone 或 iPad 就能承担从代码维护、故障排查到二进制分析与打包交付的完整工程工作。

---

## 核心能力详解

### 1. 原生项目工作区、计划编排与多子代理协作

- **专为触屏设计的原生交互**：流式 Markdown 渲染、可折叠工具执行与思考过程卡片、实时上下文容量仪表盘、相机拍摄与剪贴板图片直接粘贴，以及系统分享面板（Share Sheet）文件导入。
- **排队消息引导与无损取回**：任务执行期间可随时追加排队指令引导方向，或将尚未执行的排队消息连同附件一键取回输入框重新编辑。
- **多子代理并行分工**：面对跨模块排查或大体量代码阅读，主代理可派生多个子代理并行检索分析，再汇总结论统一施工。
- **工作区级项目记忆**：按工作区独立持久保存关键架构约定与自动检查点，重启应用后仍能延续长期工程脉络。

### 2. 多模型服务接入、推理档位与用量对账

| 维度 | 支持范围 |
| :--- | :--- |
| **模型接入方式** | 支持官方账号登录与第三方 OpenAI / Anthropic 兼容接口自由切换，各自独立保存登录态与配置 |
| **能力识别与思考深度** | 自动同步公开模型目录与图片生成能力 · 支持多档推理思考深度调节 · 缓存命中与上下文占比透明可视 |
| **额度与费用统计** | 实时双环速率限制指示 · 流式响应 Token 与费用自动去重核算 · 兼容主流中转网关倍率与分组计费解析 |

### 3. 内置 Git 源码管理与 GitHub 账号中心

- **可视化版本控制**：无需手敲命令行即可查看工作区文件变更、逐行对比语法高亮 Diff、暂存提交与切换分支。
- **统一 GitHub 凭据复用**：在设置中绑定一次 GitHub 账号，即可在各项目面板内直接选择远端仓库、创建关联并完成拉取与推送。

### 4. 代码编辑器、真彩色终端日志与产物预览

- **内置编辑器与终端视图**：支持在应用内直接编辑源码与文档，命令输出面板完整支持 **256 色与 TrueColor ANSI** 终端色彩解析。
- **内联产物预览与包体直享**：对话流内直接预览生成的 `HTML`、`SVG`、`Mermaid` 架构图、图像与分析报告；构建生成的 `.deb` / `.tipa` 软件包支持自动识别身份并一键呼出分享。

### 5. MCP、Skills 与 Plugins 扩展生态

- **能力感知注册表**：严格区分「目录可见」「本机已安装」与「当前会话真实可调用」，避免模型误调未就绪组件。
- **双模 MCP 客户端**：原生支持 **Streamable HTTP**（含会话失效自动重连与自定义协议头）与本地 **`stdio`** 形态 MCP 服务，同时支持按需挂载 **Skills** 与 **Plugins**。

### 6. 本机编译打包与代码保护工具链

- 配合按需安装的 `Theos`、`BuildTools`、`Node.js` 与 `Python` 环境，直接在手机或平板上完成插件、应用与脚本工程的编译链接、签名封包及编译器级混淆保护参数配置。

### 7. Mach-O 与 iOS 二进制静态逆向辅助

- 集成 `radare2` 工具族与 Mach-O 专用解析能力，覆盖二进制头部、导入导出表、Objective-C 类与方法、Swift 元数据、代码签名、权限声明、Chained Fixups 及动态库加载项注入；面对大体积应用会自动复制到工作区分析并控制输出规模。

### 8. 移动端长任务体验、悬浮胶囊与版本更新提醒

- 全面适配浅色与深色模式，具备后台长任务保活与运行诊断面板；提供可选的交互式**悬浮代理胶囊 / 桌宠模式**（支持与同机 [**MT 连点器**](https://github.com/susu123oss/MT-Auto-clicker) 联动互动），并在 **设置 → 帮助与诊断 → 关于** 中提供公开新版本自动检测提醒。

---

## 典型工程工作流

```mermaid
flowchart LR
    A["打开项目工作区 / 二进制"] --> B["制定计划与子代理调研"]
    B --> C1["修改源码与查看 Git Diff"]
    B --> C2["Mach-O 静态结构分析"]
    C1 --> D["手机端本机编译 (Theos / Node / Python)"]
    C2 --> E["MCP 连接 MT 获取真机动态现场"]
    D --> F["核验构建日志与预览产物"]
    E --> F
    F --> G["提交推送 GitHub 或一键分享安装包"]
```

在手机或平板上推进一次完整的开发维护或逆向排查，通常沿以下路径展开：

```text
在 MT 智能体中打开本地项目目录、崩溃日志或目标二进制
  ↓  代理检索关键代码与符号（复杂跨模块问题自动拆分子代理并行阅读）
  ↓  需要运行时事实时通过 MCP 连接 MT 内存工具读取内存、断点与寄存器现场
  ↓  拟定修改或 Hook 方案，原地编辑代码并调用本机工具链直接编译
  ↓  查看真彩色编译输出、内联预览产物或回到目标环境实测验证
  ↓  审查 Git Diff 完成提交推送，或直接一键分享生成的 .tipa / .deb 安装包
```

静态代码理解、真机动态现场与本机编译打包在同一台设备上首尾相接，省去在手机与电脑多套工具之间来回搬运上下文的折腾。

---

## 能力感知型 Runtime 工具链中心

为了让主应用保持轻快，**MT 智能体**将重型工具链拆分为独立模块，统一由应用内 **Runtime 中心** 按需管理：

| Runtime 模块 | 核心提供能力 |
| :--- | :--- |
| **Codex Runtime** | 核心自主工程代理执行引擎与本地工具编排宿主 |
| **CoreTools** | 基础工程命令行组件（`git`、`curl`、`jq`、`rg` 及常用归档文本工具） |
| **BuildTools** | `CMake`、`Ninja` 等跨平台原生构建基础设施 |
| **Node.js** | `node`、`npm`、`npx`、`Corepack` 与前端 / 脚本工具链 |
| **Python** | 本地 `CPython` 运行环境，支撑数据处理、分析与构建脚本 |
| **Theos** | iOS SDK 头文件、编译链接、签名与 `.deb` / `.tipa` 完整打包管线 |
| **Compiler Toolchain** | 支持可配置代码保护策略的 LLVM / Clang 编译工具链 |
| **ReverseTools** | `radare2`（`r2`、`rabin2`、`rasm2`、`radiff2`）与 Mach-O 结构、签名、Fixups 及注入分析组件 |

每一个 Runtime 模块在安装与升级时均会执行 **SHA-256 摘要校验**、目录结构检查、**真实命令可用性探测（Probe）**、签名准备与**原子激活（异常自动回滚）**，确保向代理暴露的每一项能力都真实可用。

---

## 静态逆向分析与 MT 真机动态调试联动

静态分析擅长看清二进制文件里「写了什么结构」，动态调试擅长捕获目标进程此刻「正在发生什么」。

同机（或可信局域网内）安装 [**MT 内存工具**](https://github.com/susu123oss/MemoryToolkit-Release) 或 [**MT 内存工具 Dark**](https://github.com/susu123oss/MemoryToolkitDark-Release) 并开启 **MCP** 后，两者可直接形成闭环：

1. **MT 智能体**先通过静态分析梳理 Mach-O 模块、类方法、字符串引用与可疑函数入口。
2. **MT 内存工具**通过 `53` 个 MCP 工具实时提供进程附加、内存搜索、六引擎通用符号树（`Il2Cpp` / `Unreal` / `Swift` / `ObjC`）、`DBGWVR / DBGBVR` 硬件断点命中、寄存器对比、调用栈与 ARM64 反汇编现场。
3. **MT 智能体**综合动静态证据编写修复补丁或插件源码，直接调用本机 `Theos` 工具链编译打包并完成回归验证。

---

## 兼容性与运行边界

| 项目 | 当前支持范围与说明 |
| :--- | :--- |
| **系统版本** | iOS / iPadOS 15.0+ |
| **处理器架构** | iPhoneOS `arm64`；RootHide 环境使用对应 `arm64e` 打包方案 |
| **发行形态** | **Lite** 轻量主包（`-Lite.tipa` 与 3 种 `.deb` 规范）+ 应用内按需 **Runtime 中心** |
| **应用界面语言** | 简体中文（对话交互、代码编写与文档生成支持任意语言） |
| **AI 服务要求** | 需自行登录官方账号或配置可访问的 OpenAI / Anthropic 兼容接口与模型 |
| **运行环境适配** | 自动识别 TrollStore、Rootless、RootHide 与 Rootful 环境并匹配进程模型与路径 |
| **MT 动态联动** | 需按环境单独安装 [**MT 内存工具**](https://github.com/susu123oss/MemoryToolkit-Release) 或 [**MT 内存工具 Dark**](https://github.com/susu123oss/MemoryToolkitDark-Release) 并开启 MCP |

> [!TIP]
> 首次使用无需一次性装齐全部 Runtime。日常阅读修改项目只需先准备 **Codex Runtime**（及 **CoreTools**），后续遇到编译、脚本或二进制逆向需求时，再按提示安装对应模块即可。

---

## 循序渐进使用建议

1. 下载并安装与你当前 TrollStore 或越狱环境一致的安装包，打开 **MT 智能体**。
2. 在 **设置** 中登录账号或配置常用第三方模型接口与推理档位。
3. 进入 **Runtime 中心** 一键准备 **Codex Runtime** 与 **CoreTools**。
4. 新建或打开一个真实 **工作区**（也可通过内置 **Git / GitHub** 面板直接拉取仓库），让代理阅读源码并完成一次小功能修改。
5. 面对大型跨文件需求或报错日志时，体验 **子代理并行分析**、**本机编译** 与 **内联产物预览**。
6. 需要结合真机内存与断点现场时，开启 **MT 内存工具** 的 **MCP** 服务完成动静态联合分析。

---

## MT 家族工具生态

**MT Agent（MT 智能体）** 是 **MT 家族**的 AI 工程编排中枢。四款工具采用统一的工程交互标准，按系统环境与任务分工彼此互补：

| 产品 | 核心定位 | 适用安装环境 | 官方下载仓库 |
| :--- | :--- | :--- | :--- |
| [**MT 内存工具**](https://github.com/susu123oss/MemoryToolkit-Release) | iOS ARM64 动态内存分析、硬件断点调试与自动化工作台 | `TrollStore` · `Rootless` · `RootHide` · `Rootful`（`iOS 14.0+`） | [前往下载](https://github.com/susu123oss/MemoryToolkit-Release/releases/latest) |
| [**MT 内存工具 Dark**](https://github.com/susu123oss/MemoryToolkitDark-Release) | 高系统免越狱 `arm64e` 动态内存分析与硬件断点工作台 | 全能签 / 个人证书 `.tipa / .ipa` · 免越狱 · 免巨魔（`iOS 17.0–18.7.1` · `26.0–26.0.1`） | [前往下载](https://github.com/susu123oss/MemoryToolkitDark-Release/releases/latest) |
| **MT 智能体**（当前仓库） | 原生 iOS / iPadOS AI 工程工作站（Codex、Runtime 工具链、Git、静态逆向与 MT MCP 联动） | **`TrollStore` · `Rootless` · `RootHide` · `Rootful`**（`iOS 15.0+`） | [**前往下载**](https://github.com/susu123oss/MT-Agent/releases/latest) |
| [**MT 连点器**](https://github.com/susu123oss/MT-Auto-clicker) | 独立悬浮视觉识别（`PP-OCRv6` / 找图 / 找色 / 节点）与触控自动化运行时 | `TrollStore` · `Rootless` · `RootHide` · `Rootful`（`iOS 14.0+`） | [前往下载](https://github.com/susu123oss/MT-Auto-clicker/releases/latest) |

---

## 使用边界

- 仅在您本人拥有、开发或已获得明确测试许可的代码仓库、二进制文件与设备上使用。
- AI 生成的代码改动、终端命令、二进制修改与 MCP 调试操作均应结合实际运行结果人工复核。
- 执行跨文件重构、二进制注入或动态补丁前，请确保已通过 Git 提交或备份保留回滚节点。

---

## 写在最后

把一台手机或平板打磨成真正立得住的移动工程工作站，让顺滑的原生对话体验、经得起校验的本地编译工具链、Git 协作、静态二进制解析与真机动态调试自然咬合在一起，靠的是在真实工程任务里一轮轮拆解边界、反复推敲细节。

找准移动端开发与逆向的真实痛点，与 **Google Gemini** 大模型并肩把复杂的运行时编排与原生交互体验打磨到位，再伴随每一次真实项目实战持续进化，才有了今天的 **MT 智能体**。感谢你的信任与陪伴，愿它随时随地都能陪你把想法稳稳落地。

---

<p align="center">
  <strong>MT Agent · MT 智能体</strong><br>
  在设备端读懂工程，在真机现场验证事实，把完整闭环装进口袋。<br>
  <sub>与 <strong>Google Gemini</strong> 大模型共同架构与开发 · Co-engineered with Google Gemini</sub>
</p>
