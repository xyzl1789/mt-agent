<p align="center">
  <img src="assets/icon.png" width="108" alt="MT Agent Icon" />
</p>

<h1 align="center">MT Agent</h1>

<p align="center">
  <strong>Native iOS &amp; iPadOS AI Engineering Workstation, On-Device Toolchain &amp; Dynamic Analysis Hub</strong>
</p>

<p align="center">
  From persistent project workspaces, parallel subagents, Git &amp; GitHub publishing, and on-demand build runtimes<br>
  to static Mach-O reverse engineering, MCP / Skills / Plugins extensions, and live MT runtime debugging—<br>
  bringing full-loop software engineering and binary analysis onto a single iPhone or iPad.
</p>

<p align="center">
  <a href="https://github.com/susu123oss/MT-Agent/releases/latest"><img alt="Latest Release" src="https://img.shields.io/github/v/release/susu123oss/MT-Agent?style=flat-square&label=Latest%20Release&color=0A84FF"></a>
  <img alt="iOS 15+" src="https://img.shields.io/badge/iOS-15.0%2B-111827?style=flat-square&logo=apple">
  <img alt="Architecture" src="https://img.shields.io/badge/Arch-arm64%20%7C%20arm64e-5E5CE6?style=flat-square">
  <img alt="Environment" src="https://img.shields.io/badge/Install-TrollStore%20%7C%20Rootless%20%7C%20RootHide%20%7C%20Rootful-2563EB?style=flat-square">
  <img alt="UI Language" src="https://img.shields.io/badge/UI-%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-34C759?style=flat-square">
  <img alt="Co-Built with Google Gemini" src="https://img.shields.io/badge/Co--Built%20with-Google%20Gemini-4285F4?style=flat-square&logo=googlegemini&logoColor=white">
</p>

<p align="center">
  <strong>English</strong> · <a href="./README_CN.md">简体中文</a>
</p>

<p align="center">
  <a href="#download--installation">Download</a> ·
  <a href="#what-is-mt-agent">Overview</a> ·
  <a href="#core-capabilities">Capabilities</a> ·
  <a href="#typical-engineering-workflow">Workflow</a> ·
  <a href="#capability-aware-runtime-hub">Runtime Hub</a> ·
  <a href="#static-analysis--mt-live-debugging-mcp">MT Collaboration</a> ·
  <a href="#compatibility--runtime-boundaries">Compatibility</a> ·
  <a href="#getting-started-path">Getting Started</a> ·
  <a href="#mt-family-ecosystem">MT Family</a>
</p>

> [!NOTE]
> **MT Agent** is a general-purpose mobile AI engineering workstation designed strictly for software development, build automation, reverse engineering education, and authorized security testing. Available runtime capabilities adapt dynamically to your iOS version, installation environment, and installed toolchains.

---

## Download &amp; Installation

