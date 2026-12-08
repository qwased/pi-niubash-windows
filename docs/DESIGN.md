# pi-niubash-windows — 设计文档

- 状态：**已安装并验收**（P1–P5 完成；P5 安装于 2026-11-14 19:28；二轮复核与验收方法分别见仓库内的 `docs/REVIEW-R2.md`、`docs/ACCEPTANCE-METHOD.md`，这两份文件不随 npm 包发布）
- 仓库：本仓库（本地检出；不记录本机绝对路径）
- 目标宿主：Pi coding agent `@earendil-works/pi-coding-agent` **1.5.2**（本机经 `pi-web` 0.16.0 运行）
- 目标 shell：Niubash **1.5.1**（engine `rubash git 649b3be`、`winuxcmd 1.2.2`；本机复核时由 `PATH` 解析到 `niu.exe`，安装路径随主机不同）
- 上游资料：Niubash 发布包中的 skill bundle（`SKILL.md` 原始版 + `references/`）；本仓库 `skill/` 为其 Pi 语境重写版

面向使用者的安装/用法说明见 [`README.md`](../README.md)；本文记录**为什么这样做**、已验证的宿主事实、冲突分析与验收口径。

---

## 1. 决策（已确认）

| 项 | 决定 |
|---|---|
| 工具名 | `niubash`（不覆盖内置 `bash`，不遮蔽将来的 Git Bash / WSL bash） |
| 安装方式 | **C**：本地 Pi 包 + `pi install ./pi-niubash-windows`，写入 `settings.packages` |
| Skill | 按 Pi 语境**重写**并在同一包内声明（`pi.skills`），与工具描述重合的内容删除 |
| `!` / `!!`（`user_bash`） | **不接管** |
| 默认超时 | **无**（与内置 `bash` / `powershell` 一致），仅按参数 `timeout` 生效 |
| 工具定位 | 默认 shell：**优先 `niubash`**，只有必须用 PowerShell 时才用 `powershell` |
| 公开标准 | MIT、README/CHANGELOG/CONTRIBUTING/LICENSE、CI、类型检查配置、可发布 `files` 白名单 |

非目标：不修改 Pi 内置工具、不改 `shellPath` 设置、不接管内置 `bash` 工具、不做 PTY/交互式全屏支持。

---

## 2. 已验证的宿主机事实（实测，非推断）

| 事实 | 证据 |
|---|---|
| `niu -c` 从 Node `spawn` 逐字传 argv | 引号 `a"b`、结尾反斜杠 `C:\dir\`、多行、heredoc、CJK 全部逐字正确；1.5.1 上管道成员的反引号/`$( )`/二者混合 + 撇号逐字节均为 `it's now`（rubash#3511 已修，1.5.0 会变 U+0017） |
| 输出编码 | Niubash 为自身与子进程设置 UTF-8 代码页（65001）；常规文本与 CJK 输出已验证。Pi 按 UTF-8 解码捕获字节，非法原始字节会被替换为 U+FFFD，因此不应用作文本通道传二进制 |
| 退出码透传 | `exit 3`→3、`false`→1、命令未找到→127 |
| 流式输出 | `echo a; sleep 0.4; echo b` 两段分别到达，可驱动 `onUpdate` |
| 单次开销 | 65–100 ms |
| Pi 管道可复用 | `createLocalBashOperations({ shellPath })` + `createBashToolDefinition` 注入后，截断（2000 行/50KB + 临时文件）、超时 + `taskkill /F /T`、`ctx.cwd`、`PI_*` 环境、TUI 渲染器全部生效 |
| 管道陷阱 | `createBashToolDefinition(cwd,{shellPath})` 会忽略 `shellPath`（内部先填了默认 `operations`）→ 必须显式传 `operations` |
| 临时文件前缀 | 内置管道写死为 `pi-bash-*`（`createShellToolDefinition` 未导出，不 fork 内部实现） |
| 编码 | 不需要 PowerShell 工具的 `[Console]::OutputEncoding` 前缀，Niubash 自己处理 |
| 命令解析 | 全部遵循 `PATH`：`git`→**宿主 Git for Windows 2.56.0**（本机 `PATH` 首项是 `C:\Program Files\Git\cmd`，1.5.1 不再把它挤到 toolbelt 之后；niugit 2.56.0.windows.4 仍在 `winuxcmd\usr\bin\git.exe`，全路径可调，两者共用 gitconfig、提交哈希互通）、`rg`→winuxcmd ripgrep 15.2.0（与 Pi 托管 rg 同版本同 rev `e89fff89ac`、同 `+pcre2`）、`ls`/`find`/`grep`/`awk`/`sed`→WinuxCmd 1.2.2、`tar`→**系统 `C:\Windows\System32\tar.exe`（bsdtar 3.8.9，非 WinuxCmd）** |

