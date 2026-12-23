# AI Radar

**English** · [简体中文](README.zh-CN.md) · [Why this list & how we choose](ABOUT.md)

**How far can one person go with AI?** Each project comes with a small task you can try.

[ADE](#agentic-development-environments) · [Harness](#agent-harnesses) · [Workflow](#workflow-and-cli) · [Teams](#agent-teams) · [Rebuilds](#software-rebuilt) · [Creative tools](#creative-tools)<br>
[Publishing](#social-publishing) · [Agent tools](#tools-for-agents) · [Languages](#language-experiments) · [Memory](#context-and-memory) · [Research](#research-and-office-work) · [Workflow engines](#workflow-engines) · [Testing](#testing-and-traces)

★ GitHub stars update automatically via Shields.io and may lag behind GitHub. A dash marks a product site.

## Agentic development environments

| Project | ★ | What it does | Try this |
| --- | ---: | --- | --- |
| [Orca](https://github.com/stablyai/orca) | ![Stars](https://img.shields.io/github/stars/stablyai/orca?label=&style=flat-square&color=475569) | Gives each task its own Git worktree in every repo it touches. | Change an API and its client together. Review both diffs in one place. |
| [T3 Code](https://github.com/pingdotgg/t3code) | ![Stars](https://img.shields.io/github/stars/pingdotgg/t3code?label=&style=flat-square&color=475569) | Runs local coding agents through one desktop or mobile interface. | Start at your desk and approve the next step from your phone. |
| [Paradev](https://github.com/ParadevAI/Paradev) | ![Stars](https://img.shields.io/github/stars/ParadevAI/Paradev?label=&style=flat-square&color=475569) | Runs coding agents in parallel in a desktop app. | Give two agents the same bug. Compare the patches before merging either. |
| [agtx](https://github.com/fynnfluegge/agtx) | ![Stars](https://img.shields.io/github/stars/fynnfluegge/agtx?label=&style=flat-square&color=475569) | Pairs a terminal task board with isolated worktrees and tmux sessions. | Pass a finding between agents using only the board. |
| [Conductor](https://www.conductor.build/) | — | Runs agents in cloud workspaces that teammates can share. | Ask a teammate to join an active workspace and steer the next step. |
| [Cursor](https://cursor.com/) | — | Cloud agents build and test changes on their own machines. | Ask for a UI fix and a demo that shows the bug is gone. |
| [Google Antigravity](https://antigravity.google/) | — | Groups local agent conversations by project across workspaces. | Run a migration in one workspace and a review in another. |
| [Warp](https://www.warp.dev/) | — | Combines a terminal with agents that can act on command output. | Hand over a failed build and inspect the proposed next command. |

## Agent harnesses

| Project | ★ | What it does | Try this |
| --- | ---: | --- | --- |
| [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) | ![Stars](https://img.shields.io/github/stars/deepseek-ai/deepseek-harness?label=&style=flat-square&color=475569) | Builds the agent out of plugins. | Pick one tool. Find and replace its plugin. |
| [Pi](https://github.com/earendil-works/pi) | ![Stars](https://img.shields.io/github/stars/earendil-works/pi?label=&style=flat-square&color=475569) | Keeps a small agent core and loads custom extensions. | Add a custom command without changing the core. |
| [OpenCode](https://github.com/anomalyco/opencode) | ![Stars](https://img.shields.io/github/stars/anomalyco/opencode?label=&style=flat-square&color=475569) | Runs a coding agent interactively or from a script. | Ask `opencode run` to diagnose a failed test from its log. |
| [Codex CLI](https://github.com/openai/codex) | ![Stars](https://img.shields.io/github/stars/openai/codex?label=&style=flat-square&color=475569) | Reads, edits and tests code in a local checkout. | Give it a failing test. Inspect the diff before accepting the fix. |
| [Claude Code](https://github.com/anthropics/claude-code) | ![Stars](https://img.shields.io/github/stars/anthropics/claude-code?label=&style=flat-square&color=475569) | Runs a terminal agent with project instructions and tools. | Put one build rule in `CLAUDE.md` and check a fresh session. |
| [Deep Agents](https://github.com/langchain-ai/deepagents) | ![Stars](https://img.shields.io/github/stars/langchain-ai/deepagents?label=&style=flat-square&color=475569) | Packages planning, files and subagents on top of LangGraph. | Delegate research and inspect what comes back to the main agent. |

## Workflow and CLI

| Project | ★ | What it does | Try this |
| --- | ---: | --- | --- |
| [Beads](https://github.com/gastownhall/beads) | ![Stars](https://img.shields.io/github/stars/gastownhall/beads?label=&style=flat-square&color=475569) | Tracks dependencies so agents can pick up unblocked tasks. | Run `bd ready` before and after closing a blocker. |
| [Trellis](https://github.com/mindfold-ai/Trellis) | ![Stars](https://img.shields.io/github/stars/mindfold-ai/Trellis?label=&style=flat-square&color=475569) | Loads relevant project conventions into agent sessions. | Switch from a UI task to an API task. Which rules follow? |
| [Backlog.md](https://github.com/MrLesk/Backlog.md) | ![Stars](https://img.shields.io/github/stars/MrLesk/Backlog.md?label=&style=flat-square&color=475569) | Turns Markdown files in Git into a shared task board. | Edit acceptance criteria in a file and reopen the board. |
| [Entire CLI](https://github.com/entireio/cli) | ![Stars](https://img.shields.io/github/stars/entireio/cli?label=&style=flat-square&color=475569) | Connects agent sessions to Git commits through checkpoints. | Start with a commit and recover why the agent chose that fix. |
| [OpenSpec](https://github.com/Fission-AI/OpenSpec) | ![Stars](https://img.shields.io/github/stars/Fission-AI/OpenSpec?label=&style=flat-square&color=475569) | Records a proposed change and the behavior it affects. | Change a default value. Check which scenarios need new tests. |
| [Workspace Kit](https://github.com/desk703/workspace-kit) | ![Stars](https://img.shields.io/github/stars/desk703/workspace-kit?label=&style=flat-square&color=475569) | Desk 703’s CLI for handing off tasks in local Markdown files. | Run `wk prime` in a new session. Can you resume without the chat? |

## Agent teams

| Project | ★ | What it does | Try this |
| --- | ---: | --- | --- |
| [Paperclip](https://github.com/paperclipai/paperclip) | ![Stars](https://img.shields.io/github/stars/paperclipai/paperclip?label=&style=flat-square&color=475569) | Assigns goals, budgets and reporting lines to agents. | Stop a test team and check whether queued work also stops. |
| [Symphony](https://github.com/openai/symphony) | ![Stars](https://img.shields.io/github/stars/openai/symphony?label=&style=flat-square&color=475569) | Turns tracker issues into isolated agent runs. | Move a ticket to an active state. Follow it through to the evidence of completion. |
| [Gas Town](https://github.com/gastownhall/gastown) | ![Stars](https://img.shields.io/github/stars/gastownhall/gastown?label=&style=flat-square&color=475569) | Coordinates a fleet of coding agents with persistent assignments. | Restart a worker and see which assignments survive. |
| [ClawTeam](https://github.com/HKUDS/ClawTeam) | ![Stars](https://img.shields.io/github/stars/HKUDS/ClawTeam?label=&style=flat-square&color=475569) | Lets a lead agent delegate work to a group of CLI agents. | Split a review by file and check for uncovered dependencies. |
| [MetaGPT](https://github.com/FoundationAgents/MetaGPT) | ![Stars](https://img.shields.io/github/stars/FoundationAgents/MetaGPT?label=&style=flat-square&color=475569) | Models software development as handoffs between roles. | Follow one requirement from product brief to implementation. |
| [OpenAI Frontier](https://openai.com/index/introducing-openai-frontier/) | — | Manages shared business context, identity and permissions for agents. | Map which records two different job roles should be able to read. |

## Software rebuilt

| Project | ★ | What it does | Try this |
| --- | ---: | --- | --- |
| [PhotoCraft](https://github.com/storytold/photocraft) | ![Stars](https://img.shields.io/github/stars/storytold/photocraft?label=&style=flat-square&color=475569) | An early Rust editor for layered PSDs. The UI, CLI and MCP share commands. | Open a Photoshop file, add a mask by command and refine it by hand. |
| [FilmCraft](https://github.com/storytold/filmcraft) | ![Stars](https://img.shields.io/github/stars/storytold/filmcraft?label=&style=flat-square&color=475569) | A Rust video editor with a timeline that agents can control. | Trim a clip by command. Check its cut point and audio on the timeline. |
| [VectorCraft](https://github.com/storytold/vectorcraft) | ![Stars](https://img.shields.io/github/stars/storytold/vectorcraft?label=&style=flat-square&color=475569) | Exposes vector drawing and editing commands to agents. | Generate three icons and check whether individual paths stay editable. |
| [MaterialCraft](https://github.com/storytold/materialcraft) | ![Stars](https://img.shields.io/github/stars/storytold/materialcraft?label=&style=flat-square&color=475569) | Builds procedural materials from a graph of nodes. | Make a brick wall. Change the joint width without rebuilding the texture. |
| [Sculta](https://github.com/wrong-nebula/sculta) | ![Stars](https://img.shields.io/github/stars/wrong-nebula/sculta?label=&style=flat-square&color=475569) | A Rust engine for modeling meshes without launching Blender. | Build a bracket with two holes, then change the spacing by one parameter. |
| [FastRender](https://github.com/wilsonzlin/fastrender) | ![Stars](https://img.shields.io/github/stars/wilsonzlin/fastrender?label=&style=flat-square&color=475569) | An experimental Rust browser engine built in Cursor’s parallel agent research. | Render a small CSS grid and compare the box positions with a browser you use. |

## Creative tools

| Project | ★ | What it does | Try this |
| --- | ---: | --- | --- |
| [Baku](https://github.com/anomalyco/baku) | ![Stars](https://img.shields.io/github/stars/anomalyco/baku?label=&style=flat-square&color=475569) | Keeps Blender running headlessly with scene snapshots and rollback. | Take a snapshot, move the camera and restore the original shot. |
| [MCP for Blender](https://github.com/ahujasid/mcp-for-blender) | ![Stars](https://img.shields.io/github/stars/ahujasid/mcp-for-blender?label=&style=flat-square&color=475569) | Connects an agent to a running Blender scene through a community add-on. | Ask it to move one named object. Check the others in the viewport. |
| [Meshy](https://www.meshy.ai/) | — | Generates 3D models from text or reference images. | Model an object from a front view. Compare the back with a second photo. |
| [HyperFrames](https://github.com/heygen-com/hyperframes) | ![Stars](https://img.shields.io/github/stars/heygen-com/hyperframes?label=&style=flat-square&color=475569) | Turns HTML compositions into video an agent can edit. | Change one caption at seven seconds and compare the adjacent shots. |
| [OpenVids](https://github.com/bazodev/open-vids) | ![Stars](https://img.shields.io/github/stars/bazodev/open-vids?label=&style=flat-square&color=475569) | Stores an editable video project in local files shared with agents. | Ask for a rough cut, then adjust one edit on the timeline yourself. |
| [CosKit](https://github.com/DongSky/CosKit) | ![Stars](https://img.shields.io/github/stars/DongSky/CosKit?label=&style=flat-square&color=475569) | Builds portrait retouching on PhotoCraft and saves edits with their review history. | Reopen a project and compare two branches of the same retouch. |
| [ComfyUI](https://github.com/Comfy-Org/ComfyUI) | ![Stars](https://img.shields.io/github/stars/Comfy-Org/ComfyUI?label=&style=flat-square&color=475569) | Makes generation and editing pipelines visible as a graph. | Keep the seed and model fixed. Change only the upscaler. |

## Social publishing

| Project | ★ | What it does | Try this |
| --- | ---: | --- | --- |
| [AiToEarn](https://github.com/yikart/AiToEarn) | ![Stars](https://img.shields.io/github/stars/yikart/AiToEarn?label=&style=flat-square&color=475569) | Drafts and schedules social posts. Its China and international sites need separate authorization. | Draft a Xiaohongshu post and a Douyin caption for one demo. Compare the openings. |
| [Postiz](https://github.com/gitroomhq/postiz-app) | ![Stars](https://img.shields.io/github/stars/gitroomhq/postiz-app?label=&style=flat-square&color=475569) | Turns a long YouTube video into captioned vertical clips and per-channel drafts. | Clip a tutorial you own. Check whether each excerpt makes sense on its own. |
| [WeChatSync](https://github.com/wechatsync/Wechatsync) | ![Stars](https://img.shields.io/github/stars/wechatsync/Wechatsync?label=&style=flat-square&color=475569) | Copies one article into drafts on several platforms via a browser extension with MCP support. | Send a sample article to Zhihu and Juejin drafts. Compare images and code blocks. |
| [social-auto-upload](https://github.com/dreammis/social-auto-upload) | ![Stars](https://img.shields.io/github/stars/dreammis/social-auto-upload?label=&style=flat-square&color=475569) | Provides a CLI and agent skills for uploading video and image posts across platforms. | Compare the Douyin and Bilibili upload options for one video before sending it. |
| [Mixpost](https://github.com/inovector/mixpost) | ![Stars](https://img.shields.io/github/stars/inovector/mixpost?label=&style=flat-square&color=475569) | A self-hosted calendar for scheduling posts across social accounts. | Draft a release note for two networks. Check which fields you can edit separately. |

## Tools for agents

| Project | ★ | What it does | Try this |
| --- | ---: | --- | --- |
| [Lightpanda](https://github.com/lightpanda-io/browser) | ![Stars](https://img.shields.io/github/stars/lightpanda-io/browser?label=&style=flat-square&color=475569) | A headless browser written in Zig for agents and automation. | Load a JavaScript page and compare the resulting text with Chrome. |
| [Moli](https://github.com/lexmount/moli) | ![Stars](https://img.shields.io/github/stars/lexmount/moli?label=&style=flat-square&color=475569) | A Rust headless browser that computes layout and paints on demand. | Read a page as text, then request a screenshot. Measure both steps. |
| [agent-browser](https://github.com/vercel-labs/agent-browser) | ![Stars](https://img.shields.io/github/stars/vercel-labs/agent-browser?label=&style=flat-square&color=475569) | A CLI that gives elements short references in a page snapshot. | Use `snapshot -i` to find a button. Check the references again after a click. |
| [Playwright MCP](https://github.com/microsoft/playwright-mcp) | ![Stars](https://img.shields.io/github/stars/microsoft/playwright-mcp?label=&style=flat-square&color=475569) | Lets an agent navigate a browser through accessibility snapshots. | Try filling a sample form using only labels and roles. |
| [GitHub MCP Server](https://github.com/github/github-mcp-server) | ![Stars](https://img.shields.io/github/stars/github/github-mcp-server?label=&style=flat-square&color=475569) | Exposes repository, issue and pull request tools to agents. | In read-only mode, trace a bug report to the patch that closed it. |

## Language experiments

| Project | ★ | What it does | Try this |
| --- | ---: | --- | --- |
| [Calor](https://github.com/juanmicrosoft/calor) | ![Stars](https://img.shields.io/github/stars/juanmicrosoft/calor?label=&style=flat-square&color=475569) | A language that makes contracts and side effects explicit for coding agents. | Write a precondition and see how an agent handles an invalid input. |
| [Nexa](https://github.com/Nexa-Language/Nexa) | ![Stars](https://img.shields.io/github/stars/Nexa-Language/Nexa?label=&style=flat-square&color=475569) | A language and runtime for agent programs with budgets and time limits. | Give two parallel tasks a small budget. Observe what stops when it runs out. |

## Context and memory

| Project | ★ | What it does | Try this |
| --- | ---: | --- | --- |
| [Context7](https://github.com/upstash/context7) | ![Stars](https://img.shields.io/github/stars/upstash/context7?label=&style=flat-square&color=475569) | Fetches library documentation for agents through a CLI or MCP. | Ask about an API that changed between two versions. Check the cited version. |
| [OpenViking](https://github.com/volcengine/OpenViking) | ![Stars](https://img.shields.io/github/stars/volcengine/OpenViking?label=&style=flat-square&color=475569) | Organizes resources, memories and skills in a filesystem hierarchy. | Trace which directory supplied the context for a task. |
| [Mem0](https://github.com/mem0ai/mem0) | ![Stars](https://img.shields.io/github/stars/mem0ai/mem0?label=&style=flat-square&color=475569) | Retrieves relevant memories across conversations. | Correct a preference and check which value a new session recalls. |
| [Letta](https://github.com/letta-ai/letta) | ![Stars](https://img.shields.io/github/stars/letta-ai/letta?label=&style=flat-square&color=475569) | Gives agents persistent state and editable memory. | Inspect a memory block before and after teaching the agent a rule. |

## Research and office work

| Project | ★ | What it does | Try this |
| --- | ---: | --- | --- |
| [Claude Cowork](https://claude.com/product/cowork) | — | Delegates multi-step work on files to a desktop agent. | Give it a sample folder of reports and ask for an index with sources. |
| [Perplexity](https://www.perplexity.ai/) | — | Searches the web and links answers to sources. | Pick a numerical claim and trace it to the original measurement. |
| [Gemini Notebook](https://notebook.google/) | — | Answers questions using the sources you select. Previously called NotebookLM. | Give it two conflicting reports. Ask for the passage behind each figure. |

## Workflow engines

| Project | ★ | What it does | Try this |
| --- | ---: | --- | --- |
| [LangGraph](https://github.com/langchain-ai/langgraph) | ![Stars](https://img.shields.io/github/stars/langchain-ai/langgraph?label=&style=flat-square&color=475569) | Runs stateful graphs with checkpoints and human approval steps. | Pause for approval, restart the process and inspect which steps run twice. |
| [Dify](https://github.com/langgenius/dify) | ![Stars](https://img.shields.io/github/stars/langgenius/dify?label=&style=flat-square&color=475569) | Connects knowledge retrieval, models and tools in a visual app builder. | Update a source document and trace how the answer changes. |
| [CrewAI](https://github.com/crewAIInc/crewAI) | ![Stars](https://img.shields.io/github/stars/crewAIInc/crewAI?label=&style=flat-square&color=475569) | Defines agent roles, tasks and handoffs in code. | Give a researcher and a reviewer separate roles. Inspect the handoff. |
| [n8n](https://github.com/n8n-io/n8n) | ![Stars](https://img.shields.io/github/stars/n8n-io/n8n?label=&style=flat-square&color=475569) | Connects model calls to events and actions across services. | Route a sample email into a draft and stop for review before sending. |

## Testing and traces

| Project | ★ | What it does | Try this |
| --- | ---: | --- | --- |
| [Terminal-Bench](https://www.tbench.ai/) | — | Tests agents on tasks in terminal environments. | Hold the model and task fixed. Compare two harnesses on the same test. |
| [LangSmith](https://www.langchain.com/langsmith/observability) | — | Traces agent runs and evaluates their outputs. | Find the first tool call where two runs take different paths. |
| [Langfuse](https://github.com/langfuse/langfuse) | ![Stars](https://img.shields.io/github/stars/langfuse/langfuse?label=&style=flat-square&color=475569) | Records traces, latency and cost across model calls. | Identify the retry that adds the most time to a request. |
| [Braintrust](https://docs.braintrust.dev/) | — | Turns example inputs and scoring rules into repeatable evaluations. | Save a failed example and compare two prompt revisions against it. |

[Back to top](#ai-radar) · [Selection criteria](ABOUT.md) · [简体中文](README.zh-CN.md)
