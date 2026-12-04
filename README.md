# Stylianos Fragkiadakis

**Conversational AI Developer** · Heidenheim an der Brenz, Germany

I build AI assistants and measure how often they find the right answer.
About two years of professional experience building production chatbots for more than 5 enterprise and
public-sector clients (Python, Rasa, Docker, API integrations). Since then I've built a RAG chatbot with
tool calling, an MCP server and evaluation, a GPU monitoring stack on Docker and Kubernetes, and an n8n workflow with Claude.

Open to **Python developer, AI engineering and software testing / QA roles** (incl. LLM evaluation) anywhere in Germany (happy to relocate) or remote.

**Languages:** English (C1) · German (B1, B2 exam in January 2027) · Greek (native)

## Featured projects
- **[Coffee Assistant](https://github.com/sfragkiadakhs/coffee-assistant)**: RAG chatbot that answers coffee
  questions from a knowledge base and names its source. When the base can't answer, it searches the web
  through OpenAI tool calling. Hybrid search (keyword + vector) finds the right chunk in 79% of test
  questions (keyword only: 55%). It keeps the chat history, and an MCP server lets Claude Desktop use it as a tool.
  An eval of borderline questions took a prompt fix from 10/27 to 24/27 correct answer types (database, web or refusal).
  pytest, PostgreSQL logging, Grafana, Docker Compose. LLM Zoomcamp 2026 capstone. [Live demo](https://coffee-assist.streamlit.app/)
- **[gpu-monitoring-lab](https://github.com/sfragkiadakhs/gpu-monitoring-lab)**: GPU monitoring stack built and
  debugged on my laptop. Prometheus, node_exporter and Grafana run on Kubernetes (kind), GPU metrics come
  from DCGM (NVIDIA Container Toolkit), dashboards as code. 7 real problems written up as incident reports.
- **[n8n-workflows](https://github.com/sfragkiadakhs/n8n-workflows)**: a customer request comes in as free text,
  Claude answers with JSON (products, urgency, a first reply draft), and a Code node turns it into CRM fields.
  Runs locally in Docker.

<details><summary>Earlier projects</summary>

- [APIwithCRUDoperations](https://github.com/sfragkiadakhs/APIwithCRUDoperations): Java / Spring Boot REST API (JPA/Hibernate, MySQL)
- [WebChatroom](https://github.com/sfragkiadakhs/WebChatroom): real-time text and video chat (WebSockets, WebRTC)
- [BackInTimeMVC](https://github.com/sfragkiadakhs/BackInTimeMVC): turn-based board game in Unity/C# (MVC pattern)
</details>

## Tech
- **Used professionally:** Python, Rasa, Docker, Linux, Git, REST APIs, Google Cloud (VMs), nginx
- **Projects:** RAG/LLM apps, OpenAI tool calling, MCP, evaluation (Hit Rate, MRR, LLM-as-judge), pytest, PostgreSQL, DuckDB, n8n, Prometheus, Grafana, Kubernetes (kind)
- **Learning now:** automated tests and evals for LLM apps

## Contact
[LinkedIn](https://www.linkedin.com/in/stylianos-fragkiadakis/)