Download the package matching your iOS environment from [**GitHub Releases**](https://github.com/susu123oss/MT-Agent/releases) (where full version history and bilingual release notes are maintained):

<p align="center">
  <a href="https://github.com/susu123oss/MT-Agent/releases/latest"><strong>⬇ Download Latest Release</strong></a>
</p>

| Environment Type | Package &amp; Scheme | Supported iOS Range | Representative Tools | Characteristics &amp; Selection Notes |
| :--- | :--- | :--- | :--- | :--- |
| **TrollStore**<br>*(No Jailbreak)* | `MT-Agent-*-Lite.tipa`<br>`arm64` Standalone App | `iOS 15.0 – 16.6.1`<br>`16.7 RC` / `17.0` | • **TrollStore** / **TrollStore 2**<br>• *Also recommended for **Bootstrap / Serotonin / NathanLR** semi-jailbreaks* | Installs permanently via CoreTrust without a full jailbreak. Best choice for stock TrollStore devices and semi-jailbreak setups. |
| **Rootless Jailbreak** | `MT-Agent-*-rootless.deb`<br>`iphoneos-arm64` (`/var/jb`) | `iOS 15.0+` | • **Dopamine** *(Standard)*<br>• **palera1n (Rootless)** / **meowbrek2**<br>• **XinaA15 v2** / **Fugu15 Max** | Mainstream iOS 15+ jailbreak standard. Keeps the sealed system root volume untouched and isolates files under `/var/jb`. |
| **RootHide Jailbreak** | `MT-Agent-*-roothide.deb`<br>`iphoneos-arm64e` (`.jbroot`) | `iOS 15.0+`<br>*(arm64e devices)* | • **Dopamine (RootHide)**<br>• **Relaxin** / **Relaxin Lite** | Stealth-focused jailbreak using randomized `.jbroot` directories to conceal jailbreak traces; requires `iphoneos-arm64e` packages. |
| **Rootful Jailbreak** | `MT-Agent-*-rootful.deb`<br>Legacy Rootful (`/Applications`) | `iOS 15.0+`<br>*(e.g. `palera1n` FakeFS)* | • **palera1n (Rootful / FakeFS)** | Classic rootful layout (tagged `iphoneos-arm` in package managers) installed via Sileo, Cydia, or Zebra. |

> [!IMPORTANT]
> - **Quick Selection Rule**: Stock TrollStore or semi-jailbreak (`Bootstrap` / `Serotonin` / `NathanLR`) → choose **`-Lite.tipa`**; standard Rootless (`Dopamine` / `palera1n` / `XinaA15 v2`) → choose **`-rootless.deb`**; stealth RootHide (`Dopamine RootHide` / `Relaxin`, tagged `iphoneos-arm64e`) → choose **`-roothide.deb`**; FakeFS Rootful → choose **`-rootful.deb`**. Do not cross-install mismatched formats.
> - **About the Lite Architecture**: Official releases ship as **Lite** packages to keep downloads fast and app updates lightweight. Heavy toolchains (`Codex Runtime`, `Node.js`, `Python`, `Theos`, `ReverseTools`, etc.) are downloaded and verified on demand inside the built-in **Runtime Hub**, and remain intact across app updates.

---

## What Is MT Agent

Most mobile AI apps stop at *"paste a snippet → read a text reply → switch back to a computer to do the real work"*. **MT Agent** embeds an autonomous Codex engineering engine directly inside a real on-device workspace:

| Stage | Objective | How MT Agent Solves It |
| :--- | :--- | :--- |
| **1. Understand Context** | Work against real repositories | Multi-file codebase navigation, crash log &amp; attachment ingestion, Git diff awareness, and workspace-isolated **Project Memory** |
| **2. Plan &amp; Parallelize** | Tackle large multi-module tasks | Interactive step-by-step plans, live To-Do progress tracking, queued message steering, and parallel **Subagents** |
| **3. Edit, Build &amp; Package** | Ship real artifacts on device | Direct file patching, `Theos / CMake / Ninja / Node.js / Python` builds, compiler protection profiles, and `.deb / .tipa` packaging |
| **4. Inspect Binaries** | Understand compiled targets | Built-in `ReverseTools` (`radare2` + Mach-O / Objective-C / Swift / Entitlements / Fixups inspection) with workspace staging |
| **5. Debug Live Runtime** | Verify behavior on hardware | Native **MCP** integration with [**MT MemoryToolkit**](https://github.com/susu123oss/MemoryToolkit-Release) (`53` runtime tools) for live memory, watchpoint, register, and ARM64 inspection |
| **6. Version &amp; Publish** | Close the delivery loop | Built-in Git staging, diff review, unified GitHub account credentials, remote push/pull, and one-tap package sharing |

Viewed as a whole, **MT Agent** turns an iPhone or iPad into a self-contained **AI-Native Mobile Software &amp; Reverse Engineering Workstation**.

---

## Core Capabilities

### 1. Native Agent Workspace, Planning &amp; Parallel Subagents

- **Purpose-Built Native iOS UI**: Smooth streaming Markdown rendering, collapsible tool/command/thinking cards, live context-window gauges, camera &amp; clipboard image pasting, and iOS Share Sheet import.
- **Interactive Steering &amp; Queued Prompts**: Queue follow-up instructions while the agent works, steer active runs mid-flight, or pull queued messages back into the composer with attachments intact.
- **Parallel Subagents**: Delegate multi-module reading, log triage, or build diagnosis across concurrent subagents and synthesize findings in the main session.
- **Persistent Project Memory**: Workspace-isolated memory with automatic turn checkpoints keeps architectural context intact across app restarts.

### 2. Multi-Provider Models, Reasoning Tiers &amp; Usage Analytics

| Dimension | Supported Scope |
| :--- | :--- |
| **Provider Modes** | Seamless switching between Official account sign-in and Third-Party OpenAI / Anthropic-compatible API providers (preserving independent state) |
| **Capabilities &amp; Thinking** | Automatic model capability &amp; image-generation discovery · Configurable reasoning effort tiers · Prompt cache &amp; context budget visibility |
| **Billing &amp; Quotas** | Real-time dual rate-limit rings · Stream-deduplicated token &amp; cost accounting · Multiplier and group-pricing awareness for compatible gateways |

### 3. Built-in Git Source Control &amp; GitHub Integration

- **Visual Repository Management**: Inspect working-tree changes, review syntax-aligned unified diffs, stage/unstage files, commit, and manage branches without typing raw Git commands.
- **Unified GitHub Account Hub**: Connect GitHub credentials once and reuse them across workspaces for cloning, creating/linking remotes, pushing, and pulling.

### 4. Code Editor, TrueColor Terminal Viewer &amp; Artifact Preview

- **In-App File Editor &amp; Terminal Output**: Edit source files and Markdown directly on device, and inspect command execution logs with full **256-color / TrueColor ANSI** rendering.
- **Inline Artifact Preview &amp; Package Sharing**: Preview generated `HTML`, `SVG`, `Mermaid` diagrams, images, and Mach-O reports inline—and share compiled `.deb` / `.tipa` packages in one tap.

### 5. MCP, Skills &amp; Plugins Ecosystem

- **Capability-Aware Tool Registry**: Strictly distinguishes *cataloged*, *installed*, and *currently callable* tools so the agent never hallucinates unavailable runtimes.
- **Native MCP Client**: Supports both **Streamable HTTP** (with automatic stale-session recovery and customizable protocol headers) and local **`stdio`** MCP servers, alongside modular **Skills** and **Plugins**.

### 6. On-Device Build &amp; Compiler Protection Toolchain

- Compile iOS tweaks, standalone utilities, scripts, and web/native modules directly on device through modular `Theos`, `BuildTools`, `Node.js`, and `Python` runtimes, with dedicated settings for compiler-level obfuscation and protection flags.

### 7. Static Mach-O &amp; Binary Reverse Engineering

- Analyze Mach-O headers, load commands, Objective-C classes/selectors, Swift metadata, imports/exports, code signatures, entitlements, chained fixups, and disassembly via `ReverseTools`—automatically staging large app binaries into the workspace and bounding output size to keep agent context clean.

### 8. Mobile Long-Task UX, Floating Capsule &amp; Update Checks

- Designed for sustained mobile sessions with Light/Dark dynamic themes, background task keep-alive, an optional interactive **Floating Agent Capsule** (supporting cross-app pet linking with [**MT AutoClicker**](https://github.com/susu123oss/MT-Auto-clicker)), and in-app GitHub Release update notifications under **Settings → Help &amp; Diagnostics → About**.

---

## Typical Engineering Workflow

```mermaid
flowchart LR
    A["Open Workspace / Binary"] --> B["Agent Plan & Subagents"]
    B --> C1["Edit Code & Git Diff"]
    B --> C2["Static Mach-O Inspection"]
    C1 --> D["On-Device Build (Theos / Node / Python)"]
    C2 --> E["Live MT MCP Debugging"]
    D --> F["Verify Artifact / Logs"]
    E --> F
    F --> G["Commit, Push or Share Package"]
```

A typical end-to-end engineering or analysis task on iPhone / iPad progresses naturally:

```text
Open a Local Project, Crash Log, or Target Binary in MT Agent
  ↓  Agent explores relevant files/symbols (parallelizing via Subagents when needed)
  ↓  Connect to MT MemoryToolkit over MCP if live runtime facts or breakpoints are required
  ↓  Formulate plan, edit source code or hook logic, and run on-device compilation
  ↓  Inspect TrueColor build logs, preview Artifacts, or validate live on device
  ↓  Review Git diffs, push to GitHub, or share the resulting .tipa / .deb package
```

Static code understanding, live runtime truth, and real compilation happen in one continuous loop—without bouncing between a phone and a desktop IDE.

---

## Capability-Aware Runtime Hub

To keep the core app nimble, **MT Agent** decouples heavy toolchains into modular packages managed inside the **Runtime Hub**:

| Runtime Module | Primary Capabilities |
| :--- | :--- |
| **Codex Runtime** | Core autonomous agent execution engine &amp; local tool orchestration host |
| **CoreTools** | Essential CLI engineering utilities (`git`, `curl`, `jq`, `rg`, archive &amp; text tools) |
| **BuildTools** | Native build systems including `CMake` and `Ninja` |
| **Node.js** | `node`, `npm`, `npx`, `Corepack`, and JavaScript / TypeScript tooling |
| **Python** | On-device `CPython` environment for automation, analysis, and build scripts |
| **Theos** | iOS SDK headers, linkers, signing tools, and `.deb` / `.tipa` packaging pipeline |
| **Compiler Toolchain** | LLVM/Clang compilation toolchain with configurable code-protection passes |
| **ReverseTools** | `radare2` (`r2`, `rabin2`, `rasm2`, `radiff2`) plus Mach-O metadata, signature, fixup, and dylib-injection utilities |

Every runtime installation performs **SHA-256 digest verification**, directory layout checks, **real command execution probes**, signature preparation, and **atomic activation with automatic rollback** on failure.

---

## Static Analysis + MT Live Debugging (`MCP`)

Static inspection shows *how a binary is structured on disk*; dynamic debugging reveals *what it is actually doing in memory right now*.

When paired on the same device (or over trusted LAN) with [**MT MemoryToolkit**](https://github.com/susu123oss/MemoryToolkit-Release) or [**MT MemoryToolkit Dark**](https://github.com/susu123oss/MemoryToolkitDark-Release) via **MCP**:

1. **MT Agent** inspects Mach-O structures, symbols, strings, and cross-references statically.
2. **MT MemoryToolkit** supplies live process attachment, memory search, universal 6-engine symbol trees (`Il2Cpp` / `Unreal` / `Swift` / `ObjC`), `DBGWVR / DBGBVR` hardware breakpoint hits, registers, call stacks, and ARM64 disassembly across `53` MCP tools.
3. **MT Agent** synthesizes both sides to write verified patches, hooks, or standalone plugins and compile them directly on device.

---

## Compatibility &amp; Runtime Boundaries

| Item | Current Scope &amp; Behavior |
| :--- | :--- |
| **System** | iOS / iPadOS 15.0+ |
| **Architecture** | `iphoneos-arm64` (TrollStore / Rootful / Rootless); `iphoneos-arm64e` packaging for RootHide |
| **Release Form** | **Lite** core package (`-Lite.tipa` &amp; 3 `.deb` schemes) + on-demand **Runtime Hub** |
| **UI Language** | Simplified Chinese (`简体中文`) in-app interface (agent converses &amp; codes in any language) |
| **AI Providers** | User-configured Official sign-in or Third-Party OpenAI / Anthropic compatible APIs |
| **Environment Probing** | Dynamically adapts process spawning and shell pipelines across TrollStore, Rootless, RootHide, and Rootful setups |
| **MT Live Collaboration** | Requires [**MT MemoryToolkit**](https://github.com/susu123oss/MemoryToolkit-Release) or [**MT MemoryToolkit Dark**](https://github.com/susu123oss/MemoryToolkitDark-Release) with MCP enabled |

> [!TIP]
> You do not need to install every Runtime upfront. Start with **Codex Runtime** (and **CoreTools** for Git/search), then install `Node.js`, `Python`, `Theos`, or `ReverseTools` only when a project calls for them.

---

## Getting Started Path

1. Install the package matching your TrollStore or jailbreak environment and launch **MT Agent**.
2. Sign in or configure your preferred AI provider and model under **Settings**.
3. Open the **Runtime Hub** to prepare **Codex Runtime** (plus any language/build toolchains your workflow needs).
4. Create or open a **Workspace** (or clone a repository through the built-in **Git / GitHub** panel) and ask the agent to explore or modify a real feature.
5. Try **Subagents** and **Artifact Preview** on larger multi-file tasks or architecture reviews.
6. Connect [**MT MemoryToolkit**](https://github.com/susu123oss/MemoryToolkit-Release) or [**MT MemoryToolkit Dark**](https://github.com/susu123oss/MemoryToolkitDark-Release) via **MCP** whenever you want static analysis and live ARM64 runtime debugging working side by side.

---

## MT Family Ecosystem

**MT Agent** is the AI engineering hub of the **MT Family**—four specialized iOS tools sharing unified design craft and cross-tool workflows:

| Product | Positioning | Target Environment | Public Releases |
| :--- | :--- | :--- | :--- |
| [**MT MemoryToolkit**](https://github.com/susu123oss/MemoryToolkit-Release) | iOS ARM64 Dynamic Memory Analysis, Hardware Breakpoint &amp; Automation Workbench | `TrollStore` · `Rootless` · `RootHide` · `Rootful` (`iOS 14.0+`) | [Releases](https://github.com/susu123oss/MemoryToolkit-Release/releases/latest) |
| [**MT MemoryToolkit Dark**](https://github.com/susu123oss/MemoryToolkitDark-Release) | High-iOS Sideload `arm64e` Dynamic Memory Analysis &amp; Hardware Breakpoint Workbench | Sideload `.tipa / .ipa` · No JB · No TrollStore (`iOS 17.0–18.7.1` · `26.0–26.0.1`) | [Releases](https://github.com/susu123oss/MemoryToolkitDark-Release/releases/latest) |
| **MT Agent** *(Current)* | Native iOS/iPadOS AI Engineering Workstation (Codex, Runtimes, Git, ReverseTools &amp; Live MT MCP) | **`TrollStore` · `Rootless` · `RootHide` · `Rootful`** (`iOS 15.0+`) | [**Releases**](https://github.com/susu123oss/MT-Agent/releases/latest) |
| [**MT AutoClicker**](https://github.com/susu123oss/MT-Auto-clicker) | Persistent Visual Recognition (`PP-OCRv6` / Image / Color / Node) &amp; Touch Automation Runtime | `TrollStore` · `Rootless` · `RootHide` · `Rootful` (`iOS 14.0+`) | [Releases](https://github.com/susu123oss/MT-Auto-clicker/releases/latest) |

---

## Responsible Use &amp; Safety

- Use **only** on repositories, binaries, devices, and environments you own, develop, or hold explicit authorization to test.
- Always review AI-generated code edits, shell commands, binary modifications, and live MCP debugging actions before deploying or shipping.
- Keep backups or clean Git commits before running automated multi-file refactors, binary injections, or runtime patches.

---

## A Final Word

Turning an iPhone or iPad into a genuine engineering workstation—where native conversation UI, verified toolchains, Git workflows, static binary inspection, and live hardware debugging fit together cleanly—demanded obsessive care across every process boundary and interaction detail.

Driven by a belief that mobile devices deserve real engineering tools, co-engineered alongside **Google Gemini** to bring complex runtime orchestration and crisp native UX together, and refined through continuous real-device use, **MT Agent** is built to help you carry ideas all the way to verified results—wherever you are.

---

<p align="center">
  <strong>MT Agent</strong><br>
  Understand the codebase, verify live on hardware, and ship directly from your device.<br>
  <sub>Co-engineered &amp; built together with <strong>Google Gemini</strong></sub>
</p>
