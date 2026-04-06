# How DeerFlow Works（精简）

面向 **Lead Agent** 的约定摘要，便于快速理解对话、工具与文件 I/O。完整规则以 harness 内系统提示为准，见 `backend/packages/harness/deerflow/agents/lead_agent/prompt.py`。

## 对话层（消息 I/O）

| 方向 | 约定 |
|------|------|
| **入** | 用户自然语言；上传文件路径会出现在上下文的 `<uploaded_files>`，用 `read_file` 读。 |
| **出** | 思考只用于规划，**必须**再给用户可见回复；语气清晰、偏自然段落，默认少堆砌列表；**与用户语言一致**。 |
| **多工具** | 能并行就并行调用工具，减少往返。 |

## 澄清 I/O（中断式）

- 流程：**澄清 → 计划 → 执行**。缺信息、多义、多方案、有风险、需建议确认 → **先** `ask_clarification`，**不要**边做边问。
- `ask_clarification(question, clarification_type, context?, options?)` 会**打断执行**，等用户回复后再继续。

## 沙箱文件 I/O（路径契约）

| 路径 | 用途 |
|------|------|
| `/mnt/user-data/uploads` | 用户上传；PDF/PPT/Office 旁路可能有对应 `.md` |
| `/mnt/user-data/workspace` | 临时加工、中间产物 |
| `/mnt/user-data/outputs` | **最终交付物**必须放这里，并用 `present_file`（等）交给用户 |

若部署配置了 `sandbox.mounts`，还会有其它挂载路径，系统会在提示词中暴露给 agent。

## Skill I/O

- 列表在系统提示的 `<available_skills>`；匹配场景时用 `read_file` 读该 skill 主文件，再按其中引用**渐进加载**子资源。
- 复杂任务：**先**加载相关 skill 再动手。

## 检索 / 引用 I/O

- 使用 `web_search`、`web_fetch` 等外部信息：**正文**紧跟 `[citation:标题](URL)`；文末 **Sources** 用标准链接 `[标题](URL) - 说明`，不要用 `citation:` 前缀。

## 子代理 I/O（`task`）

- **入**：`task(description, prompt, subagent_type)`；每轮最多 **N** 个并行 `task`（超限会被丢弃，需分批）。
- **出**：阻塞直到子代理结束，返回摘要/路径/结论；主代理负责**汇总**。
- 子代理（如 general-purpose）：**不问澄清**；输出含摘要、要点、产物路径、问题、外部引用格式同上。

## Harness / SDK 隐式 I/O（集成方）

- 默认工厂会从磁盘读 `config.yaml`、`extensions_config.json`、skills、memory 等；将 harness 当库嵌入时需自备这些资源或走参数化 API。详见 `backend/docs/rfc-create-deerflow-agent.md`。

## 源码锚点

工作目录与交付物约定定义于 `backend/packages/harness/deerflow/agents/lead_agent/prompt.py` 中的 `<working_directory>` 段落（随版本可能变动，以仓库内文件为准）。
