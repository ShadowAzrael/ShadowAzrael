<div align="center">
  <img src="https://raw.githubusercontent.com/ShadowAzrael/ShadowAzrael/main/assets/els-qant-banner.jpg?v=61a0709" width="100%" alt="GNT-0000/ELS — ELS Qan[T] Canonical Anime Banner" />
  <br />
  <img src="https://raw.githubusercontent.com/ShadowAzrael/ShadowAzrael/main/assets/els-qant-hud.svg?v=61a0709" width="100%" alt="ELS Qan[T] Quantum Link HUD — ShadowAzrael" />
</div>

<div align="center">
  <img src="https://img.shields.io/badge/UNIT-ELS_QAN%5BT%5D-5C6BC0?style=for-the-badge&labelColor=0F1733" alt="Unit ELS Qan[T]" />
  <img src="https://img.shields.io/badge/SYSTEM-QUANTUM_AGENT_CORE-14B8A6?style=for-the-badge&labelColor=0F1733" alt="Quantum Agent Core" />
  <img src="https://img.shields.io/badge/SORTIE-2_OSS_PRs_MERGED-C26A74?style=for-the-badge&labelColor=0F1733" alt="2 Open Source PRs Merged" />
  <a href="https://github.com/ShadowAzrael">
    <img src="https://img.shields.io/badge/PILOT-SHADOWAZRAEL-CBD5E1?style=for-the-badge&logo=github&logoColor=0F1733&labelColor=0F1733" alt="GitHub ShadowAzrael" />
  </a>
</div>

<br />
<img src="https://raw.githubusercontent.com/ShadowAzrael/ShadowAzrael/main/assets/els-divider.svg?v=61a0709" width="100%" alt="" />

## 🌌 机体配置与量子档案 · Veda Link & Unit Spec

> **机体编号**：`GNT-0000/ELS · ELS Qan[T]` ｜ **驾驶员**：`ShadowAzrael` ｜ **主攻方向**：**AI Agent 工程开发与研究**
>
> **核心理念**：*The Dialogues to Come* —— 构建可控、可恢复、可审计的智能体工作流与标准化工具协同链路。

| 核心模块 | 实践方向与工程重点 |
| :--- | :--- |
| **状态编排 · Quantum Graph** | 基于 **LangGraph** 实现状态机编排、数据库检查点持久化、`interrupt` / 人工介入审批（HITL）与故障断点恢复。 |
| **工具协议 · GN Drive Bus** | 实践 **OpenAI Responses API** 工具集成、**Dify** 官方插件扩展与 **FastMCP** 标准化服务端协议接入。 |
| **检索记忆 · Veda Memory** | 结合向量检索与 **Neo4j** 知识图谱构建混合 RAG，编写召回评测基准并优化 Agent 会话记忆机制。 |
| **安全沙箱 · GN Field & Box** | 落实输入规范化、提示注入拦截、确定性风控校验、全链路 `trace_id` 审计与 **Wasmtime** 隔离沙箱执行。 |

### 💠 量子控制链路示意图 · Quantum Agent Pipeline

<div align="center">
  <img src="https://raw.githubusercontent.com/ShadowAzrael/ShadowAzrael/main/assets/els-architecture.svg?v=61a0709" width="100%" alt="ELS-Q Quantum Agent 工程执行与风控闭环架构图" />
</div>

<br />
<img src="https://raw.githubusercontent.com/ShadowAzrael/ShadowAzrael/main/assets/els-divider.svg?v=61a0709" width="100%" alt="" />

## 💠 开源出击记录 · Open Source Sorties

| 目标仓库 / Target | 任务编号 / PR | 状态 / Status | 战果摘要 / Debrief |
| :--- | :---: | :---: | :--- |
| [`langgenius/dify-official-plugins`](https://github.com/langgenius/dify-official-plugins) | [#4435](https://github.com/langgenius/dify-official-plugins/pull/4435) | ![Merged](https://img.shields.io/badge/MERGED-14B8A6?style=flat-square&logo=git&logoColor=white) | `feat(openai_api_compatible)`: configure web search sources for the Responses API.<br/>为 `openai_api_compatible` 插件新增 OpenAI Responses API 的 Web Search 来源配置支持。 |
| [`tommy0103/obelisk`](https://github.com/tommy0103/obelisk) | [#368](https://github.com/tommy0103/obelisk/pull/368) | ![Merged](https://img.shields.io/badge/MERGED-14B8A6?style=flat-square&logo=git&logoColor=white) | `docs(skill)`: skip known-empty memory recall in the first pass.<br/>优化 Agent Skill 记忆召回策略，避免对已知空记忆执行首轮无效查询。 |

<br />
<img src="https://raw.githubusercontent.com/ShadowAzrael/ShadowAzrael/main/assets/els-divider.svg?v=61a0709" width="100%" alt="" />

## ⚙️ 量子武装与技术栈 · GN Armaments & Tech Arsenal

### Core Agent Systems / 核心 Agent 武装

<div align="left">
  <img src="https://img.shields.io/badge/LangGraph-0F1733?style=for-the-badge&logo=langchain&logoColor=2DD4BF" alt="LangGraph" />
  <img src="https://img.shields.io/badge/LangChain-16224A?style=for-the-badge&logo=langchain&logoColor=5EEAD4" alt="LangChain" />
  <img src="https://img.shields.io/badge/MCP_%26_FastMCP-1E2952?style=for-the-badge&logo=modelcontextprotocol&logoColor=2DD4BF" alt="MCP and FastMCP" />
  <img src="https://img.shields.io/badge/Dify_Plugins-3F4C85?style=for-the-badge&logo=probot&logoColor=F1F5F9" alt="Dify Plugins" />
  <img src="https://img.shields.io/badge/OpenAI_Responses_API-0F1733?style=for-the-badge&logo=openapiinitiative&logoColor=5EEAD4" alt="OpenAI Responses API" />
  <img src="https://img.shields.io/badge/Ollama-1B2440?style=for-the-badge&logo=ollama&logoColor=F1F5F9" alt="Ollama" />
  <img src="https://img.shields.io/badge/RAG_%26_Eval-0F5C58?style=for-the-badge&logo=databricks&logoColor=CCFBF1" alt="RAG and Eval" />
  <img src="https://img.shields.io/badge/Neo4j-2E3B6E?style=for-the-badge&logo=neo4j&logoColor=F1F5F9" alt="Neo4j" />
  <img src="https://img.shields.io/badge/Wasmtime-6B3642?style=for-the-badge&logo=webassembly&logoColor=F1F5F9" alt="Wasmtime" />
</div>

### Frame Languages & Tooling / 机架语言与基建

<div align="left">
  <img src="https://skillicons.dev/icons?i=py,java,cs,js,fastapi,spring,mysql,docker,git,linux,vscode&perline=11" alt="Languages and Tooling" />
</div>

<br />
<img src="https://raw.githubusercontent.com/ShadowAzrael/ShadowAzrael/main/assets/els-divider.svg?v=61a0709" width="100%" alt="" />

## 📈 量子活跃度遥测 · GN Particle Telemetry

<div align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=ShadowAzrael&bg_color=070a16&color=e2e8f0&line=2dd4bf&point=c26a74&area=true&area_color=5c6bc0&hide_border=true" width="100%" alt="ShadowAzrael ELS Qan[T] GN Telemetry Activity Graph" />
</div>

<br />
<div align="center">
  <img src="https://raw.githubusercontent.com/ShadowAzrael/ShadowAzrael/main/assets/els-footer.svg?v=61a0709" width="100%" alt="ELS Qan[T] Quantum Link Footer" />
</div>