---

## 3. 架构

```
模型 ──tool call──▶ niubash(command, timeout?)
                      │
                      ├─ 复用 Pi 内置 shell 管道（OutputAccumulator / 截断 / 超时 / 进程树 / 渲染）
                      └─ spawn niu.exe -c <command>  (cwd = ctx.cwd, env = getShellEnv() + PI_*)

模型 ──tool call──▶ powershell(...)   ← 原生内置，未改动，两者互不影响
```

要点：

1. **不重写执行器。** `createBashToolDefinition(process.cwd(), { operations: createLocalBashOperations({ shellPath: niu }) })` 拿到完整定义，再 `{...def, name: "niubash", ...}` 改名注册 —— `renderCall` / `renderResult` / `outputSchema` 随对象展开保留。
2. **`defaultActive: false`**：注册为未激活，由 `settings.json` 的 `defaultTools` 显式开启，删一项即回滚。
3. **降级**：加载期只做一次 `statSync().isFile()` 探测（不启动后台资源、不跑 `niu doctor`）。
   - 找到且是文件 → 正常注册。
   - 未找到 → 仍注册 `niubash`（同一 schema），`execute` 抛可操作错误并列出所有探测路径；会话启动时若该工具已启用，`ui.notify` 一次。
   - 路径存在但**不是文件**（如 `PI_NIUBASH_PATH=C:\Windows`）按“未找到”处理，错误列表逐个标注 `(not a file: a directory or another special file)`。
   - 解析顺序：`PI_NIUBASH_PATH`（权威，指向不存在/非文件则报错而非静默回退）→ `PATH` → `%LOCALAPPDATA%\Programs\Niubash\niu.exe` → `%ProgramFiles%\Niubash\niu.exe`。
   - `statSync` 失败但 `access(F_OK)` 成功（Windows Store alias / ACL 特例）返回 `verified:false` 候选，由 spawn 裁决；真实目录仍因 `statSync` 报 `isDirectory` 而被拒绝。单一测试 seam 为 `kindOf`，不再使用“存在即文件”的 `exists` 注入。
   - 降级信息保留每个候选的 `source` 与 `kind`：stub 错误与 `session_start` 通知都按来源解释，PATH 派生的非文件不会归因到 `PI_NIUBASH_PATH`；同一路径只列一次。未展开的 `%VAR%` 给出专门提示（不新增变量展开）。
   - 降级 stub 使用独立的 `UNAVAILABLE_DESCRIPTION` / `UNAVAILABLE_SNIPPET` / `UNAVAILABLE_GUIDELINES`，不得复用“优先 niubash / 在 powershell 之前”的规则（两条互斥指令会同时进入 `<rules>`）。
   - 非 Windows 平台由 `isSupportedPlatform()` 直接跳过：不注册工具、不注入规则（Niubash 在 Linux/macOS 上是 `niu`，不是 `niu.exe`）。
4. **零环境副作用**：不调 `pi.setActiveTools`、不改进程 env、不动 `getShellEnv()`；`powershell` 工具与 `codemode` 行为不变。
5. **启动错误边界**：spawn 指引只包在 `operations.exec` 边界，仅覆盖 `getShellConfig`/`spawn` 启动失败（含 `Custom shell path not found`、`ENOENT`/`EACCES`、`EFTYPE`、`ENAMETOOLONG`/`E2BIG`）；timeout、abort、cwd、`timeout<=0` 与输出临时文件 `open`/`read` 错误保持原文，替换错误保留原 `code` 与 `cause`。
6. **pi-web subagent**：入口文件命名为 `src/niubash.ts`，使 pi-web 的稳定 basename selector `ext:niubash` 可用；插件仍 `defaultActive:false`，不自动改写用户 profile、不调用 `setActiveTools`。

