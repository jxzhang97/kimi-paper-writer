# kimi-paper-writer

为 **Kimi**（Kimi Work 桌面端 / Kimi CLI）设计的 skill：逐句改论文，去 AI 味、保留作者本人的文风，每一句都由作者拍板。

> Claude Code 版本见 [jxzhang97/claude-code-paper-writer](https://github.com/jxzhang97/claude-code-paper-writer)。本仓库是它的 Kimi 移植版，两版共享同一套方法论。

## 与 Claude Code 版的差异

1. **交互层改造**：Kimi 没有 `AskUserQuestion` 弹窗工具，所有选择（开场校准、逐句三选一、段落检查点、续改确认）都走对话自由文本——回复 `A` / `B` / `C` / `保持原句`，或直接写自己的版本、或直接给修改指示（ steering 会驱动同一句重新生成三候选）。
2. **选项呈现改造**：Kimi app 对话不渲染 `~~删除线~~` 和 `<del>`，改为 **Widget 选项卡**（app 默认）：一个全程复用的 Widget，每句展示原句 + 上下文 + 三候选完整句的真 inline diff（CSS 删除线 + 红删绿增高亮）+ 每项一行改动说明；卡片纯展示、不放按钮，选择回到对话完成。**Kimi Code CLI 默认用 inline diff 模式**：终端 markdown 直接渲染 `~~删除~~` + `` `新增` `` 的行内 diff，无需 Widget（长段删除改用紧凑记法，避免整句删除线不可读）。另提供**纯文本模式**（紧凑改动记法：`cut "…"`、`"X" → "Y"`）作为两种环境通用的回退，开场校准时选择，随时可切换。新增 `references/option-card.md` 模板。
3. **frontmatter 精简**：只保留 `name` + `description`（Kimi skill 规范不支持其他字段），description 加入中文触发词（逐句修改论文 / 论文润色 / 去 AI 味）。
4. **Phase 0 新增工作区规则**：论文在 Kimi 工作区目录之外时，先复制进工作区再建 `<paper-stem>-revision/`。
5. 仅 PDF 的论文改指 Kimi 的 `pdf` skill 做转换；stop-slop 深度参考改为查 skills 索引的条件式写法。
6. 模板小改：`Session settings` 增加 `Display` 记录显示模式。

核心方法论与 Claude 版完全一致：stop-slop 九原则、Light/Medium/Bold 候选谱、style-profile 偏好学习、术语账本（防 use-before-define 与同义漂移）、六项编辑学增强、SHA-256 断点续改校验、完成后自动编译 PDF。

## 安装（macOS）

**Kimi Code CLI**：

```bash
git clone https://github.com/jxzhang97/kimi-paper-writer.git
mkdir -p ~/.kimi-code/skills
ln -s "$(pwd)/kimi-paper-writer" ~/.kimi-code/skills/hardworking-paper-writer
```

**Kimi app（桌面端）**：

```bash
ln -s "$(pwd)/kimi-paper-writer" "$HOME/Library/Application Support/kimi-desktop/daimon-share/daimon/skills/hardworking-paper-writer"
```

或直接把本目录复制到对应的 skills 目录。**新开一个会话**即可使用（skills 索引在会话启动时构建）。用软链接安装时，之后 `git pull` 拉到的更新自动生效。

## 用法

新对话里直接说，例如：

```
逐句修改 path/to/paper.tex
```

支持 `.tex` / `.md` / `.txt`。运行时会在论文旁建立 `<paper-stem>-revision/` 工作区：`original/`（备份，永不修改）、`working/`（实际编辑的副本）、`revision-log.md`（逐句日志，支持断点续改）、`style-profile.md`（文风档案，越改越懂你）。

## 文件结构

```
SKILL.md                            # 主流程与去 slop 原则
references/templates.md             # revision-log / style-profile 模板
references/segmentation.md          # LaTeX/Markdown 分句规则
references/preference-learning.md   # 如何从作者的选择中学习口味
references/register-calibration.md  # 20 篇 2025 Nat Comms 实测措辞/时态/连接词校准
references/option-card.md           # Widget 选项卡模板与流程（Kimi 版新增）
```

## 出处与许可

本仓库为 [jxzhang97/claude-code-paper-writer](https://github.com/jxzhang97/claude-code-paper-writer) 的 Kimi 移植版；后者改编自 caidish/cAI-tools 中的 `plugins/science-skill/skills/hardworking-paper-writer`（下载于 2026-07-14）。**原仓库未附开源许可证，上游内容的权利归原作者**。本仓库为其修改版的移植，基于 GitHub 公开仓库可查看、可 fork 的平台惯例公开分享；若原作者提出异议，将立即转回私有或下架。因上游未授权，本仓库整体不附加开源许可证（`references/register-calibration.md` 除外——其内容蒸馏自 Apache-2.0 许可的 nature-skills，文内已注明来源）。
