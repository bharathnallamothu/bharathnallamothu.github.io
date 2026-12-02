---
title: Portfolio Reference | Bharath Nallamothu
permalink: /portfolio-context/
---

# Bharath Nallamothu: portfolio reference

Last updated: December 2, 2026

## Professional profile

**Principal AI Engineer** based in Lewisville, Texas, with 12+ years in software engineering. I build production AI agents and multi-agent systems for engineering research, manufacturing troubleshooting, enterprise assistance, and natural-language data access. My work spans model and tool orchestration, retrieval, evaluation, backend APIs, and the user interfaces that bring those pieces together.

- [Portfolio](https://iambharath.dev/)
- [Current résumé (PDF)](https://iambharath.dev/bharath-nallamothu-principal-ai-engineer-resume.pdf)
- [LinkedIn](https://www.linkedin.com/in/bharath-nallamothu-54664188/)
- [Email](mailto:bharath.nallamothu@gmail.com)

## Experience timeline

| Organization or client | Role | Dates |
| --- | --- | --- |
| Toyota North America | Principal AI Engineer | Jul 2024 – Nov 2026 |
| Verizon | AI Backend Engineer | Oct 2022 – Jul 2024 |
| Novartis | Sr Software Developer | Oct 2020 – Oct 2022 |
| Study Monitor | Sr Software Engineer – Lead | May 2018 – Oct 2020 |
| Arth | Software Developer | Apr 2017 – May 2018 |
| YITSOL | Software Developer | Sep 2015 – Apr 2017 |
| CMC, a TATA Enterprise | IT Engineer | Jun 2014 – Sep 2015 |

**Education:** Bachelor's degree, Jawaharlal Nehru Technological University.

## Selected AI projects

### MaterialGPT · Multi-agent engineering research · Toyota North America

Engineers needed to investigate vehicles, materials, and service histories across sources that were otherwise searched separately. I architected a supervisor-led research workflow that clarified questions, planned the investigation, delegated tasks to specialist agents, and handled iterative follow-ups. The system combined service reports, ANSYS data, technical documentation, PostgreSQL Text-to-SQL, and web search into reports with citations.

**Impact:** The team platform served 1,000+ users and reduced initial research discovery from roughly 4–5 days to minutes.

### GearPal · Manufacturing troubleshooting · Toyota North America

Maintenance teams needed relevant troubleshooting guidance without searching multiple sources manually. I architected an agentic retrieval workflow with permission-aware OpenSearch routing, intent-aware hybrid search, and metadata and file-path filters. A confidence-based fallback broadened the search when internal retrieval did not yield a strong match.

**Impact:** The team platform supported 1,300+ maintenance professionals across 20 shops in 7 North American plants.

### ToyotaGPT · Enterprise AI assistant · Toyota North America

I re-architected the assistant from sequential LLM chains to conditional LangGraph workflows, then to an agent that selected models, tools, and execution paths at runtime. I designed model-specific prompts and structured responses for a consistent interface. I also built persistent sessions, conversation restoration, history, and folders.

**Result:** Other applications could reuse the orchestration through runtime configuration without changing its core logic.

### Data Dialogue · Enterprise Text-to-SQL · Toyota North America

I turned a proof of concept with shared state into a multi-user platform with isolated per-user configuration. I built a Databricks connection-pooling service to handle concurrent requests and added agentic reasoning and dynamic prompting for SQL generation. The work included SQL guardrails, retry handling, and enterprise sign-in.

**Result:** A multi-user platform for querying enterprise data in plain language.

### BatteryBrainGPT · Battery engineering assistant · Toyota North America

I built retrieval and LLM orchestration that connected technical battery-engineering sources and APIs. It gave engineers one interface for research, diagnostics, and troubleshooting.

### VerizonGPT · Internal multi-model assistant · Verizon

I co-developed an internal assistant designed to give Verizon employees access to multiple AI models for everyday work. The OpenAI workflow used retrieval-augmented generation (RAG) to ground answers in source material. My Verizon work also included Python/FastAPI and Node.js APIs and React interfaces for AI-enabled applications.

## Technical focus

- **Agentic AI:** LangGraph, LangChain, multi-agent orchestration, supervisor and specialist agents, tool calling, structured outputs, context engineering, and conversation memory.
- **Evaluation and oversight:** LangSmith tracing, RAGAS, retrieval evaluation, and human review.
- **Retrieval and data:** RAG, OpenSearch, hybrid and vector search, metadata filtering, Databricks, PostgreSQL, and Text-to-SQL.
- **Application and platform engineering:** Python, FastAPI, Node.js, React, TypeScript, REST APIs, GraphQL, AWS, and Docker.
- **Independent learning:** Google ADK is a skill, not attributed to an employer project.

## Keeping this reference current

- Treat the latest approved résumé as the baseline for names, titles, and dates. Keep the site, PDF, and this reference aligned. The LinkedIn profile has its own editing and verification process.
- Distinguish individual contributions from team-level adoption and results. Publish only approved metrics and descriptions; do not add internal documentation, screenshots, credentials, or customer data.
- The live site is served by GitHub Pages. Preserve the custom domain, page navigation, portrait, and existing design when updating content. Update the linked résumé PDF alongside any changes to the career timeline.
- After publishing, check the live homepage, open each affected project detail, and test the résumé download.
