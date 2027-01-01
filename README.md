# 部门方案与工作总结 · department-writing

把零散的周报、项目台账和会议记录整理成中文工作总结、进度汇报或管理方案。适合高校实验室、研发团队和行政部门，可在 **Codex** 和 **Google Antigravity（反重力）** 中使用。

[快速安装](#快速安装) · [使用示例](#使用示例) · [更新与排错](#更新与排错)

## 能帮你做什么

| 手头的材料 | 适合生成的文稿 | 重点处理 |
| --- | --- | --- |
| 每周进度、月末台账 | 月度总结及下月重点安排 | 合并重复记录，区分当月增量与全年累计 |
| 测试报告、交付记录、用户反馈 | 项目进度汇报 | 分清已开发、已试用、已验收，列出需要协调的事项 |
| 项目目标、人员分工、截止日期 | 专项工作方案、实施方案 | 写明负责人、里程碑、交付物和验收标准 |
| 考勤、请假、项目延期等要求 | 管理方案、管理办法、实施细则 | 区分阶段安排与长期规则，补充例外处理和反馈路径 |
| 导师安排、学员基础、实践任务 | 培训与带教方案 | 分阶段设计练习、独立作品和评价方式 |
| 已有草稿、多个版本 | 审稿及修订稿 | 检查日期、责任、数据和附件是否一致，标出待核信息 |

**一个例子**（虚构数据）

> 原始记录：第二周累计迁移5张表，月底累计迁移9张，其中7张通过复核。月计划12张。

可整理为 **完成9张业务表迁移，7张通过复核。** 截至月底，已迁移的9张表中有2张待复核，另有3张尚未迁移。下月优先安排复核，并明确剩余3张表的迁移日期。

## 快速安装

安装时选一种范围即可。下列命令可在 Windows PowerShell、macOS 或 Linux 终端运行，需要先安装 [Git](https://git-scm.com/downloads)。本技能只包含写作指令、参考资料和界面配置，无需安装 Python 或 Node.js。

### 方式一 · 当前项目使用，两个工具共用

在项目根目录打开终端，运行以下命令，然后用 Codex 或反重力打开该项目。

```sh
git clone https://github.com/ACDM27/department-writing.git .agents/skills/department-writing
```

若要把技能文件随项目一起提交，建议采用下方 ZIP 方式，避免在已有仓库中嵌套另一个 Git 仓库。

### 方式二 · 所有项目使用

**Codex** 用户级安装

```sh
git clone https://github.com/ACDM27/department-writing.git "$HOME/.agents/skills/department-writing"
```

**Google Antigravity（反重力）** 全局安装

```sh
git clone https://github.com/ACDM27/department-writing.git "$HOME/.gemini/config/skills/department-writing"
```

想在两个工具的所有项目里使用，可分别运行这两条命令。已安装同名技能的用户请先检查原目录，避免重复加载或覆盖本地修改。

### 方式三 · 不用 Git，下载 ZIP

1. [下载最新 ZIP](https://github.com/ACDM27/department-writing/archive/refs/heads/main.zip)，解压后将 `department-writing-main` 更名为 `department-writing`。
2. 将整个文件夹复制到所选的技能目录。当前项目使用 `.agents/skills/`，Codex 用户级使用 `~/.agents/skills/`，反重力全局使用 `~/.gemini/config/skills/`。`~` 代表用户主目录。
3. 检查文件夹内能直接看到 [SKILL.md](SKILL.md)、[agents](agents) 和 [references](references)，不要多套一层目录。

## 使用示例

安装后新建会话。Codex 输入 `$` 选择 `department-writing`，反重力输入 `/department-writing`。附上材料或指定当前项目中可读取的文件。下面两种调用方式可以互换前缀。

### Codex · 月度总结及下月计划

```text
$department-writing 根据我上传的四份周报，写一份给部门例会使用的月度总结及下月安排。
按项目归类，每项用一句话概括成果。区分当月完成和累计完成，
把缺少依据的数字列在文末待核清单。下月计划附责任、节点和验收依据。
```

### 反重力 · 项目进度汇报

```text
/department-writing 阅读当前项目的测试记录、版本说明和交付清单，
写一份面向非技术负责人的进度汇报。先概括目前能演示什么，
再说明实测效果、尚未验证的能力和需要协调的事项。全文控制在1000字以内。
```

### 管理方案与审稿

- **起草方案**　为期两周的新人实训，拟一份带教方案。围绕每日任务、导师反馈、作品演示和补测安排展开，未确定的时间标为拟议。
- **审查制度**　检查附件中的项目管理办法，找出责任冲突、延期审批缺口及无法验收的条款。先列修订理由，再给完整修改稿。

## 更新与排错

Git 安装可在技能文件夹内运行 `git pull --ff-only`。例如更新当前项目中的版本，在项目根目录运行：

```sh
git -C .agents/skills/department-writing pull --ff-only
```

- **技能未出现**　确认已打开正确的项目，检查路径末尾是 `department-writing/SKILL.md`，再重启客户端。
- **提示目录已存在**　检查是否为本仓库的克隆。ZIP 安装请先备份本地修改，再下载新版替换。
- **无法读取飞书或生成 Word**　技能负责写作与审校。读取飞书、创建云文档或导出 Word 需要宿主工具具备相应能力与授权，也可直接粘贴脱敏后的原始材料。
- **正式报送前**　请核实数字、奖项、审批状态及责任分工，按单位现行模板定稿。不要把内部材料或访问凭据提交到公开仓库。

进一步阅读：[方案与管理文本](references/plans.md) · [总结与工作安排](references/reports.md) · [Codex 技能文档](https://learn.chatgpt.com/docs/build-skills) · [Antigravity 技能文档](https://antigravity.google/docs/migration/workflows-to-skills/)
