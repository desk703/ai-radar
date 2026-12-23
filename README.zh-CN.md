# AI Radar

[English](README.md) · **简体中文** · [为什么做这份清单，怎样收录](ABOUT.md#简体中文)

**一个人用 AI 能走多远？** 每个项目旁边都有一个可以动手试的小任务。

[ADE](#ade-开发工作台) · [Harness](#agent-执行内核) · [工作流](#工作流与命令行) · [组织管理](#ai-组织管理) · [软件重做](#重做专业软件) · [创作工具](#创作工具)<br>
[内容分发](#内容分发与运营) · [Agent 工具](#给-agent-用的工具) · [语言实验](#语言实验) · [上下文](#上下文与记忆) · [研究办公](#研究与办公) · [工作流引擎](#工作流引擎) · [评测追踪](#评测与追踪)

★ 由 Shields.io 自动更新，可能略有延迟。链接指向产品官网时显示为 —。

## ADE 开发工作台

| 项目 | ★ | 用来做什么 | 试一试 |
| --- | ---: | --- | --- |
| [Orca](https://github.com/stablyai/orca) | ![Stars](https://img.shields.io/github/stars/stablyai/orca?label=&style=flat-square&color=475569) | 同一任务跨多个仓库，每个仓库都有独立的 Git 工作树。 | 同时改接口和客户端，在一个窗口核对两边的改动。 |
| [T3 Code](https://github.com/pingdotgg/t3code) | ![Stars](https://img.shields.io/github/stars/pingdotgg/t3code?label=&style=flat-square&color=475569) | 在电脑或手机上统一操作多种编程 Agent。 | 在电脑上开工，换手机处理下一次授权。 |
| [Paradev](https://github.com/ParadevAI/Paradev) | ![Stars](https://img.shields.io/github/stars/ParadevAI/Paradev?label=&style=flat-square&color=475569) | 在一个桌面应用里同时运行多个编程 Agent。 | 把同一个缺陷交给两个 Agent，合并前比较两份补丁。 |
| [agtx](https://github.com/fynnfluegge/agtx) | ![Stars](https://img.shields.io/github/stars/fynnfluegge/agtx?label=&style=flat-square&color=475569) | 把终端看板、独立工作树和 tmux 会话放在一起。 | 只通过看板交接，让另一个 Agent 接手排查。 |
| [Conductor](https://www.conductor.build/) | — | 团队可以共用运行 Agent 的云端工作区。 | 请同伴进入正在运行的工作区，接手下一步。 |
| [Cursor](https://cursor.com/) | — | 云端 Agent 在独立环境里开发、测试和演示。 | 让它修一个界面问题，附上能证明修复生效的演示。 |
| [Google Antigravity](https://antigravity.google/) | — | 按项目组织多个工作区里的本地 Agent 会话。 | 在两个工作区分别执行迁移和评审。 |
| [Warp](https://www.warp.dev/) | — | 在终端里把命令输出交给 Agent 继续处理。 | 让它接手一次构建失败，检查它打算执行的下一条命令。 |

## Agent 执行内核

| 项目 | ★ | 用来做什么 | 试一试 |
| --- | ---: | --- | --- |
| [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) | ![Stars](https://img.shields.io/github/stars/deepseek-ai/deepseek-harness?label=&style=flat-square&color=475569) | 用插件组装 Agent 的能力。 | 找出一个工具由哪个插件提供，尝试只替换这一项。 |
| [Pi](https://github.com/earendil-works/pi) | ![Stars](https://img.shields.io/github/stars/earendil-works/pi?label=&style=flat-square&color=475569) | 保留精简内核，通过扩展加入自定义能力。 | 给项目加一条专用命令，看看需要改多少代码。 |
| [OpenCode](https://github.com/anomalyco/opencode) | ![Stars](https://img.shields.io/github/stars/anomalyco/opencode?label=&style=flat-square&color=475569) | 支持交互编程，也能从脚本调用。 | 把失败日志传给 `opencode run` 做初步排查。 |
| [Codex CLI](https://github.com/openai/codex) | ![Stars](https://img.shields.io/github/stars/openai/codex?label=&style=flat-square&color=475569) | 在本地仓库里读代码、修改和跑测试。 | 给它一条失败用例，验收时同时看测试结果和改动范围。 |
| [Claude Code](https://github.com/anthropics/claude-code) | ![Stars](https://img.shields.io/github/stars/anthropics/claude-code?label=&style=flat-square&color=475569) | 结合项目指引和工具在终端里工作。 | 在 `CLAUDE.md` 写一条构建规则，换会话检查它是否遵守。 |
| [Deep Agents](https://github.com/langchain-ai/deepagents) | ![Stars](https://img.shields.io/github/stars/langchain-ai/deepagents?label=&style=flat-square&color=475569) | 在 LangGraph 上提供任务规划、文件和子 Agent。 | 委派一次调研，看看主 Agent 最终拿到哪些信息。 |

## 工作流与命令行

| 项目 | ★ | 用来做什么 | 试一试 |
| --- | ---: | --- | --- |
| [Beads](https://github.com/gastownhall/beads) | ![Stars](https://img.shields.io/github/stars/gastownhall/beads?label=&style=flat-square&color=475569) | 记录任务依赖，让 Agent 找出现在能做的事。 | 解除一个阻塞项，比较前后两次 `bd ready` 的结果。 |
| [Trellis](https://github.com/mindfold-ai/Trellis) | ![Stars](https://img.shields.io/github/stars/mindfold-ai/Trellis?label=&style=flat-square&color=475569) | 按任务把项目规范带入 Agent 会话。 | 从界面任务切到接口任务，看看哪些规范跟了过来。 |
| [Backlog.md](https://github.com/MrLesk/Backlog.md) | ![Stars](https://img.shields.io/github/stars/MrLesk/Backlog.md?label=&style=flat-square&color=475569) | 用 Git 里的 Markdown 文件维护人和 Agent 共用的看板。 | 直接改文件中的验收条件，再去看板检查结果。 |
| [Entire CLI](https://github.com/entireio/cli) | ![Stars](https://img.shields.io/github/stars/entireio/cli?label=&style=flat-square&color=475569) | 通过检查点把 Agent 会话和 Git 提交关联起来。 | 从一次提交找回当初选择这种修复方案的原因。 |
| [OpenSpec](https://github.com/Fission-AI/OpenSpec) | ![Stars](https://img.shields.io/github/stars/Fission-AI/OpenSpec?label=&style=flat-square&color=475569) | 动手前先写清要改什么、会影响哪些行为。 | 改一个默认值，找出需要补测试的场景。 |
| [Workspace Kit](https://github.com/desk703/workspace-kit) | ![Stars](https://img.shields.io/github/stars/desk703/workspace-kit?label=&style=flat-square&color=475569) | Desk 703 自研的 CLI，用本地 Markdown 任务卡交接工作。 | 新会话运行 `wk prime`，看看能否脱离聊天记录继续工作。 |

## AI 组织管理

| 项目 | ★ | 用来做什么 | 试一试 |
| --- | ---: | --- | --- |
| [Paperclip](https://github.com/paperclipai/paperclip) | ![Stars](https://img.shields.io/github/stars/paperclipai/paperclip?label=&style=flat-square&color=475569) | 给 Agent 分配目标、预算和汇报关系。 | 叫停一支测试团队，核对排队中的任务是否也停了。 |
| [Symphony](https://github.com/openai/symphony) | ![Stars](https://img.shields.io/github/stars/openai/symphony?label=&style=flat-square&color=475569) | 把任务系统里的工单交给独立工作区里的 Agent。 | 把工单设为可执行，检查交付时附上了哪些测试结果。 |
| [Gas Town](https://github.com/gastownhall/gastown) | ![Stars](https://img.shields.io/github/stars/gastownhall/gastown?label=&style=flat-square&color=475569) | 协调多个编程 Agent，保留工作分配记录。 | 重启一个执行者，检查哪些分工还能恢复。 |
| [ClawTeam](https://github.com/HKUDS/ClawTeam) | ![Stars](https://img.shields.io/github/stars/HKUDS/ClawTeam?label=&style=flat-square&color=475569) | 让主 Agent 把工作分给一组命令行 Agent。 | 按文件分配评审，检查跨文件依赖有没有漏掉。 |
| [MetaGPT](https://github.com/FoundationAgents/MetaGPT) | ![Stars](https://img.shields.io/github/stars/FoundationAgents/MetaGPT?label=&style=flat-square&color=475569) | 按产品、架构、开发等角色组织软件交付。 | 跟踪一条需求从产品说明到代码实现的变化。 |
| [OpenAI Frontier](https://openai.com/index/introducing-openai-frontier/) | — | 为企业 Agent 管理共享信息、身份和访问权限。 | 给两个岗位设计不同的资料读取范围。 |

## 重做专业软件

| 项目 | ★ | 用来做什么 | 试一试 |
| --- | ---: | --- | --- |
| [PhotoCraft](https://github.com/storytold/photocraft) | ![Stars](https://img.shields.io/github/stars/storytold/photocraft?label=&style=flat-square&color=475569) | 能编辑分层 PSD 的 Rust 图像工具，界面、CLI 和 MCP 共用一套命令。仍在早期。 | 打开 Photoshop 文件，用命令添加蒙版，再手工微调。 |
| [FilmCraft](https://github.com/storytold/filmcraft) | ![Stars](https://img.shields.io/github/stars/storytold/filmcraft?label=&style=flat-square&color=475569) | 用 Rust 开发的非线性剪辑软件，Agent 可以操作时间线。 | 用命令裁一段素材，再在时间线上核对剪点和音频。 |
| [VectorCraft](https://github.com/storytold/vectorcraft) | ![Stars](https://img.shields.io/github/stars/storytold/vectorcraft?label=&style=flat-square&color=475569) | 让 Agent 调用矢量绘图和编辑命令。 | 生成三个图标，检查每条路径能否单独修改。 |
| [MaterialCraft](https://github.com/storytold/materialcraft) | ![Stars](https://img.shields.io/github/stars/storytold/materialcraft?label=&style=flat-square&color=475569) | 用节点图构建程序化材质。 | 做一面砖墙，只调砖缝宽度，看看能否复用整张节点图。 |
| [Sculta](https://github.com/wrong-nebula/sculta) | ![Stars](https://img.shields.io/github/stars/wrong-nebula/sculta?label=&style=flat-square&color=475569) | 独立的 Rust 网格建模引擎，无需启动 Blender。 | 做一个带双孔的支架，再用一个参数调整孔距。 |
| [FastRender](https://github.com/wilsonzlin/fastrender) | ![Stars](https://img.shields.io/github/stars/wilsonzlin/fastrender?label=&style=flat-square&color=475569) | Cursor 多 Agent 协作实验里的 Rust 浏览器引擎。 | 渲染一个 CSS 网格，和常用浏览器对照各元素的位置。 |

## 创作工具

| 项目 | ★ | 用来做什么 | 试一试 |
| --- | ---: | --- | --- |
| [Baku](https://github.com/anomalyco/baku) | ![Stars](https://img.shields.io/github/stars/anomalyco/baku?label=&style=flat-square&color=475569) | 让 Blender 常驻后台，支持场景快照与回滚。 | 保存快照、移动相机，再恢复原来的构图。 |
| [MCP for Blender](https://github.com/ahujasid/mcp-for-blender) | ![Stars](https://img.shields.io/github/stars/ahujasid/mcp-for-blender?label=&style=flat-square&color=475569) | 用社区插件把 Agent 接到正在编辑的 Blender 场景。 | 指定移动一个物体，在视窗里检查其他物体是否保持原位。 |
| [Meshy](https://www.meshy.ai/) | — | 从文字或参考图生成三维模型。 | 只给正面照建模，用另一张照片检查背面。 |
| [HyperFrames](https://github.com/heygen-com/hyperframes) | ![Stars](https://img.shields.io/github/stars/heygen-com/hyperframes?label=&style=flat-square&color=475569) | 用 HTML 编排画面，交给 Agent 修改并渲染视频。 | 只改第七秒的字幕，核对相邻镜头有没有变化。 |
| [OpenVids](https://github.com/bazodev/open-vids) | ![Stars](https://img.shields.io/github/stars/bazodev/open-vids?label=&style=flat-square&color=475569) | 把视频工程保存在本地文件里，人和 Agent 都能编辑。 | 交给 Agent 粗剪，自己在时间线上调整一个剪点。 |
| [CosKit](https://github.com/DongSky/CosKit) | ![Stars](https://img.shields.io/github/stars/DongSky/CosKit?label=&style=flat-square&color=475569) | 基于 PhotoCraft 做人像修图，工程同时保存编辑和审核记录。 | 重新打开工程，对比同一次修图的两个分支。 |
| [ComfyUI](https://github.com/Comfy-Org/ComfyUI) | ![Stars](https://img.shields.io/github/stars/Comfy-Org/ComfyUI?label=&style=flat-square&color=475569) | 用节点图组织图像生成和编辑流程。 | 固定种子和模型，只更换放大节点。 |

## 内容分发与运营

| 项目 | ★ | 用来做什么 | 试一试 |
| --- | ---: | --- | --- |
| [AiToEarn](https://github.com/yikart/AiToEarn) | ![Stars](https://img.shields.io/github/stars/yikart/AiToEarn?label=&style=flat-square&color=475569) | 用 AI 生成社媒草稿并排期，中国站与国际站需分别授权。 | 用同一段演示起草小红书笔记和抖音文案，对比两版开头。 |
| [Postiz](https://github.com/gitroomhq/postiz-app) | ![Stars](https://img.shields.io/github/stars/gitroomhq/postiz-app?label=&style=flat-square&color=475569) | 可通过命令行把 YouTube 长视频切成带字幕的竖屏片段，生成分平台草稿。 | 拿自己录的教程试剪，逐段检查脱离原片后能否看懂。 |
| [WeChatSync](https://github.com/wechatsync/Wechatsync) | ![Stars](https://img.shields.io/github/stars/wechatsync/Wechatsync?label=&style=flat-square&color=475569) | 通过浏览器扩展把一篇文章同步到多个平台的草稿箱，也支持 MCP。 | 把样稿同步到知乎和掘金草稿箱，对比图片和代码块的排版。 |
| [social-auto-upload](https://github.com/dreammis/social-auto-upload) | ![Stars](https://img.shields.io/github/stars/dreammis/social-auto-upload?label=&style=flat-square&color=475569) | 给创作者和 Agent 提供跨平台上传视频和图文的命令行与技能。 | 同一段视频发出前，对比抖音和 B 站分别需要哪些参数。 |
| [Mixpost](https://github.com/inovector/mixpost) | ![Stars](https://img.shields.io/github/stars/inovector/mixpost?label=&style=flat-square&color=475569) | 可自托管的社媒日历，统一安排多个账号的发帖时间。 | 为两个平台起草同一条更新说明，检查哪些字段可以分开改。 |

## 给 Agent 用的工具

| 项目 | ★ | 用来做什么 | 试一试 |
| --- | ---: | --- | --- |
| [Lightpanda](https://github.com/lightpanda-io/browser) | ![Stars](https://img.shields.io/github/stars/lightpanda-io/browser?label=&style=flat-square&color=475569) | 用 Zig 从零编写的无头浏览器，面向 Agent 和自动化。 | 加载一个动态页面，把提取的文字与 Chrome 对照。 |
| [Moli](https://github.com/lexmount/moli) | ![Stars](https://img.shields.io/github/stars/lexmount/moli?label=&style=flat-square&color=475569) | Rust 无头浏览器，按需计算布局和绘制画面。 | 先读网页文字，再请求截图，分别记录耗时。 |
| [agent-browser](https://github.com/vercel-labs/agent-browser) | ![Stars](https://img.shields.io/github/stars/vercel-labs/agent-browser?label=&style=flat-square&color=475569) | 用命令行获取页面快照，每个元素都有短编号。 | 用 `snapshot -i` 找到按钮，点击后重新检查编号。 |
| [Playwright MCP](https://github.com/microsoft/playwright-mcp) | ![Stars](https://img.shields.io/github/stars/microsoft/playwright-mcp?label=&style=flat-square&color=475569) | 通过无障碍快照让 Agent 操作浏览器。 | 只凭标签和控件角色填一份示例表单。 |
| [GitHub MCP Server](https://github.com/github/github-mcp-server) | ![Stars](https://img.shields.io/github/stars/github/github-mcp-server?label=&style=flat-square&color=475569) | 把仓库、议题和拉取请求交给 Agent 查询或操作。 | 在只读模式下从缺陷报告追溯到修复补丁。 |

## 语言实验

| 项目 | ★ | 用来做什么 | 试一试 |
| --- | ---: | --- | --- |
| [Calor](https://github.com/juanmicrosoft/calor) | ![Stars](https://img.shields.io/github/stars/juanmicrosoft/calor?label=&style=flat-square&color=475569) | 把前置条件和副作用写进语言，让编程 Agent 直接读取。 | 写一条前置条件，观察 Agent 如何处理不合法输入。 |
| [Nexa](https://github.com/Nexa-Language/Nexa) | ![Stars](https://img.shields.io/github/stars/Nexa-Language/Nexa?label=&style=flat-square&color=475569) | 在 Agent 程序里直接声明预算、超时和并行限制。 | 给两个并行任务一笔小预算，观察用完后哪些操作会停止。 |

## 上下文与记忆

| 项目 | ★ | 用来做什么 | 试一试 |
| --- | ---: | --- | --- |
| [Context7](https://github.com/upstash/context7) | ![Stars](https://img.shields.io/github/stars/upstash/context7?label=&style=flat-square&color=475569) | 通过 CLI 或 MCP 按需获取库文档。 | 挑一个跨版本变化的接口，检查它引用了哪个版本。 |
| [OpenViking](https://github.com/volcengine/OpenViking) | ![Stars](https://img.shields.io/github/stars/volcengine/OpenViking?label=&style=flat-square&color=475569) | 用文件系统层级组织资料、记忆和技能。 | 追踪一项任务的上下文来自哪些目录。 |
| [Mem0](https://github.com/mem0ai/mem0) | ![Stars](https://img.shields.io/github/stars/mem0ai/mem0?label=&style=flat-square&color=475569) | 让应用跨会话找回相关记忆。 | 更正一次偏好，再用新会话检查它记住了哪个值。 |
| [Letta](https://github.com/letta-ai/letta) | ![Stars](https://img.shields.io/github/stars/letta-ai/letta?label=&style=flat-square&color=475569) | 让 Agent 持久保存状态，并能修改记忆。 | 教它一条规则，对比前后两份记忆块。 |

## 研究与办公

| 项目 | ★ | 用来做什么 | 试一试 |
| --- | ---: | --- | --- |
| [Claude Cowork](https://claude.com/product/cowork) | — | 把多步文件处理交给桌面 Agent。 | 给一组示例报告，让它编一份能回到原文的索引。 |
| [Perplexity](https://www.perplexity.ai/) | — | 检索网页并给出带来源的回答。 | 挑一个数字，沿引用找到最初的测量记录。 |
| [Gemini Notebook](https://notebook.google/) | — | 基于你选定的资料回答问题，原名 NotebookLM。 | 给两份数据不一致的报告，请它指出每个数字对应的原文。 |

## 工作流引擎

| 项目 | ★ | 用来做什么 | 试一试 |
| --- | ---: | --- | --- |
| [LangGraph](https://github.com/langchain-ai/langgraph) | ![Stars](https://img.shields.io/github/stars/langchain-ai/langgraph?label=&style=flat-square&color=475569) | 用状态图、检查点和人工审批管理长期任务。 | 在审批处暂停并重启进程，观察哪些步骤重复执行。 |
| [Dify](https://github.com/langgenius/dify) | ![Stars](https://img.shields.io/github/stars/langgenius/dify?label=&style=flat-square&color=475569) | 在可视化流程里组合知识检索、模型与工具。 | 替换一份来源文档，追踪它如何影响答案。 |
| [CrewAI](https://github.com/crewAIInc/crewAI) | ![Stars](https://img.shields.io/github/stars/crewAIInc/crewAI?label=&style=flat-square&color=475569) | 用代码定义角色、任务和交接方式。 | 分设调研和复核两个角色，检查交接时传了哪些内容。 |
| [n8n](https://github.com/n8n-io/n8n) | ![Stars](https://img.shields.io/github/stars/n8n-io/n8n?label=&style=flat-square&color=475569) | 把模型调用接入各类服务的触发器和操作。 | 从样例邮件生成草稿，停在发送前让人审核。 |

## 评测与追踪

| 项目 | ★ | 用来做什么 | 试一试 |
| --- | ---: | --- | --- |
| [Terminal-Bench](https://www.tbench.ai/) | — | 用终端里的实际任务评测 Agent。 | 固定模型和任务，对比两个 Harness 的结果。 |
| [LangSmith](https://www.langchain.com/langsmith/observability) | — | 追踪 Agent 执行过程并评估结果。 | 找出两次执行从哪次工具调用开始分叉。 |
| [Langfuse](https://github.com/langfuse/langfuse) | ![Stars](https://img.shields.io/github/stars/langfuse/langfuse?label=&style=flat-square&color=475569) | 记录模型调用链、延迟和成本。 | 找出一次请求中最耗时的重试。 |
| [Braintrust](https://docs.braintrust.dev/) | — | 用样例和评分规则反复评测。 | 留下一条失败样例，比较两个版本的提示词。 |

[回到顶部](#ai-radar) · [收录标准](ABOUT.md#简体中文) · [English](README.md)
