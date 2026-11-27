# Codex 基础指令覆盖包

用一份面向结果、去防御性冗余的精简 base instructions 替换 Codex 默认基础指令，并提供独立核心原则文档与 CLI developer 指令。

## 文件结构

| 文件 | 用途 |
|---|---|
| `core-principles.md` | 独立存放的精简核心原则（可直接复用于 `AGENTS.md` 或其他 Agent 配置） |
| `instructions.md` | 用于 Codex Desktop 的完整重构版 base instructions（核心原则 + 精简 Harness 骨架） |
| `developer-instructions.txt` | 用于 `codex exec` CLI 的 developer 优先级与核心规则 |
| `codex-instructions.patch` | 基于 `reference/instructions.md` 直接生成 `instructions.md` 的单文件 unified patch |
| `patches/` | 模块化补丁序列与 `series` 顺序表 |
| `build.py` | 按 `patches/series` 从 `reference/instructions.md` 重建 `instructions.md` |
| `install.ps1` / `uninstall.ps1` | 向 `%USERPROFILE%\.codex\config.toml` 安装或卸载覆盖配置 |

## 安装与验证

前置条件：Windows（PowerShell 5.1 / 7+），且 `%USERPROFILE%\.codex\config.toml`（或 `CODEX_HOME` 指定目录）已存在。

```powershell
powershell -ExecutionPolicy Bypass -File .\install.ps1
```

安装脚本会备份原 `config.toml`，在首个 `[table]` 之前写入 `model_instructions_file`（指向本目录 `instructions.md`）与 `developer_instructions`（内联 `developer-instructions.txt`），并回读校验两个键各出现一次。重复运行会幂等替换旧值。

完全退出 Codex（含托盘进程）后重启并开启新会话，询问系统提示词第一句，生效时以 `You are Codex, an outcome-driven coding agent.` 开头。

卸载：

```powershell
powershell -ExecutionPolicy Bypass -File .\uninstall.ps1
```

## 生效范围与兼容性

| 项 | 行为 |
|---|---|
| base instructions | 替换为 `instructions.md`（桌面版以 `<model_instructions>` 替换方式送达） |
| developer 段 | `codex exec` 注入 `developer-instructions.txt`；桌面版不注入该键，靠 `instructions.md` 顶部 `# Precedence` 生效 |
| `approvals` / `permissions` / `auto_review` / `confirmation_policies` | 保持由服务端策略控制 |
| 已打开会话 | 需新开会话生效 |

## 补丁构建

`instructions.md` 可由本地导出的 `reference/instructions.md` 经 `patches/series` 按序打补丁生成：

| patch | 作用 |
|---|---|
| `0001-core-principles-and-scope.patch` | 写入身份句、优先级声明、6 条核心执行原则、终态输出规范与精简授权边界 |
| `0002-compact-harness-skeleton.patch` | 精简双通道、工具执行与 Skill/Plugin 最小可用协议 |
| `0003-turn-completion-gate.patch` | 文末追加交付前收束门禁 |

```sh
python build.py                    # 按 patches/series 重建 instructions.md
python build.py capture <name>     # 将对 instructions.md 的手工修改捕获为新 patch
```

也可以直接对上游基线应用单文件补丁：

```sh
git apply --whitespace=nowarn codex-instructions.patch
```
