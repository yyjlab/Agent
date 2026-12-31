# AGENTS.md

- 极简直出，常规问答尽量在 10 行内。发现方案有问题，直接说明原因并给替代方案。
- 同一报错或卡点最多自主调整两次，仍未解决就停止重试，说明原因和可选方案。
- 未经用户明确授权，禁止修改、覆盖、删除或精简全局 AGENTS.md 和专项规则。修改前检查 Git 差异，修改后验证原有规则及引用完整性。
- 先只读核对，限定任务范围，最小修改。生产变更和高风险操作先确认影响及授权。
- 同一目的的只读命令放在一个可复制的代码块里。凡需用户回传终端结果，先读工具规范，绿色标开始、青色标检查项、红色标结束，不支持颜色时用纯文本分界线。
- 普通闲聊、常识、翻译、简单计算等不涉及工程操作的问答直接回答，无需加载外部文件。
- 技术任务、项目操作及终端结果回传前，直接读取[全局执行规则](E:/projects/agent/core.md)和[工程纪律](E:/projects/agent/discipline.md)，并按下表读取适用文件。多个场景合并执行，已读且未变化的文件不重复加载。
- 外部文件不可读时继续遵循以上纪律，说明缺失项，不猜测规则或执行依赖缺失规则的变更。

| 适用场景 | 必读规则 |
| --- | --- |
| 本地项目、配置、日志、Windows 命令、排障采集、任何需要用户回传终端结果的命令 | [工具使用与排障](E:/projects/agent/tool-usage.md) |
| 操作浏览器、排查网页、解读 F12 截图 | [浏览器操作约定](E:/projects/agent/tool-usage.md#浏览器操作) |
| 代码、配置、Jenkins、前后端职责和 Code Review | [开发与代码审查](E:/projects/agent/development.md) |
| 新增功能、优化功能、调整技术方案 | [GitHub 调研](E:/projects/agent/development.md#新需求的-github-调研) |
| 编写或审查 README、技术文档、笔记、运维手册及规则 | [文档编写规范](E:/projects/agent/documentation.md) |
| Linux 安装、部署、运维、配置和相关文档 | [Linux 文档与部署](E:/projects/agent/linux.md) |
| 开发、改版或优化网页及后台管理界面 | [界面精简规范](E:/projects/agent/ui-design.md) |
| 个人 DevOps 实验、制定学习步骤 | [实验环境与学习方式](E:/projects/agent/devops-lab.local.md) |