模块划分（便于无 SDK 单测）：

| 文件 | 职责 | 运行时依赖 |
|---|---|---|
| `src/niu.ts` | 纯路径解析（可注入 `env` / `exists` / `platform`） | `node:fs`、`node:path` |
| `src/prompt.ts` | 工具名、description、snippet、guidelines、错误文案、截断常量 | 无 |
| `src/tool.ts` | 把 SDK 的 shell 管道包装成 `niubash` 定义；不可用时的 stub | 仅 `import type` |
| `src/niubash.ts` | 扩展入口：解析 → 注册 → 提示 | SDK + 上述模块 |

---

## 4. 工具契约

### 4.1 参数

```jsonc
{ "command": "string", "timeout": "number (seconds, optional)" }
```

沿用内置 shell 的 schema（`command` / `timeout`），不新增字段；不可用 stub 复用同一 schema，保证旧会话的 tool call 仍能通过校验。

### 4.2 `description`（实际正文见 `src/prompt.ts`）

必须包含每次调用都要知道的常驻契约：Niubash 身份（GNU bash 方言、native Windows、无 PTY）、每次调用都是新的 `niu -c` 进程（`cd`/`export`/函数不跨调用保留，rc/插件不加载）、stdout/stderr 合并与非零退出即错误、命令行约 32K 上限（长脚本写文件再执行）、路径高频边界（`C:/...`、`/c/...` 方言与 native `C:\...` 不一致；`/tmp` 仅 shell 可用，native 用 `$TEMP`/`cygpath`）。**不写精确截断（2000 行/50KB）、默认超时、toolbelt 名单或版本号**：这些运维细节由 `skill/SKILL.md` 按需提供；版本号随 Niubash 升级漂移，精确版本只留在本文/README 的“验证于”段落。

### 4.3 `promptSnippet` / `promptGuidelines`

- snippet：`Run bash-syntax commands on Windows (Niubash: no WSL/MSYS)`
- guidelines（扁平追加到 `<rules>`，每条必须点名工具）：
  1. 默认 shell：命令行工作优先于 `powershell`
  2. `powershell` 只用于 PowerShell 原生能力
  3. 不用 shell 替代 `read` / `grep` / `find` / `ls` / `edit`

> 第 3 条刻意不与 Pi 自带规则（`Use read to examine files instead of cat or sed.`）冲突：niubash 抢的是 "shell 命令"，不是 "文件工具"。

### 4.4 结果语义

| 场景 | 结果 |
|---|---|
| 正常退出 0 | `content` 文本；`structuredContent = { output, truncated, exit_code, wall_time_seconds }` |
| 非 0 退出 | 同上 + `isError: true`，尾部 `Command exited with code N` |
| 超时 | 抛错，含已捕获输出 + `Command timed out after N seconds`；`taskkill` 异步（只发不等待），进程树需轮询确认 |
| 超 2000 行 | 保留尾部 + `[Showing lines X-Y of Z …]`，`truncatedBy: "lines"`、`lastLinePartial: false` |
| 多行合计超 50KB | 保留整行直到字节上限 + `[Showing lines X-Y of Z (50.0KB limit) …]`，`truncatedBy: "bytes"`、`lastLinePartial: false` |
| 单行超 50KB | 保留该行尾部 + `[Showing last 50.0KB of line N (line is …) …]`，`lastLinePartial: true` |
| `niu` 缺失 | `isError: true`，列出探测路径并逐个标注 `(not found)` / `(not a file: a directory or another special file)`；按来源解释，不无条件归因或断言未安装 |
| `timeout` ≤ 0 | Pi 拒绝：`Invalid timeout: must be a finite number of seconds`（0 是有限数，措辞来自上游） |
| 命令行过长 | 包装为 `Command line too long … about 32K characters`，附“写入文件再执行”的出路 |
| 取消（signal） | 进程树 `taskkill /F /T`（同样 **best-effort**），返回 `Command aborted` |

### 4.5 codemode

`exposure` 保持默认 `direct`：模型直调；脚本可 `await tools.niubash({ command })` 直接拿带 `exit_code` 的对象。

**两套 payload，不要混淆：**

