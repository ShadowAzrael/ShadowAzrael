<div align="center">
  <img src="./assets/els-qant-banner.jpg" width="100%" alt="GNT-0000/ELS — ELS Qan[T] Anime Key Visual Banner" />
  <br />
  <img src="./assets/els-qant-hud.svg" width="100%" alt="ELS Qan[T] Quantum System HUD — ShadowAzrael" />
</div>

<div align="center">
  <img src="https://img.shields.io/badge/UNIT-ELS_QAN%5BT%5D-34D399?style=for-the-badge&labelColor=04151C" alt="Unit ELS Qan[T]" />
  <img src="https://img.shields.io/badge/SYSTEM-QUANTUM_AGENT_CORE-2DD4BF?style=for-the-badge&labelColor=04151C" alt="Quantum Agent Core" />
  <img src="https://img.shields.io/badge/SORTIE-2_OSS_PRs_MERGED-10B981?style=for-the-badge&labelColor=04151C" alt="2 Open Source PRs Merged" />
  <a href="https://github.com/ShadowAzrael">
    <img src="https://img.shields.io/badge/PILOT-SHADOWAZRAEL-94A3B8?style=for-the-badge&logo=github&logoColor=04151C&labelColor=04151C" alt="GitHub ShadowAzrael" />
  </a>
</div>

<br />
<img src="./assets/els-divider.svg" width="100%" alt="" />

## 🌌 Veda Link & Unit Spec / 机体配置与量子档案

```yaml
mobile_suit:
  unit: "GNT-0000/ELS · ELS Qan[T]"
  pilot: "ShadowAzrael"
  network: "Veda Quantum Link // AI Agent Engineering"
  directive: "The Dialogues to Come · 可控智能体与标准化工具协同"
  subsystems:
    - "Quantum Graph    : LangGraph 状态机编排、检查点持久化、人工审批中断 (HITL) 与断点恢复"
    - "GN Drive Bus     : OpenAI Responses API 工具集成、Dify 官方插件扩展与 FastMCP 协议实现"
    - "Veda Memory      : 向量检索 + Neo4j 知识图谱融合、RAG 评测基准与会话记忆召回优化"
    - "GN Field & Box   : 提示注入防护、确定性风控规则校验、链路审计与 Wasmtime 沙箱隔离"
  status: "SYNCHRONIZED // 持续构建与开源贡献中"
```

<details>
  <summary><b>💠 展开查看量子控制链路示意图 / Expand Quantum Agent Schematic</b></summary>
  <br />

```mermaid
flowchart LR
    A["🛡️ GN Field Guardrails<br/>输入规范化与提示注入拦截"] --> B["🌌 Veda / LangGraph Core<br/>状态机编排与意图路由"]
    B --> C{"💠 Quantum Burst / HITL<br/>风控判定与人工审批中断"}
    C -->|Tool & Memory Bits| D["🔧 MCP / Dify / RAG<br/>工具协议与图谱向量检索"]
    C -->|Checkpoint Resume| E["⚙️ Deterministic Exec<br/>状态恢复与 Wasmtime 沙箱"]
    D --> E
    E --> F["📡 Telemetry & Eval<br/>全链路审计与评测闭环"]
```

</details>

<br />
<img src="./assets/els-divider.svg" width="100%" alt="" />

## 💠 Open Source Sorties / 开源出击记录

| 目标仓库 / Target | 任务编号 / PR | 状态 / Status | 战果摘要 / Debrief |
| :--- | :---: | :---: | :--- |
| [`langgenius/dify-official-plugins`](https://github.com/langgenius/dify-official-plugins) | [#4435](https://github.com/langgenius/dify-official-plugins/pull/4435) | ![Merged](https://img.shields.io/badge/MERGED-10B981?style=flat-square&logo=git&logoColor=white) | `feat(openai_api_compatible)`: configure web search sources for the Responses API.<br/>为 `openai_api_compatible` 插件新增 OpenAI Responses API 的 Web Search 来源配置支持。 |
| [`tommy0103/obelisk`](https://github.com/tommy0103/obelisk) | [#368](https://github.com/tommy0103/obelisk/pull/368) | ![Merged](https://img.shields.io/badge/MERGED-10B981?style=flat-square&logo=git&logoColor=white) | `docs(skill)`: skip known-empty memory recall in the first pass.<br/>优化 Agent Skill 记忆召回策略，避免对已知空记忆执行首轮无效查询。 |

<br />
<img src="./assets/els-divider.svg" width="100%" alt="" />

## ⚙️ GN Armaments & Tech Arsenal / 量子武装与技术栈

### Core Agent Systems / 核心 Agent 武装

<div align="left">
  <img src="https://img.shields.io/badge/LangGraph-04151C?style=for-the-badge&logo=langchain&logoColor=34D399" alt="LangGraph" />
  <img src="https://img.shields.io/badge/LangChain-072226?style=for-the-badge&logo=langchain&logoColor=6EE7B7" alt="LangChain" />
  <img src="https://img.shields.io/badge/MCP_%26_FastMCP-09262E?style=for-the-badge&logo=modelcontextprotocol&logoColor=2DD4BF" alt="MCP and FastMCP" />
  <img src="https://img.shields.io/badge/Dify_Plugins-0F2D3A?style=for-the-badge&logo=probot&logoColor=E2E8F0" alt="Dify Plugins" />
  <img src="https://img.shields.io/badge/OpenAI_Responses_API-061C24?style=for-the-badge&logo=openapiinitiative&logoColor=34D399" alt="OpenAI Responses API" />
  <img src="https://img.shields.io/badge/Ollama-0A1E26?style=for-the-badge&logo=ollama&logoColor=E2E8F0" alt="Ollama" />
  <img src="https://img.shields.io/badge/RAG_%26_Eval-064E3B?style=for-the-badge&logo=databricks&logoColor=6EE7B7" alt="RAG and Eval" />
  <img src="https://img.shields.io/badge/Neo4j-0F4C5C?style=for-the-badge&logo=neo4j&logoColor=E2E8F0" alt="Neo4j" />
  <img src="https://img.shields.io/badge/Wasmtime-1E293B?style=for-the-badge&logo=webassembly&logoColor=5EEAD4" alt="Wasmtime" />
</div>

### Frame Languages & Tooling / 机架语言与基建

<div align="left">
  <img src="https://skillicons.dev/icons?i=py,java,cs,js,fastapi,spring,mysql,docker,git,linux,vscode&perline=11" alt="Languages and Tooling" />
</div>

<br />
<img src="./assets/els-divider.svg" width="100%" alt="" />

## 📈 GN Particle Telemetry / 量子活跃度遥测

<div align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=ShadowAzrael&bg_color=03080e&color=6ee7b7&line=34d399&point=e2e8f0&area=true&area_color=10b981&hide_border=true" width="100%" alt="ShadowAzrael ELS Qan[T] GN Telemetry Activity Graph" />
</div>

<br />
<div align="center">
  <img src="./assets/els-footer.svg" width="100%" alt="ELS Qan[T] Quantum Link Footer" />
</div>
