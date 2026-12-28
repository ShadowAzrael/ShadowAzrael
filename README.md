<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,50:1e3a8a,100:0ea5e9&height=210&section=header&text=ShadowAzrael&fontSize=56&fontColor=ffffff&fontAlignY=38&desc=AI%20Agent%20Engineering%20%C2%B7%20Tool%20Calling%20%C2%B7%20MCP%20%C2%B7%20RAG&descAlignY=62&descSize=17" width="100%" alt="ShadowAzrael Header Banner" />
</div>

<div align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=17&pause=1400&color=38BDF8&center=true&vCenter=true&width=760&lines=AI+Agent+Engineering+%7C+LangGraph+%C2%B7+MCP+%C2%B7+RAG+%C2%B7+Guardrails;Building+Controllable+LLM+Workflows+%26+Tool-Use+Systems;AI+Agent+%E5%BC%80%E5%8F%91%E4%B8%8E%E7%A0%94%E7%A9%B6+%C2%B7+%E4%B8%93%E6%B3%A8%E5%B7%A5%E5%85%B7%E8%B0%83%E7%94%A8%E3%80%81%E7%8A%B6%E6%80%81%E7%BC%96%E6%8E%92%E4%B8%8E%E6%A3%80%E7%B4%A2%E8%AF%84%E6%B5%8B" alt="Typing Subtitle" />
</div>

<div align="center">
  <img src="https://img.shields.io/badge/Focus-AI_Agent_Engineering-0EA5E9?style=for-the-badge" alt="Focus: AI Agent Engineering" />
  <img src="https://img.shields.io/badge/Open_Source-Dify_%26_Obelisk_PRs_Merged-10B981?style=for-the-badge" alt="Open Source: Dify and Obelisk" />
  <a href="https://github.com/ShadowAzrael">
    <img src="https://img.shields.io/badge/GitHub-ShadowAzrael-0F172A?style=for-the-badge&logo=github&logoColor=white" alt="GitHub ShadowAzrael" />
  </a>
</div>

---

## 🧭 About & Focus / 方向与研究

Focused on **AI Agent engineering** — building controllable LLM workflows, standardized tool-calling interfaces, hybrid retrieval evaluation, and auditable execution pipelines.

专注 **AI Agent 工程开发与研究**，围绕可控工作流编排、标准化工具协议、检索增强评测与可审计执行链路进行持续实践与开源贡献。

| 领域 / Area | 实践内容 / Current Focus |
| :--- | :--- |
| **Stateful Agent Workflows**<br/>状态机编排与人工介入 | LangGraph stateful graphs, database checkpointing, `interrupt` / Human-in-the-Loop approval, and restart recovery.<br/>基于 LangGraph 的状态编排、数据库检查点持久化、人工审批中断与故障恢复。 |
| **Protocols & Tool Calling**<br/>协议接入与工具调用 | OpenAI Responses API tool integration, Dify plugin development, and FastMCP stdio server implementation.<br/>OpenAI Responses API 工具集成、Dify 官方插件开发与 FastMCP 服务端实现。 |
| **RAG & Memory**<br/>检索增强与记忆机制 | Hybrid vector + Neo4j knowledge graph retrieval, RAG evaluation scripts, and agent session memory optimization.<br/>向量检索与 Neo4j 知识图谱融合、RAG 评测基准及 Agent 会话记忆召回优化。 |
| **Guardrails & Sandboxing**<br/>安全护栏与隔离执行 | Prompt injection filtering, deterministic rule validation, audit tracing, and Wasmtime sandboxed execution.<br/>提示注入过滤、确定性风控规则校验、链路审计与 Wasmtime 沙箱隔离执行。 |

---

## 🤝 Open Source Contributions / 开源贡献

| 仓库 / Repository | PR | 状态 / Status | 内容 / Summary |
| :--- | :---: | :---: | :--- |
| [`langgenius/dify-official-plugins`](https://github.com/langgenius/dify-official-plugins) | [#4435](https://github.com/langgenius/dify-official-plugins/pull/4435) | ![Merged](https://img.shields.io/badge/Merged-8957E5?style=flat-square&logo=git&logoColor=white) | `feat(openai_api_compatible)`: configure web search sources for the Responses API.<br/>为 `openai_api_compatible` 插件新增 OpenAI Responses API 的 Web Search 来源配置支持。 |
| [`tommy0103/obelisk`](https://github.com/tommy0103/obelisk) | [#368](https://github.com/tommy0103/obelisk/pull/368) | ![Merged](https://img.shields.io/badge/Merged-8957E5?style=flat-square&logo=git&logoColor=white) | `docs(skill)`: skip known-empty memory recall in the first pass.<br/>优化 Agent Skill 记忆召回策略，避免对已知空记忆执行首轮无效查询。 |

---

## 🛠️ Tech Stack / 技术栈矩阵

### AI Agent & LLM Ecosystem

<div align="left">
  <img src="https://img.shields.io/badge/LangGraph-0F172A?style=for-the-badge&logo=langchain&logoColor=38BDF8" alt="LangGraph" />
  <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" alt="LangChain" />
  <img src="https://img.shields.io/badge/MCP_%26_FastMCP-1E293B?style=for-the-badge&logo=modelcontextprotocol&logoColor=38BDF8" alt="MCP" />
  <img src="https://img.shields.io/badge/Dify_Plugins-1D4ED8?style=for-the-badge&logo=probot&logoColor=white" alt="Dify Plugins" />
  <img src="https://img.shields.io/badge/OpenAI_Responses_API-111827?style=for-the-badge&logo=openapiinitiative&logoColor=38BDF8" alt="OpenAI Responses API" />
  <img src="https://img.shields.io/badge/Ollama-0F172A?style=for-the-badge&logo=ollama&logoColor=white" alt="Ollama" />
  <img src="https://img.shields.io/badge/RAG_%26_Eval-0369A1?style=for-the-badge&logo=databricks&logoColor=white" alt="RAG and Eval" />
  <img src="https://img.shields.io/badge/Neo4j-008CC1?style=for-the-badge&logo=neo4j&logoColor=white" alt="Neo4j" />
  <img src="https://img.shields.io/badge/Wasmtime-654FF0?style=for-the-badge&logo=webassembly&logoColor=white" alt="Wasmtime" />
</div>

### Languages, Backend & Tooling

<div align="left">
  <img src="https://skillicons.dev/icons?i=py,java,cs,js,fastapi,spring,mysql,docker,git,linux,vscode&perline=11" alt="Languages and Tooling" />
</div>

---

## 📈 Contribution Activity / 活跃度图表

<div align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=ShadowAzrael&bg_color=0d1117&color=38bdf8&line=0ea5e9&point=e2e8f0&area=true&hide_border=true" width="100%" alt="ShadowAzrael Contribution Activity Graph" />
</div>

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0ea5e9,50:1e3a8a,100:0f172a&height=100&section=footer" width="100%" alt="Footer Wave" />
</div>