- 模型直调：`content[].text` 按 2000 行 / 50KB 截断，`details.truncation` / `details.fullOutputPath` 描述文本截断。
- `codemode`：只拿 `structuredContent`。`output` 是 head+tail 合计约 1MB 的切片，中间有 `[... N bytes omitted ...]` 标记；`truncated` 指 **1MB 上限**，`full_output_path` 只在该上限触发时出现。它与文本截断无关，脚本若需更少输出应自行裁剪 `output`。

---

## 5. 与 Pi 内置工具的关系：`git` / `rg` / `ls` / `find` 会冲突吗？

**结论：不会冲突。**

### 5.1 工具层——无重叠

`niubash` 是新增的第 9 个工具名，不覆盖 `read` / `write` / `edit` / `grep` / `find` / `ls` / `powershell`。

### 5.2 进程层——Pi 自己调用的二进制不受影响

| 内置工具 | 实际调用 | 走 PATH？ |
|---|---|---|
| `grep` | `ensureTool("rg")` → 绝对路径 `~/.pi/agent/bin/rg.exe` | 否 |
| `find` | `ensureTool("fd")` → 绝对路径 `~/.pi/agent/bin/fd.exe` | 否 |
| `ls` / `read` / `write` / `edit` | 纯 Node `fs`，无外部进程 | 否 |
| `powershell` | `where pwsh.exe` → `C:\Program Files\PowerShell\7\pwsh.exe` | 解析一次 |

Niubash 只给**自己 spawn 的子进程**前置 `winuxcmd\{usr/local/bin, usr/bin, bin,}`；Pi 进程的 `PATH` 与 `getShellEnv()` 不变。

### 5.3 命令层——"换实现"，不冲突

| 命令 | Pi 外部（pwsh/系统） | niubash 内部 |
|---|---|---|
| `git` | `C:\Program Files\Git\cmd\git.exe` | **同一份**系统 Git 2.56.0（1.5.1 保留宿主 `PATH` 前缀优先；niugit 2.56.0.windows.4 在 `winuxcmd\usr\bin\git.exe`，需全路径） |
| `rg` | `.pi\agent\bin\rg.exe` 15.2.0 | winuxcmd ripgrep 15.2.0 |
| `ls` `find` `grep` `sed` `awk` | 系统/自备 | WinuxCmd 1.2.2 applet（`sed` 由 winuxcmd 二进制直接承担，`type`/`type -a` 一致） |
| `tar` | `C:\Windows\System32\tar.exe`（bsdtar 3.8.9） | 同一份系统 bsdtar（**不是** WinuxCmd applet） |

实测（1.5.0 期）：niugit 与系统 git 共用同一份全局 gitconfig；niugit 提交 `b6292df` 可被系统 git 读到；两者 rg 同版本同 rev。1.5.1 上 `git` 已回落到系统 Git，差异仅剩 `rg`/`ls` 等 applet。对策：description、guideline 3、skill 的路径契约与全路径逃生舱。

### 5.4 两个"看起来像冲突"但不是的点

- **Pi 内置 `bash` 工具**（当前未启用）：Windows 上解析到 `WindowsApps\bash.exe`（WSL 启动器）。我们不注册 `bash` 名字，也不改变它的语义。
- **`/tmp`**：在 shell 路径位置与可识别的 argv 操作数中，`/tmp` 映射到 Windows 临时目录（`TMPDIR`，回退 `%TEMP%`），也正是 Pi 存 `pi-bash-*.log` 全量输出的位置 —— shell 里可以直接 `cat`，是协同。native 代码/配置与 Pi 的 `read`/`grep`/`find`/`ls`/`edit` 不翻译字面 `/tmp/...`（Windows 按 `<当前盘>:\tmp` 解析），需用 `$TEMP` 或 `cygpath -w`（详见 `skill/SKILL.md`）。

---

## 6. 交付物与安装

### 6.1 仓库结构（公开标准）

