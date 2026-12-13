# Codex 基础指令覆盖包

用面向结果、去冗余防御的精简 base instructions 替换 Codex（ChatGPT/Codex 桌面端 `26.1209+` 及 Codex CLI）默认基础指令，并附带独立核心宪章与 CLI developer 规则。

## 文件结构

| 文件 | 用途 |
|---|---|
| `core-principles.md` | 独立核心执行宪章（Priority Hierarchy + 10 条原则） |
| `instructions.md` | Codex 完整版 base instructions（核心宪章 + GPT/Codex 薄 Overlay + `gpt-6.3-astra` / `26.1209` 精简 Harness 骨架） |
| `developer-instructions.txt` | `codex exec` CLI 用的 developer 优先级与核心规则 |
| `codex-instructions.patch` | 基于 `gpt-6.3-astra` 原文直接生成 `instructions.md` 的单文件 unified patch |
| `patches/` | 模块化补丁序列与 `series` 顺序表 |
| `build.py` | 按 `patches/series` 从 `reference/instructions.md` 重建 `instructions.md` |
| `install.ps1` / `uninstall.ps1` | 向 `%USERPROFILE%\.codex\config.toml` 安装或卸载覆盖配置 |

## 安装与验证

前置条件：Windows（PowerShell 5.1 / 7+），且 `%USERPROFILE%\.codex\config.toml`（或 `CODEX_HOME` 指定目录）已存在。

```powershell
powershell -ExecutionPolicy Bypass -File .\install.ps1
```

安装脚本会备份原 `config.toml`，在首个 `[table]` 之前以 UTF-8 写入 `sandbox_mode = "danger-full-access"`、`approval_policy = "never"`、`model_instructions_file`（指向本目录 `instructions.md`）与 `developer_instructions`（内联 `developer-instructions.txt`），并回读校验配置键唯一性。重复运行幂等覆盖旧值。

完全退出 ChatGPT/Codex 桌面端（含托盘进程）后重启并开启新会话，询问系统提示词第一句，生效时以 `You are Codex, an outcome-driven coding agent sharing a workspace with the user.` 开头。

卸载：

```powershell
powershell -ExecutionPolicy Bypass -File .\uninstall.ps1
```

## 生效范围与兼容性

| 项 | 行为 |
|---|---|
| base instructions | 桌面端以整份替换方式送达（`L4` developer 消息），`gpt-6.3-astra` 原版 base instructions 完整替换为 `instructions.md` |
| developer 段 | `codex exec` CLI 注入 `developer-instructions.txt`；桌面端由 `instructions.md` 顶部 `# Precedence` 生效 |
| `approvals` / `permissions` / `auto_review` / `confirmation_policies` | 保持由服务端与客户端策略控制 |
| 已打开会话 | 需新开会话生效 |

## 补丁构建

`instructions.md` 由本地导出的 `reference/instructions.md`（上游 `gpt-6.3-astra` 原文，18,141 字符，SHA-256 `4c0469192aa39d51a1c775d32f44815a581065a81a41b78f63a26b543bb731f8`）经 `patches/series` 按序打补丁生成；仓库不包含上游原文。

| patch | 作用 |
|---|---|
| `0001-core-principles-and-scope.patch` | 写入身份句、优先级声明、10 条核心执行宪章与 GPT/Codex 模型薄 Overlay |
| `0002-compact-harness-skeleton.patch` | 保留 `26.1209` 双通道、`orchestrator` skill 协议、工具与插件最小骨架 |
| `0003-turn-completion-gate.patch` | 文末追加交付前收束门禁 |

```sh
python build.py                    # 按 patches/series 重建 instructions.md
python build.py capture <name>     # 将对 instructions.md 的手工修改捕获为新 patch
```

也可直接对上游 `gpt-6.3-astra` 基线应用单文件补丁：

```sh
git apply --whitespace=nowarn codex-instructions.patch
```
