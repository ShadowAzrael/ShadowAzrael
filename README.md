<div align="center">
  <img src="./assets/mecha-banner.jpg" width="100%" alt="RX-AZRAEL-01 Anime Mecha Hangar Banner" />
  <br />
  <img src="./assets/gundam-hud.svg" width="100%" alt="Mobile Suit OS HUD — ShadowAzrael" />
</div>

<div align="center">
  <img src="https://img.shields.io/badge/UNIT-RX--AZRAEL--01-38BDF8?style=for-the-badge&labelColor=0B1326" alt="Unit RX-AZRAEL-01" />
  <img src="https://img.shields.io/badge/CLASS-AI_AGENT_ENGINEER-F59E0B?style=for-the-badge&labelColor=0B1326" alt="AI Agent Engineer" />
  <img src="https://img.shields.io/badge/SORTIE-2_OSS_PRs_MERGED-10B981?style=for-the-badge&labelColor=0B1326" alt="2 Open Source PRs Merged" />
  <a href="https://github.com/ShadowAzrael">
    <img src="https://img.shields.io/badge/PILOT-SHADOWAZRAEL-EF4444?style=for-the-badge&logo=github&logoColor=white&labelColor=0B1326" alt="GitHub ShadowAzrael" />
  </a>
</div>

<br />
<img src="./assets/mecha-divider.svg" width="100%" alt="" />

## 🛰️ Pilot Profile & Unit Spec / 驾驶员档案与机体配置

```yaml
mobile_suit:
  unit: "RX-AZRAEL-01"
  pilot: "ShadowAzrael"
  os: "G.U.N.D.A.M. (Graph-orchestrated Unified Neural Decision & Agentic Module)"
  mission: "AI Agent Engineering · Tool Calling · MCP · RAG Eval"
  subsystems:
    - "Stateful Workflows : LangGraph 状态机编排、检查点持久化、人工审批中断 (HITL) 与断点恢复"
    - "Tool & Protocols   : OpenAI Responses API 工具集成、Dify 插件扩展与 FastMCP 服务端实现"
    - "RAG & Memory       : 向量检索 + Neo4j 知识图谱融合、RAG 评测基准与会话记忆召回优化"
    - "Guardrails & Box   : 提示注入过滤、确定性风控校验、链路审计与 Wasmtime 隔离沙箱"
  status: "OPERATIONAL // 持续研究与开源贡献中"
```

<details>
  <summary><b>📡 展开查看机体控制链路示意图 / Expand Agent Architecture Schematic</b></summary>
  <br />

```mermaid
flowchart LR
    A["🛡️ Sensor Guardrails<br/>输入规范化与注入拦截"] --> B["🧠 LangGraph Core<br/>状态机编排与意图路由"]
    B --> C{"⚡ Risk / HITL<br/>风控与人工审批中断"}
    C -->|Tool & Knowledge| D["🔧 MCP / Dify / RAG<br/>工具协议与图谱向量检索"]
    C -->|Checkpoint Resume| E["📦 Deterministic Exec<br/>状态恢复与 Wasmtime 沙箱"]
    D --> E
    E --> F["📊 Audit Telemetry<br/>全链路追踪与评测闭环"]
```

</details>

<br />
<img src="./assets/mecha-divider.svg" width="100%" alt="" />

## 🎯 Open Source Sorties / 开源出击记录

| 目标仓库 / Target | 任务编号 / PR | 状态 / Status | 战果摘要 / Debrief |
| :--- | :---: | :---: | :--- |
| [`langgenius/dify-official-plugins`](https://github.com/langgenius/dify-official-plugins) | [#4435](https://github.com/langgenius/dify-official-plugins/pull/4435) | ![Merged](https://img.shields.io/badge/MERGED-8957E5?style=flat-square&logo=git&logoColor=white) | `feat(openai_api_compatible)`: configure web search sources for the Responses API.<br/>为 `openai_api_compatible` 插件新增 OpenAI Responses API 的 Web Search 来源配置支持。 |
| [`tommy0103/obelisk`](https://github.com/tommy0103/obelisk) | [#368](https://github.com/tommy0103/obelisk/pull/368) | ![Merged](https://img.shields.io/badge/MERGED-8957E5?style=flat-square&logo=git&logoColor=white) | `docs(skill)`: skip known-empty memory recall in the first pass.<br/>优化 Agent Skill 记忆召回策略，避免对已知空记忆执行首轮无效查询。 |

<br />
<img src="./assets/mecha-divider.svg" width="100%" alt="" />

## ⚙️ Armaments & Tech Arsenal / 武装模块与技术栈

### Core Agent Systems / 核心 Agent 武装

<div align="left">
  <img src="https://img.shields.io/badge/LangGraph-0B1326?style=for-the-badge&logo=langchain&logoColor=38BDF8" alt="LangGraph" />
  <img src="https://img.shields.io/badge/LangChain-11262D?style=for-the-badge&logo=langchain&logoColor=34D399" alt="LangChain" />
  <img src="https://img.shields.io/badge/MCP_%26_FastMCP-13203B?style=for-the-badge&logo=modelcontextprotocol&logoColor=38BDF8" alt="MCP and FastMCP" />
  <img src="https://img.shields.io/badge/Dify_Plugins-1E3A8A?style=for-the-badge&logo=probot&logoColor=F59E0B" alt="Dify Plugins" />
  <img src="https://img.shields.io/badge/OpenAI_Responses_API-0F172A?style=for-the-badge&logo=openapiinitiative&logoColor=38BDF8" alt="OpenAI Responses API" />
  <img src="https://img.shields.io/badge/Ollama-0B1326?style=for-the-badge&logo=ollama&logoColor=white" alt="Ollama" />
  <img src="https://img.shields.io/badge/RAG_%26_Eval-0C4A6E?style=for-the-badge&logo=databricks&logoColor=F59E0B" alt="RAG and Eval" />
  <img src="https://img.shields.io/badge/Neo4j-006B94?style=for-the-badge&logo=neo4j&logoColor=white" alt="Neo4j" />
  <img src="https://img.shields.io/badge/Wasmtime-4C1D95?style=for-the-badge&logo=webassembly&logoColor=white" alt="Wasmtime" />
</div>

### Frame Languages & Tooling / 机架语言与基建

<div align="left">
  <img src="https://skillicons.dev/icons?i=py,java,cs,js,fastapi,spring,mysql,docker,git,linux,vscode&perline=11" alt="Languages and Tooling" />
</div>

<br />
<img src="./assets/mecha-divider.svg" width="100%" alt="" />

## 📈 Telemetry & Activity / 机体活跃度遥测

<div align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=ShadowAzrael&bg_color=060a14&color=38bdf8&line=f59e0b&point=ef4444&area=true&area_color=38bdf8&hide_border=true" width="100%" alt="ShadowAzrael Mecha Telemetry Activity Graph" />
</div>

<br />
<div align="center">
  <img src="./assets/gundam-footer.svg" width="100%" alt="Launch Deck Footer" />
</div>
