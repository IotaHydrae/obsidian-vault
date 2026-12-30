# DawnUI：AI Agent 前端设计参考

> DawnUI 仅作设计参考。借鉴任务组织、审批流程和异步反馈，按自己的视觉规范独立实现。项目中禁止引入 DawnUI 的源码和素材。

## TL;DR

- 先看 AI 工作台，重点观察发起任务、待审批和 Agent 进度如何共存。[在线 AI 工作台](https://dawnuix.vercel.app/web/apps/workspace.html)
- 再看组件库里的「乐观开关」，用慢网和离线演示理解即时反馈、保存提示和失败回滚。[组件库](https://dawnuix.vercel.app/components/)
- 示例核对基于仓库提交 `adbee90`。工作台使用本地演示状态。商业交付使用自写代码和自有或已获商用授权的素材。[GitHub 仓库](https://github.com/csuyincs-creator/dawnui)

## 按设计问题找示例

上游 README 在该版本列出 205 个组件、6 个应用界面和 2 个创意网站。通过在线演示观察布局、操作反馈和状态变化，再用自己的业务数据复现这些交互思路。[仓库 README](https://github.com/csuyincs-creator/dawnui/blob/adbee9041d7f74d7f44da250656eef1cdcaa86be/README.md)

| 要解决的问题 | DawnUI 示例与可借鉴的做法 |
| --- | --- |
| 用户打开工作台后先做什么 | AI 工作台把搜索与指令入口、待审批、当日任务和 Agent 活动组织在同一入口。设计自己的首页时，优先摆出当前需要用户决策的事项，任务详情再提供对应上下文。[工作台源码](https://github.com/csuyincs-creator/dawnui/blob/adbee9041d7f74d7f44da250656eef1cdcaa86be/web/apps/workspace.html) |
| 用户批准前需要看到什么 | 工作台的审批详情配有请求摘要、归属 Agent、金额或影响、相关文件和动作。落到自己的产品时，改用实际目标、将发生的操作和业务证据，审批对象与执行结果都要可追溯。[工作台源码](https://github.com/csuyincs-creator/dawnui/blob/adbee9041d7f74d7f44da250656eef1cdcaa86be/web/apps/workspace.html) |
| 保存慢或失败时怎样反馈 | 「乐观开关」先更新显示值，等待超过 300 ms 才显示保存提示。离线失败时恢复已保存值，并显示原因与重试入口。这个模式适合可逆设置。对于对外发送或其他有副作用的动作，用真实的执行结果更新完成状态。[乐观开关源码](https://github.com/csuyincs-creator/dawnui/blob/adbee9041d7f74d7f44da250656eef1cdcaa86be/lib/set-07/29-optimistic-switch.js) |
| 复杂动效怎样服务内容 | THIRTY-THREE 用拖动和松手惯性表现黑胶，VANTA 用旋转和拆解展示产品结构。参考手势和内容的关系，为自己的内容选择交互。[创意网站](https://dawnuix.vercel.app/creative/) |

## 给设计 Agent 的任务示例

~~~text
仅参考 DawnUI 工作台的任务组织和乐观开关的反馈方式。
使用本项目的视觉规范、独立编写的代码和自有或已获商用授权的素材。
禁止复制、改写或引入 DawnUI 的源码、导出组件、截图、图标及其他素材。
主区呈现当前任务、最近进展和下一步。需要用户批准时，展示动作、目标、
影响及相关证据，再提供批准和拒绝入口。
先列出排队、执行中、待审批、成功、失败和取消时的可见信息与可用操作。
验收时让用户分别完成发起任务、找到待审批事项和查看失败原因，
并检查窄屏布局、键盘焦点与减少动态效果设置。
~~~

在真实项目里，把这些状态对应到实际的任务事件。审批通过后，如果动作仍在执行，页面继续显示「执行中」。收到执行结果后，再更新为成功或失败。[[常用skills#frontend-design：前端视觉设计|常用 Skills 的 frontend-design 条目]]

## 设计参考与商业许可

可以借鉴信息层级、操作顺序和状态反馈。视觉表达用自己的布局、配色、字体、图形和文案，避免照搬具体页面。DawnUI 的 HTML、CSS、JavaScript、导出组件、图片、图标、字体、音频、模型和截图均禁止复制、打包或外链到项目中。

DawnUI 采用 **PolyForm Noncommercial License 1.0.0**。独立设计和实现的目的，是让项目交付无需依赖 DawnUI 的商业许可。如果后来确需在商业项目里复用 DawnUI 的源码或素材，先向相应权利人取得商用授权。[LICENSE.md](https://github.com/csuyincs-creator/dawnui/blob/adbee9041d7f74d7f44da250656eef1cdcaa86be/LICENSE.md)
