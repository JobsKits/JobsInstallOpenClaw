# <span id="前言">🦞[**OpenClaw**](https://github.com/openclaw/openclaw)安装脚本</span>

![Platform MacOS](https://img.shields.io/badge/platform-MacOS-2563eb) ![Tool OpenClaw](https://img.shields.io/badge/tool-OpenClaw-0369a1)

![Jobs出品，必属精品](https://picsum.photos/1500/400)

<!-- jobs-toc:start -->
<!-- jobs-toc:source {"v":2,"token":"[toc]"} -->
<details>
<summary>📚 目录（点击展开 / 收起）</summary>

- [🔥 前言](#jobs-toc-heading-1)
- [🔥 Features](#jobs-toc-heading-2)
- [一、脚本作用 🔼](#jobs-toc-heading-3)
- [二、流程图 🔼](#jobs-toc-heading-4)
- [三、核心流程 🔼](#jobs-toc-heading-5)
  - [1. 启动引导](#jobs-toc-heading-6)
  - [2. 仓库路径校验](#jobs-toc-heading-7)
  - [3、Homebrew 自检与处理](#jobs-toc-heading-8)
  - [4. 依赖安装策略](#jobs-toc-heading-9)
  - [5、官方构建流程](#jobs-toc-heading-10)
  - [6. CLI 安装](#jobs-toc-heading-11)
  - [7. PATH 自动修复](#jobs-toc-heading-12)
  - [8. 启动 Dashboard](#jobs-toc-heading-13)
- [四、实际目录结构](#repository-layout)
- [五、安装入口流程](#repository-script-flows)
  - [【MacOS】install@OpenClaw.command](#jobs-toc-heading-16)

</details>
<!-- jobs-toc:end -->

## <span id="jobs-toc-heading-1" data-jobs-toc="v2">🔥 前言</span><!-- jobs-toc:heading-end -->

> 当前总行数：73（有效行，不计空行、以 # 开头的行和代码围栏行，代码正文计入）

[**JobsInstallOpenClaw 官网**](https://jobskits.github.io/JobsInstallOpenClaw/) · [本地打开官网](./.官网/index.html)

[实际目录结构](#repository-layout) · [安装入口流程](#repository-script-flows)

## <span id="jobs-toc-heading-2" data-jobs-toc="v2">🔥 <font id=Features>Features</font> <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- 交互式安装流程，支持彩色日志与步骤提示
- 强校验本地  [**OpenClaw**](https://github.com/openclaw/openclaw) 仓库目录及 **Git** 远端
- 自动检测并安装 [**Homebrew**](https://brew.sh/)
- 支持可选执行 `brew update / upgrade / cleanup`
- 使用 `brew install node` 与 `brew install pnpm`
- 已安装依赖自动跳过，避免重复升级
- 自动执行  [**OpenClaw**](https://github.com/openclaw/openclaw) 官方构建与 **daemon** 安装流程
- 全局安装 `openclaw` **CLI**
- 安装后自动检测命令可用性，必要时自动修复 **PATH**
- 自动启动 `openclaw dashboard`
- 关键步骤支持失败自动重试
- 全流程输出日志，便于排障

## <span id="jobs-toc-heading-3" data-jobs-toc="v2">一、脚本作用 <a href="#Features" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a> <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a></span><!-- jobs-toc:heading-end -->

这是一个面向 **macOS** 的 [**OpenClaw**](https://github.com/openclaw/openclaw) 一键安装脚本，目标是把本地仓库校验、依赖准备、项目构建、**CLI** 安装、**PATH** 修复和 **Dashboard** 启动串成一条完整安装链路

## <span id="jobs-toc-heading-4" data-jobs-toc="v2">二、流程图 <a href="#Features" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a> <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a></span><!-- jobs-toc:heading-end -->

```mermaid
graph TD
    A([开始]) --> B[打印Logo并检查基础工具]
    B --> C{用户按回车开始安装?}
    C --> |是| D[校验OpenClaw仓库]
    C --> |否| B
    D --> E{仓库路径有效且为官方仓库?}
    E --> |是| F[检查并安装Homebrew]
    E --> |否| D
    F --> G[安装Node.js和pnpm]
    G --> H[构建OpenClaw项目]
    H --> I{构建和Daemon安装成功?}
    I --> |是| J[安装OpenClaw CLI并修复PATH]
    I --> |否| K([结束])
    J --> L[启动Dashboard并显示总结]
    L --> M([结束])
```

## <span id="jobs-toc-heading-5" data-jobs-toc="v2">三、核心流程 <a href="#Features" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a> <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a></span><!-- jobs-toc:heading-end -->

### <span id="jobs-toc-heading-6" data-jobs-toc="v2">1. 启动引导 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- 脚本启动后先显示安装说明
- 等待用户按回车后再开始
- 全程带彩色日志和步骤提示

### <span id="jobs-toc-heading-7" data-jobs-toc="v2">2. 仓库路径校验 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- 要求用户拖入本地 `openclaw` 仓库目录
- 自动判断该目录是否为 **Git** 仓库
- 自动检查 `origin` 是否指向官方仓库`https://github.com/openclaw/openclaw`
- 路径错误时会循环提示，直到输入正确

### <span id="jobs-toc-heading-8" data-jobs-toc="v2">3、[**Homebrew**](https://brew.sh/) 自检与处理 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- 已有 Homebrew 时保留原有维护交互，不因目录只读而自动另装。
- [**Homebrew**](https://brew.sh/) 安装路径由用户选择：已有可运行安装时复用；确实需要安装时先强提示，只有精确输入大写 `YES` 才选择系统标准目录，其它输入或直接回车选择当前用户的 `.local/homebrew`。`YES` 只表示选择路径，权限与密码由官方安装器实际处理；有管理员权限也可以选用户目录。选定路径失败立即停止，不自动切换；`Ctrl+C` / 输入结束取消整个任务。
- 用户目录安装需要可用 Git 与 curl；后续系统级软件仍可能要求管理员权限。

### <span id="jobs-toc-heading-9" data-jobs-toc="v2">4. 依赖安装策略 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- 使用 `brew install node` 安装 **Node.js**，而不是单独安装 [**npm**](https://www.npmjs.com/)
- 使用 `brew install pnpm` 安装 [**pnpm**](https://pnpm.io/)
- 若 `node` 或 `pnpm` 已存在，则直接跳过，不重复升级。这样避免和前面的 `brew upgrade` 逻辑重复

### <span id="jobs-toc-heading-10" data-jobs-toc="v2">5、官方构建流程 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

> 进入本地 [**OpenClaw**](https://github.com/openclaw/openclaw) 仓库后，依次执行：

```shell
pnpm install
pnpm ui:build
pnpm build
pnpm openclaw onboard --install-daemon
```

其中 `pnpm openclaw onboard --install-daemon` 会单独提示，因为它是最容易受系统权限影响的一步。

### <span id="jobs-toc-heading-11" data-jobs-toc="v2">6. CLI 安装 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- 使用 `npm install -g openclaw` 全局安装 [**OpenClaw**](https://github.com/openclaw/openclaw)  **CLI**

### <span id="jobs-toc-heading-12" data-jobs-toc="v2">7. PATH 自动修复 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- 安装完成后先检测 `openclaw` 命令是否可用
- 如果已经可用，则不修改 **PATH**
- 如果不可用，则自动将 [**npm**](https://www.npmjs.com/) 全局 **bin** 目录写入 shell 配置文件
- 这是兜底方案，避免用户安装完成后仍然 `command not found`

### <span id="jobs-toc-heading-13" data-jobs-toc="v2">8. 启动 Dashboard <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- 最后自动执行：`openclaw dashboard`
- 若启动失败，会给出手动执行提示

## 四、<span id="repository-layout">实际目录结构</span> <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a>

```text
【MacOS】🦞JobsInstallOpenClaw/
├── README.md / LICENSE / icon.png
└── 【MacOS】install@OpenClaw.command/                # 在已有官方源码目录上安装构建
```

## 五、<span id="repository-script-flows">安装入口流程</span> <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a>

### <span id="jobs-toc-heading-16" data-jobs-toc="v2">[【MacOS】install@OpenClaw.command](./【MacOS】install@OpenClaw.command/【MacOS】install@OpenClaw.command)</span><!-- jobs-toc:heading-end -->

> **目的：** 在本地已下载的 OpenClaw 官方源码上准备依赖、构建并打开 Dashboard。

* 阅读自述，输入或拖入已下载的 OpenClaw 仓库目录，校验 `.git` 目录和官方 origin 地址。
* 检测 Homebrew、Node.js 和 pnpm，按提示安装或更新需要的依赖。
  * 已有依赖可复用；本脚本不负责自动克隆 OpenClaw 源码。
* 依次执行依赖安装、界面构建和主程序构建；关键步骤失败时按设定次数重试。
* 运行 onboarding 并安装 daemon，再通过 npm 安装全局 OpenClaw 命令。
* 检查命令路径并尝试打开 Dashboard，汇总结果。
  * 命令不在 PATH 时补 npm 全局路径；Dashboard 启动失败时给出手动执行提示。

**终端配色保护：** 独立运行时，在支持完整保存与恢复配色的交互终端中临时使用黑底白字及统一强调色；正常结束、失败或可捕获中断后恢复进入前的配色，不修改终端全局偏好或 Shell 启动配置。不支持完整保护、无交互终端、`NO_COLOR`、既有纯文本模式和 Sourcetree 场景不切换配色，并沿用纯文本输出约定。强制终止（如 `kill -9`）无法由脚本自身保证恢复，请使用运行时显示的独立恢复入口。

<a id="🔚" href="#前言" style="font-size:17px; color:green; font-weight:bold;">我是有底线的➤点我回到首页</a>