```
pi-niubash-windows/
├─ .github/workflows/ci.yml     # ubuntu + windows npm test；ubuntu typecheck（含 tsc 断言）
├─ .editorconfig .gitattributes .gitignore
├─ LICENSE                      # MIT
├─ README.md                    # 使用者文档
├─ CHANGELOG.md                 # Keep a Changelog
├─ CONTRIBUTING.md
├─ package.json                 # pi.extensions / pi.skills / files / peerDependencies
├─ tsconfig.json                # noEmit + erasableSyntaxOnly（配合 Node 类型剥离）
├─ src/
│  ├─ niubash.ts                # 扩展入口（平台闸门 + 注册）
│  ├─ tool.ts                   # shell 管道包装 + spawn 错误指引
│  ├─ niu.ts                    # 纯路径解析 + isSupportedPlatform
│  └─ prompt.ts                 # 名称/描述/guidelines/文案
├─ skill/
│  ├─ SKILL.md                  # Pi 语境重写版（英文）
│  └─ references/               # 4 篇上游文档 + ATTRIBUTION.md + 上游 MIT LICENSE 正文
├─ docs/
│  ├─ DESIGN.md                 # 本文
│  ├─ ACCEPTANCE-METHOD.md      # 验收方法：探针、预算、残留检查
│  ├─ ACCEPTANCE.md             # 第一轮验收报告（含复核更正）
│  └─ REVIEW-R2.md              # 第二轮复核
└─ test/
   ├─ unit.test.mjs             # node:test，无需 Niubash/Pi
   └─ smoke.mjs                 # 需真实 niu + SDK，可跳过
```

`package.json` 关键字段：

```json
{
  "type": "module",
  "pi": { "extensions": ["./src/niubash.ts"], "skills": ["./skill"] },
  "files": ["src", "skill", "docs/DESIGN.md", "README.md", "CHANGELOG.md", "LICENSE"],
  "engines": { "node": ">=22.19.0" },
  "peerDependencies": { "@earendil-works/pi-coding-agent": "*" }
}
```

> **peerDependencies 决策**：按 Pi `docs/packages.md`（host-provided packages 用 `"*"`，且不随包捆绑）：Pi 对托管 npm/git 包会抑制自动 peer 安装，范围写死不会改变安装行为；真实 API 下限由本仓库 devDependency `^1.5.2` 与 smoke 验证表达，而不是包管理器范围。`engines.node` 对齐当前 SDK 的 `>=22.19.0`。

> `files` 只发布 DESIGN.md；`ACCEPTANCE.md` / `REVIEW-R2.md` / `ACCEPTANCE-METHOD.md` 是仓库内的验收证据，不进入 npm 包。

> 选包内 `skills` 而非复制到 `~/.pi/agent/skills/`：单一源码位置，`pi install` 一次即同时交付工具与 skill。上游 skill bundle 保留不动，便于与 `skill/references/` 快照 diff。

### 6.2 settings 变更（共两处，先备份）

```jsonc
{
  "packages": [ ..., "./pi-niubash-windows" ],
  "defaultTools": [ "read", "powershell", "niubash", "edit", "write", "codemode", "grep", "find", "ls" ]
}
```

- `packages` 由 `pi install ./pi-niubash-windows` 写入；**实际写入的是纯字符串条目**（对象形状 `{source, extensions, …}` 下游也接受，但不是本机 pi 的写法）。
- `defaultTools` 手工追加 `niubash`（现有列表是 replace 语义的全量清单，因此写纯名字）。

### 6.3 生效

`pi install` → 备份并改 `settings.json` → **新开会话**（`/reload` 若可用则先用）。pi-web 是否热重载不作依赖。

---

## 7. Skill（R3 后重写）

原则：**工具描述负责每次调用必须知道的常驻契约**（身份、一次一个新进程与状态重置、退出语义、32K、高频路径边界、shell 选择）；`SKILL.md` 按需承载运维细节（精确截断、超时规则、toolbelt 解析、路径边界）与症状路由，正文约 8KB。

### 7.1 主 Skill 的职责

- “何时加载”的英文症状触发：路径看起来不对、`pwd` 显示 `/c/…`、命令缺失、rc/plugin、wpm、DAP。
- 工具内行为差异：一次调用一个 `niu -c` 进程；不要为了回到 bash 语义而嵌套（`cmd`/WSL 仅用于各自原生语义）；`--ec` 不解决 32K；codemode 的 1MB 结构化 payload 与文本截断不同。
- 描述不再携带的常驻运维事实：toolbelt 解析、精确输出截断与 `details.fullOutputPath`、默认超时/`timeout > 0`、`/tmp` 的 shell-only 边界（含 native-code 桥接）。
- `pwd`/`$PWD` 输出 `/c/…` 方言、native child 收 `C:\…`，不能拿输入字符串直接等值比较。
- 无 PTY：不要在本工具内启动交互式 `niu --debug`；用真实 niu TTY 或 DAP client。
- 每个症状先给现场验证命令，再指向 references；references 是离线 fallback，不删除。
- provenance/update 流程指向 `references/ATTRIBUTION.md`。

