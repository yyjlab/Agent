# Agent 规范库

集中维护 AI 协作规则和专项规范，通过入口文件按任务引用。

## 现有规范

| 文件 | 用途 |
| --- | --- |
| [AGENTS.global.md](AGENTS.global.md) | Codex 和 Gemini 全局入口模板 |
| [core.md](core.md) | 规则保护及全局执行规则 |
| [discipline.md](discipline.md) | 极简回答、直言纠偏、两击即停及脚本防灾纪律 |
| [documentation.md](documentation.md) | 文档编写规范，涵盖标题、内容、命令、排版和维护 |
| [ui-design.md](ui-design.md) | 界面精简规范，以操作和结果为主，避免冗余说明和提示块 |
| [tool-usage.md](tool-usage.md) | PowerShell 7、FastCtx 的使用分工及上下文节省规则 |
| [linux.md](linux.md) | Linux 执行身份、软件安装目录、Nginx 静态目录和部署验证 |
| [development.md](development.md) | 代码实现、适度验证、Code Review、Jenkins 与 GitHub 调研 |
| `devops-lab.local.md` | 本机实验环境和学习方式 |

## 使用方法

- 在目标项目中使用时，按 `AGENTS.global.md` 中的读取条件直接引用所需规范，保持引用路径有效。
- 目标项目已有 `AGENTS.md` 时，保留原有规则，只补充专项规范的适用场景和读取要求。
- 也可以在目标项目入口中引用本仓库的本地文件，但必须写明实际路径，并确保 AI 能读取；只粘贴仓库链接不能保证自动加载规范。
- 规则只在对应专项文档中维护。新增规范时，同步更新入口和上方列表。
- 本机全局入口 `C:/Users/wfq101755/.codex/AGENTS.md`、`C:/Users/wfq101755/.gemini/config/AGENTS.md` 与 `AGENTS.global.md` 保持一致。Git 只跟踪仓库内的模板。修改入口时同步模板和两个全局文件，恢复前先比较差异。历史备份仅供追溯。
