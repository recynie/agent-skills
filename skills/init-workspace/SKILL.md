---
name: init-workspace
description: initialize workspace through creating or updating `AGENTS.md` .
---
创建（更新） `AGENTS.md` 。

### `AGENTS.md` 的文件定位
- initial context for agents: 对于任何运行在当前目录的agent，`AGENTS.md` 是它的初始上下文。这意味着agent对当前workspace的初始理解完全来源于这个文件。
- serve as a workspace map: 当agent需要寻找文件或特定内容（可能是模糊说明）时，能够根据 `AGENTS.md` 找到目标。
- high-level view: 作为高层次的总览，帮助agent在首次接触workspace时有全面、整体的了解。

### `AGENTS.md`的主要内容
#### 项目定位
简短的一两句话，说明workspace的定位、目的、作用等high-level信息。
- 语言应当简洁、清晰、长期有效、不涉及细节。
- 示例：“当前代码库用于开发撰写论文的skill”“当前代码库用于撰写PhD材料申请”“当前代码库的目的是：分析开源项目bug的原因，尝试提issue，最后拟定pull request”。
#### `Workspace Map`章节
该章节用于agent快速查阅workspace的内容。
它应当：
- 包含重要文件的路径和描述，包含目录的路径和描述，并及时更新。文件/目录描述应当：
	- 简洁：仅说明必要内容，不说明文件细节
	- 清晰：保证语言无歧义，避免agent不知道应该查看哪个文件/目录
	- 客观：说明其作用、定位，避免强制性指令（例如，应当避免“当设计新接口时，必须查看此目录”，而是“保存详细的接口文档”）
- 描述客观、聚焦高层次，不涉及细节。
- 提示agent应当update in time : 当workspace更新时，`AGENTS.md`（尤其是 `Workspace Map` 章节）应当及时更新。可以根据workspace的内容和目的有针对性地调整表述。对大多数项目来说，在`AGENT.md`中加入下面的提示就足够：
```markdown
当下述任意一种情况发生时，应当更新 `AGENTS.md` ：
- 创建文件/目录；修改文件内容；
- 文件/目录的描述应当更新（当文件/目录的主要内容发生变更，使得 `AGENTS.md` 的内容过时的时候，视为“应当更新描述”）；
- 移动或复制目录。
```