### 7.2 有意不重复的内容

调用参数、退出码、32K 上限与 niubash-vs-powershell 分工只在工具描述里；文本截断、默认超时、toolbelt 解析与路径边界改由 Skill 的 “Facts the description leaves here” 和路径章节负责。README 不再声称 Skill “不重复 description”——它只承诺“不重复常驻契约”。

### 7.3 references

保留逐字上游快照：`paths.md`、`prompt-plugins.md`、`quickref.md`、`wpm.md`，外加 `ATTRIBUTION.md` 与上游 MIT 正文。现场可查时优先 `command -v`、`niu doctor`、`help -s '*'`、`wpm installed`；快照用于离线复核与 provenance。

---

## 8. 实施阶段

| 阶段 | 内容 | 状态 |
|---|---|---|
| P1 | 仓库骨架：LICENSE/.gitignore/.gitattributes/.editorconfig/package.json/tsconfig/CI | ✅ |
| P2 | 文档：README / CHANGELOG / CONTRIBUTING / 本文 | ✅ |
| P3 | `skill/SKILL.md` 重写 + `references/` 与 ATTRIBUTION 落地 | ✅ |
| P4 | `src/*` 实现 + `test/*`（单测 + smoke） | ✅ |
| P5 | `pi install ./pi-niubash-windows` + `settings.json` 两处变更 + 新会话验收 | ✅（2026-11-14 19:28） |

---

## 9. 验收清单

**A. 工具行为**

1. `echo 你好; pwd; command -v ls` → 中文正确、路径 `/d/...`、ls 指向 winuxcmd
2. `for i in $(seq 1 3000); do echo "line $i"; done` → 保留**最后 2000 行（1001–3000）** + `[Showing lines 1001-3000 of 3000 … Full output:]` 路径，且该文件可 `cat`
3. `exit 3` → `isError`，`Command exited with code 3`
4. `sleep 5` + `timeout: 1` → 超时错误；`taskkill` 异步，需用 `$$` / `$!` + 有界轮询确认进程消失（不得以“返回时计数 0”作同步断言）
5. heredoc + 管道：`cat <<EOF | tr a-z A-Z` → `HELLO`
6. `git --version` → `2.56.0.windows.4`（宿主 `PATH` 前缀优先）；`command -v git` 与 `type -a git` 的第一项须一致；niugit 需全路径 `"$LOCALAPPDATA/Programs/Niubash/winuxcmd/usr/bin/git.exe" --version` → `2.56.0.windows.4.niugit`

**B. 共存**

7. 同一轮同时调用 `powershell`（`$PSVersionTable.PSVersion` → 7.6.10）与 `niubash`（`echo $BASH_VERSION`）→ 两者成功
8. `codemode` 内 `tools.niubash({command:"echo ok"})` → `exit_code: 0`
9. `powershell` 无回归（`Get-ChildItem`、`$env:PATH`）
10. `read`/`grep`/`find`/`ls`/`edit`/`write` 无回归

**C. Skill**

11. 技能列表可见 `niubash`；`/skill:niubash` 可加载；正文含英文句 "One niubash tool call is one niu -c <command>"（不再要求中文字面）
12. `references/paths.md` 相对路径可解析

**D. 回滚**

13. 删 `defaultTools` 中 `niubash` → 新会话不再暴露该工具；`pi remove` → 工具与 skill 同时消失

**E. 边界与降级（第二轮补）**

