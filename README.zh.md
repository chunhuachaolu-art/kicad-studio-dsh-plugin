# kicad-studio-dsh-plugin（中文）

[DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness)（dsh）插件：把 **KiCad 10 建板流水线**装进 dsh 会话，暴露为 `mcp__kicad__*` 工具族——Agent 从一份 JSON 电路 spec 出发，用真实 KiCad 符号/封装库检查设计、建双层板、自动布线、跑 DRC、渲染，并导出 Gerber/BOM/CPL/STEP/GLB 制造文件。

MCP 服务器本体是 ZCode 官方 [kicad 插件](https://github.com/fxp) v0.6.1（MIT）的 Python 工作器，vendored 后重打包为 `server/py/`（pip 包名 `kicad-studio-server`）。本仓库新增：dsh 插件壳（Cordis bundle，经 `@deepseek-ai/dsh-mcp-client`）、Windows 的 KiCad 路径解析、CI 式冒烟测试。

## 安装

```bash
# 1. Python 服务器：任意 Python >= 3.11
pip install kicad-studio-server          # 发布到 PyPI 后；或本地：
pip install <本仓库>/server/py           # 会一并装入 fastmcp>=4,<5、pydantic、numpy

# 2. 插件：标签钉住的就是本文档对应的版本
dsh plugin --profile web add github:chunhuachaolu-art/kicad-studio-dsh-plugin#v0.1.2
```

任意 profile（`web`、`tui`、`headless`…）均可用。升级时按标签添加新版本。如果当初用的是无标签地址，重跑它不算升级：pnpm 发现规格没变，报告锁文件已是最新，继续沿用旧的锁定提交，而命令照样成功返回——这种情况改用 `dsh plugin --profile web update kicad-studio-dsh-plugin`。

从 `v0.1.0` 升级时（它把 `@deepseek-ai/dsh-mcp-client@0.2.1-rc.2` 装进了 profile），不要原地升级。这份旧副本的版本仍满足 `0.1.1` 的 peer 范围，pnpm 会把它继续绑成 peer（`dsh plugin --profile web install --force` 也会报告锁文件已是最新），dsh `0.2.2` 及以上随后在启动时禁用本插件的 `mcp-kicad` 行。先从 profile 移除插件，再添加新版本：

```bash
dsh plugin --profile web remove kicad-studio-dsh-plugin
dsh plugin --profile web add github:chunhuachaolu-art/kicad-studio-dsh-plugin#v0.1.2
```

重启 `dsh` 后，启动终端不应再出现 `disabling profile plugin row "mcp-kicad"`（见[常见问题](#常见问题)）。

## 前提

- [dsh](https://www.npmjs.com/package/@deepseek-ai/dsh) `>= 0.2.1-rc.1 < 0.3.0-0`（`npm i -g @deepseek-ai/dsh`；已在 `0.2.3-alpha.3` 上实测——`0.2.1-rc.x` 自带的 `dsh-mcp-client` 与本插件最初构建所用的版本相同）。插件使用 dsh 自带的 `@deepseek-ai/dsh-mcp-client`，并以 peer 依赖声明，profile 的 `node_modules` 里不会再装别的东西。
- Python **>= 3.11**，已装 `kicad-studio-server`；可执行文件在 `PATH` 上，或用 `KICAD_STUDIO_CMD` 指向它
- 本机装有 **KiCad 10**。无头工具（建板、DRC、渲染、导出）只经 `kicad-cli` 运行，不需要 GUI。

## 配置（环境变量）

| 变量 | 默认 | 含义 |
|---|---|---|
| `KICAD_STUDIO_CMD` | `kicad-studio-server` | 启动 MCP 服务器的命令（不在 PATH 时给 venv 的 `Scripts\kicad-studio-server.exe` 全路径）。 |
| `ZCODE_KICAD_APP` | `/Applications/KiCad/KiCad.app` | KiCad 安装位置。**Windows：**设为安装根目录，如 `F:\kicad`（从中解析 `bin\kicad-cli.exe`、`bin\python.exe`、`share\kicad`）。 |
| `ZCODE_KICAD_CLI` | 自动探测 | 显式覆盖 `kicad-cli` 路径。 |
| `KICAD_STUDIO_WORKSPACE` | 服务器 cwd | 服务器认定的会话工作区根（`./kicad/` 产物落在这里）。 |
| `KICAD_STUDIO_DATA` | `<workspace>/.kicad-plugin` | 按工作区隔离的产物库与 KiCad 私有配置。 |

取值来源：dsh 按「继承环境 > 启动 dsh 的目录下的 `.env` > Harness home 的 `.env`（`~/.dsh/.env`）」的顺序解析每个变量，第一个设置了该名字的那层生效。dsh 对 `.env` 的检查只拒收决定它自身如何启动的名字（`PATH`、`NODE_OPTIONS`、`DSH_*`、代理等），所以上表所有变量都可以来自启动目录的 `.env`——包括决定**运行哪个程序**的 `KICAD_STUDIO_CMD`、`ZCODE_KICAD_APP`、`ZCODE_KICAD_CLI`。把这个文件当代码看：启用本插件时，只从你信任的目录启动 dsh——随仓库克隆下来的 `.env` 否则可以决定被拉起的是哪个程序。export 过的值总是优先于任何 `.env`。

示例（Windows，仓库 venv）：

```bash
set KICAD_STUDIO_CMD=E:\ZCodeData\ZCodeProject\dsh-kicad-studio\venv\Scripts\kicad-studio-server.exe
set ZCODE_KICAD_APP=F:\kicad
dsh web
```

## 工具流程（Agent 的动作序列）

1. `pcb_spec_example` — 写入示例电路 spec
2. `kicad_check_spec_file` — 用真实 KiCad 库校验 spec
3. `pcb_build` — 摆件、自动布线、导出 `.kicad_pcb`
4. `pcb_render` / `kicad_checks` — 3D 渲染 + DRC 结论
5. `pcb_export_fab` / `kicad_export_files` — Gerber/BOM/CPL/STEP、GLB、分层 SVG

`kicad_board_view` 返回结构化的板级摘要。（ZCode 插件把它渲染成 MCP Apps 侧栏面板；dsh 0.2.1-rc.2 没有 MCP Apps 宿主，所以在 dsh 里同样的数据以工具输出到达，文件产物落工作区，可随时作为 deliverables 呈现。）

## 与原 ZCode 插件的差异

- 无侧栏 UI（dsh 不承载 MCP Apps 资源）——工具相同，面板数据以 JSON 返回。
- `kicad_open_in_kicad` 仍会把可编辑工程导出到 `./kicad/edit/<名称>/`；但拉起 KiCad GUI 本身是 macOS 专属（`open -a`），其他平台返回 `launched=false` 并附说明。
- 与运行中 PCB 编辑器的实时连接（`kicad_live_*`）是 macOS 专属（KiCad 的 `/tmp/kicad/api.sock`），其他平台报告不可用。
- Windows：`ZCODE_KICAD_APP` 指向安装根目录；`bin/kicad-cli.exe`、`bin/python.exe`、`share/kicad` 从那里解析。

## 常见问题

- **会话里工具缺失，或启动时出现 `disabling profile plugin row "mcp-kicad"`** — `0.1.0` 及更早的版本把 `@deepseek-ai/dsh-mcp-client@0.2.1-rc.2` 装进了 profile；dsh `0.2.2` 及以上拒绝这份副本并禁用该行（profile 里若有别的 `mcp-kicad` 行也一并禁用）。原地升级会保留这份副本，哪怕 `add` 返回成功、版本号也更新了：旧客户端仍满足 `0.1.1+` 的 peer 范围，pnpm 会把它继续绑成 peer，`install --force` 也会报告锁文件已是最新。先移除插件，再添加新版本（命令见[安装](#安装)）；`0.1.1+` 随即改用 dsh 自带的 client。注意 `dsh --dump-config` 只打印静态配置树，查不出这种运行时禁用。
- **与 `kicad-mcp-dsh-plugin` 装在同一个 profile** — 两个插件各用一个 profile。两者的 row id 都是 `mcp-kicad`、serverName 都是 `kicad`，同一个 profile 里只有列表靠后的那个 bundle 生效，另一个被静默丢弃。
- **找不到 `kicad-studio-server`** — `pip install`（Python >= 3.11），或把 `KICAD_STUDIO_CMD` 设为可执行文件绝对路径。
- **启动了没配置过的服务器，或 `KICAD_STUDIO_CMD` 像是没生效** — 查一下启动 dsh 的目录以及 `~/.dsh/.env` 里有没有 `.env`：变量没有 export 时会用那里的值，export 过的值总是优先。见[配置](#配置环境变量)。
- **报 "kicad-cli not found"** — 设 `ZCODE_KICAD_APP`（Windows：安装根目录如 `F:\kicad`）或 `ZCODE_KICAD_CLI`。
- **首次建板慢** — 工作器经 `kicad-cli` 跑真实的摆件/布线/DRC；大板需要数分钟。

## 致谢与许可

- 设计管线与面板：ZCode kicad 插件，作者 冯小平（fxp），MIT — vendored 并有修改（见 NOTICE）。
- 本插件壳：MITNC-1.0（MIT + No Claude）— 见 [LICENSE](LICENSE)。`server/py/` 下的 vendored Python 服务器仍为 MIT，见 [server/py/LICENSE](server/py/LICENSE)。
