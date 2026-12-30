# 常用 Skills

> 按任务选择技能和配套工具，优先在需要的项目中启用；技能、插件 Agent、CLI 和 MCP 服务的安装范围分别确认。

## TL;DR

| 项目 | 主要用途 | 形态 |
| --- | --- | --- |
| [brooks-lint](https://github.com/hyhmrright/brooks-lint) | 代码评审、架构审查、技术债与测试质量 | 代码质量技能集 |
| [universal-modder](https://github.com/rehan-remade/universal-modder) | 从游戏结构分析到 Mod 素材、脚本和打包 | Mod 工作流技能集与工具链 |
| [REA](https://github.com/morluto/rea) | 原生程序、JavaScript、.NET 和 Web 逆向分析 | MCP 服务、CLI 与配套技能 |
| [frontend-design](https://github.com/anthropics/skills/tree/main/skills/frontend-design) | 前端界面的视觉方向、布局、字体与交互细节 | Anthropic 官方设计技能 |
| [code-simplifier](https://github.com/anthropics/claude-plugins-official/blob/main/plugins/code-simplifier/agents/code-simplifier.md) | 保持行为不变，简化近期修改的代码 | Anthropic 官方插件中的 Agent |
| [wowotech](https://github.com/wowotech/wowotech.github.io/tree/main/skill/wowotech) | 检索蜗窝科技嵌入式 Linux 文章与评论 | 技能与本地文章检索脚本 |
| [unix-philosophy](skills/unix-philosophy/SKILL.md) | 软件设计和重构，梳理模块职责、接口、数据流与故障处理 | 技能原文 |
| [developer-python](skills/developer-python/SKILL.md) | Python 代码、CLI、测试工具与嵌入式 Linux 自动化的工程规范 | 技能原文 |

表中前五项的上游资料核对于 2026-11-02。安装选项、依赖与支持范围以对应仓库为准。

## brooks-lint：代码质量与可维护性

围绕代码复杂度、可读性、架构边界与测试价值组织评审，适合改动审查、重构前评估和技术债梳理。

常用入口：`brooks-review` 检查改动，`brooks-audit` 查看架构，`brooks-debt` 排序技术债，`brooks-test` 检查测试质量，`brooks-health` 查看综合质量概况。`brooks-sweep` 会按发现推进修改，使用前确定变更范围。

项目级安装示例，在目标项目根目录执行，需要 Node.js 20+：

```sh
npx brooks-lint install agents --project
```

`agents` 目标对应 `.agents/skills/`。保留技能目录与 `_shared/` 的相对结构，避免只复制单个入口而丢失共享规则。其他客户端的安装目标见 [官方安装说明](https://github.com/hyhmrright/brooks-lint#installation)。

## universal-modder：游戏 Mod 工作流

覆盖游戏目录与资源格式识别、Mod 框架选择、素材生成、脚本编写、安装位置和打包。适合需要同时处理代码与美术资源的 Mod 项目；具体引擎仍需对应框架和资源工具。

仅添加技能的入口：

```sh
npx skills add https://github.com/rehan-remade/universal-modder
```

在安装交互中选择需要的技能与项目范围。可按任务选择 `mod-any-game`、`game-recon`、`reverse-engineering`、`fal-assets`、`asset-pipeline` 等入口，无需为了单一任务引入整套工作流。

完整工具链还包含 `um` CLI 和 fal 素材服务。CLI 环境需要 Git、Python 3.10+ 和 FFmpeg，`uv` 为推荐工具；3D 模型转多方向精灵图还需要 Blender，fal 素材生成需要相应凭据。仅装技能不等于这些工具与认证已配置。安装层次和依赖见 [仓库说明](https://github.com/rehan-remade/universal-modder#install)。

## REA：逆向分析工作流与 MCP 工具

将反汇编、反编译、脚本和分析结果交给 Agent 使用。配套技能名为 `reverse-engineer-anything`，可用于梳理程序结构、追踪调用与数据流、整理证据和可复用分析脚本。

原生反汇编／反编译需要可用的 Hopper、Ghidra、IDA 或 Kuna 后端；部分文件元数据、JavaScript、.NET 等静态分析可使用内置能力，不一定需要原生反汇编器。Web 分析另需相应浏览器环境。

先查看安装计划：

```sh
npx rea-agents setup --dry-run
```

正式 `setup` 会注册 MCP，并按目标客户端配置工作流／技能；README 的默认安装会涉及个人配置和个人技能目录。需要项目级使用时，按 [安装范围说明](https://github.com/morluto/rea/blob/main/docs/installation.md#limit-rea-to-one-project-or-agent-profile) 选择适用的客户端配置方式，不将默认 setup 视为仅影响当前项目。

REA 更适合需要实际分析工具的任务；仅收藏技能文本无法代替后端、MCP 接入和依赖检查。具体入口见 [安装与排障文档](https://github.com/morluto/rea/blob/main/docs/installation.md)。

## frontend-design：前端视觉设计

Anthropic 官方技能，适合创建页面、组件和应用界面，或重做已有界面的视觉方向。重点是让配色、字体、布局与产品主题和用户任务相符，形成明确的设计选择。

工作方式是先提出精简设计计划，再对照需求复核并实现；实现时兼顾响应式、键盘焦点、减少动态效果偏好和可访问性，并在环境支持时通过截图自查。已有品牌规范或明确设计要求时，遵循具体需求。

做 AI 工作台时，DawnUI 仅供参考任务组织、审批和异步反馈。源码独立实现，素材使用自有或已获商用授权的内容。[DawnUI 前端设计参考](dawnui-frontend-design-reference.md)

在目标前端项目中只选择这个技能：

```sh
npx skills add https://github.com/anthropics/skills --skill frontend-design
```

按安装器提示选择客户端并确认项目范围。技能正文见 [官方 SKILL.md](https://github.com/anthropics/skills/blob/main/skills/frontend-design/SKILL.md)。

## code-simplifier：保持行为的代码简化

Anthropic 官方 `code-simplifier` 插件中的 Agent，适合在功能实现或修复完成后整理代码：减少不必要的嵌套、重复和抽象，改善命名与控制流，保留有助于理解的结构。

核心约束是保持原有功能、输出和行为；默认只处理当前会话近期修改的代码，扩大范围需要明确说明。以可读性和可维护性为目标，避免为了减少行数而使用密集表达式或混合多个职责。

上游要求遵循项目的 `CLAUDE.md`，并给出 JS／TS／React 的具体约定；用于其他语言时，按实际项目规范调整。原文件还指定了 `model: opus`，迁移到其他客户端时应按其 Agent／Skill 格式和可用模型适配。

Claude Code 项目级插件安装入口，在目标项目中执行：

```sh
claude plugin install code-simplifier@claude-plugins-official --scope project
```

该命令通过 Claude Code 的官方插件市场安装插件，项目级配置可供团队共享；仅当前用户在此项目使用时可选择 `--scope local`。具体格式见 [Agent 正文](https://github.com/anthropics/claude-plugins-official/blob/main/plugins/code-simplifier/agents/code-simplifier.md)，安装范围见 [Claude Code 插件说明](https://code.claude.com/docs/en/discover-plugins#install-plugins)。

## wowotech：嵌入式 Linux 文章检索

蜗窝科技的技能入口与 `search.py` 可检索内核、驱动、ARM 架构和通信等文章；支持关键词、分类、文章编号以及评论检索。技能内容与离线语料来自同一个 [wowotech 仓库](https://github.com/wowotech/wowotech.github.io)，参考日期为 2026-11-19。

`search.py` 从脚本自身的真实路径向上定位仓库根目录，再读取 `content/posts/` 和 `data/comments/`。**只复制 `skill/wowotech/` 而不提供完整仓库，不能获得离线检索所需的文章和评论。** 无需全局安装，可先在项目外克隆仓库，然后直接运行：

```sh
git clone https://github.com/wowotech/wowotech.github.io.git /path/to/wowotech.github.io
python3 /path/to/wowotech.github.io/skill/wowotech/search.py IRQ domain --limit 5
python3 /path/to/wowotech.github.io/skill/wowotech/search.py --show 522
```

将 `/path/to/wowotech.github.io` 换成实际克隆路径；多个关键词按 AND 匹配。只需项目级启用时，可在目标项目的 `.agents/skills/` 下建立指向该仓库 `skill/wowotech` 的符号链接，让脚本通过真实路径找到同一仓库的语料；移动或删除克隆目录后需要调整链接。脚本仅用 Python 标准库，不要求 MCP。

检索结果适合定位原文和讨论；引用时保留原文链接，内核接口与实现以目标版本的源码和官方文档为准。本知识库中已整理的主题见 [嵌入式 Linux 知识地图](../embedded/linux/README.md)。

## 安装范围与依赖

`npx skills add` 所用的 [Skills CLI](https://github.com/vercel-labs/skills) 当前要求 Node.js 22.20+，默认安装到项目，添加 `-g` 才是全局范围。它与 `brooks-lint` 自带安装器、REA setup 的作用范围不同，应按对应入口核对。