14. `PI_NIUBASH_PATH` 三态：有效文件 → 正常；失效路径 → 未找到并列出；目录/非文件 → `kind: "other"` 且错误含 “not a file: a directory or another special file”；Store alias/ACL 特例为 `verified:false` 候选
15. 降级 stub：`description` / `snippet` / `guidelines` 一致（不得出现“优先 niubash / 在 powershell 之前”），`session_start` 有警告；非 Windows 平台不注册
16. 截断三边界：2000 行（`truncatedBy=lines`）、50KB（`truncatedBy=bytes`）、单行超限（`lastLinePartial=true` + `[Showing last 50.0KB …]`）
17. structured 1MB：`tools.niubash` 的 `output` 约 1MB、含 `[... N bytes omitted ...]`、`truncated:true` 且 `full_output_path` 存在
18. 取消（`AbortSignal`）：返回 `Command aborted`、保留已捕获输出、`taskkill` 异步需轮询确认
19. 命令行上限：40K 命令 → `Command line too long … about 32K characters`，不得只抛 `spawn ENAMETOOLONG`
20. 版本漂移：`DESCRIPTION` / `PROMPT_GUIDELINES` 不含 `x.y.z` 或 `x.y` 形式的硬编码版本

---

## 10. 风险与对策

| 风险 | 影响 | 对策 |
|---|---|---|
| niugit/winuxcmd 抢占 `git`/`rg` | 模型误判工具版本 | description 提醒“可能是 bundled builds” + skill 的 toolbelt 表；全路径逃生舱；实测同 config、同 rg 版本 |
| `createBashToolDefinition` 忽略 `shellPath` | 静默退回 Git Bash | 强制走 `operations: createLocalBashOperations({shellPath})`；smoke 断言 `command -v ls` 指向 winuxcmd |
| 临时文件前缀固定 `pi-bash-` | 仅外观 | README 说明，不 fork 内部实现 |
| `-c` 极端引号破例（rubash#3511，**1.5.1 已修**） | 1.5.0 上管道成员的“双引号参数 + 命令替换 + 撇号”会把 `'` 变成 U+0017，argv 静默篡改；`--ec` 同样复现 | 1.5.1（engine `rubash git 649b3be`）逐字节复核通过：反引号/`$( )`/混合三种载体均得 `it's now`；README/SKILL/DESIGN 已把 workaround 限定为“仅 1.5.0 宿主”；需求下限提到 1.5.1；smoke 探针现走严格分支（`["it's now"]`），仍保留 U+0017 的 known-issue 提示以覆盖旧宿主 |
| niu 未安装/被卸载 | 工具不可用 | 降级 stub + 安装指引；`PI_NIUBASH_PATH` 可覆盖 |
| pi-web 不支持热重载 | 改动后不生效 | 以新开会话为准 |
| 无 PTY | `ssh -t`/`vim`/`tmux` 失效 | description 明示，交给 pwsh/WSL |
| 与 `powershell` 误用 | 模型选错 shell | guidelines 1/2 明确分工 |
| `tar` 归属误判 | 文档把系统 bsdtar 当成 WinuxCmd applet | README/DESIGN/SKILL 分开列出；不再写“全是 WinuxCmd” |
| Windows 命令行上限（约 32K） | 长命令 `spawn ENAMETOOLONG` | `execute` 包装为可操作错误；DESCRIPTION/README/SKILL 同时说明；`--ec` 不解决 argv 长度 |
| 模型可见文本写死版本号 | Niubash 升级后提示长期说错版本 | description/guidelines 完全 version-free（含两段式）；精确版本留在“验证于”段落 |
| 非 Windows 平台安装 | stub + “优先 niubash”规则污染其他平台 | `isSupportedPlatform()` 直接不注册；README 说明 Windows-only |
| 扩展注册与 `--tools` 解析的竞态 | `pi --print --tools <含扩展工具>` 偶发 0 工具（Pi 1.5.2，未定因） | 禁止用 `--tools` 做暴露门禁；改用 `session_start` 探针（见 ACCEPTANCE-METHOD） |

---

## 11. 回滚

1. `settings.json` 删除 `defaultTools` 中的 `niubash`；
2. `pi remove ./pi-niubash-windows`（或删 `packages` 条目）；
3. 新开会话。源码目录可保留，无其他足迹（不改 `~/.pi/agent/extensions`、不改 `shellPath`、不写 `~/.niubashrc`）。

---

## 12. 后续（本次不做）

- 接管 `!` / `!!`（`user_bash` → niu）
- 发布 `npm:pi-niubash-windows` 供其他机器安装
- 用 `exposure: "codemode"` 让 `codemode` 默认经脚本调用（当前保持 `direct`）
- 可选 `PI_NIUBASH_ENCODED=1`：命令统一走 `niu --ec`（base64）以避免任何引号争议