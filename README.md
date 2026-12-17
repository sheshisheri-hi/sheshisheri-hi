# Hi, I'm Sheshi Sheri 👋

[![GitHub](https://img.shields.io/badge/GitHub-sheshisheri--hi-181717?style=flat-square&logo=github)](https://github.com/sheshisheri-hi)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Sheshi%20Sheri-0A66C2?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/sheshi-sheri-86406615)
[![Azure](https://img.shields.io/badge/Microsoft%20Azure-Solutions%20Architect-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)](https://learn.microsoft.com/en-us/certifications/)
[![Location](https://img.shields.io/badge/Location-Waltham%20%2F%20Bedford%2C%20MA-6c63ff?style=flat-square)](https://github.com/sheshisheri-hi)
[![Site](https://img.shields.io/badge/Site-sheshisheri--hi.github.io-2ea44f?style=flat-square)](https://sheshisheri-hi.github.io/)

**Architecture Director / Cloud & AI Architect** · 20+ years across engineering and architecture.

I design cloud and AI architectures that deliver business value and hold up in production—across cloud platforms, application modernization, security, and operability. I help teams choose the simplest architecture that fits the problem, using AI where it adds real value, and carry it from the first pilot through production.

---

## About

I design application and platform architectures that hold up in production. My work covers application modernization, cloud hosting, DevOps, AI agents and AI apps, purpose-built databases, and cloud security. I'm a **purpose-built database expert**: I match relational, document, key-value, graph, and analytics stores to the workload, instead of forcing every workload into one store.

I'm a hands-on, polyglot technologist who connects stack, platform, and systems. Security, operability, and cost are design inputs for me, not checks at the end. Based in the **Waltham / Bedford, Massachusetts** area.

---

## How I approach architecture

1. **Business case & fit.** I ask who the users are, what the current process costs, what constraints apply, and how success will be measured. Then I choose the simplest architecture that fits, whether that's a rule, a workflow, search, or AI.
2. **Recorded options & trade-offs.** Build vs. buy, managed vs. custom, agentic vs. deterministic: I write down the trade-offs, why one option won, and which risks remain.
3. **Governance & security by design.** Identity, least privilege, permission-aware data access, protection of sensitive data, prompt-injection defenses, human escalation paths, and audit trails.
4. **Evaluation & phased rollout.** Quality, relevance, latency, safety, reliability, and cost per successful interaction, each with a threshold agreed up front. Then a controlled pilot with clear exit criteria, and an operating model that covers day-two operations and cost (TCO).

---

## Focus

- **Cloud adoption & modernization** — application and platform architecture, re-platforming legacy systems without rewrites for their own sake, and cloud hosting that teams can operate
- **AI agents & AI apps** — deciding where AI adds value, and designing governed agent, RAG, and evaluation patterns with human oversight
- **Purpose-built databases & data architecture** — matching data stores, search, and retrieval to workload and access needs
- **Security & compliance readiness** — threat-aware design, secure SDLC, cloud security posture, and software supply-chain and regulatory readiness
- **Architecture governance & delivery** — decision records, platform standards, and DevOps practices that carry a design from pilot to production

---

## Technical foundation

Tools matter, but they come after the decision. This is the working set behind the choices above.

| Area | What I work with |
|------|------------------|
| Cloud & platforms | Microsoft Azure, AWS, Kubernetes, microservices, APIs, infrastructure as code |
| Data | Purpose-built databases, relational and NoSQL stores, search and retrieval for AI workloads |
| Languages | Python, .NET / C#, JavaScript/TypeScript, and more as needed |
| AI & agents | LLM/RAG applications, agent workflows, MCP integrations, AI evaluation and testing |
| Practices | Architecture reviews and ADRs, threat-aware design, CI/CD, observability, cost awareness |

---

## Certifications & continuous learning

- **Microsoft Certified: Azure Solutions Architect Expert** — cloud design and delivery at scale
- **Microsoft Certified: Azure Security Engineer Associate** — cloud security posture, identity, and protection of workloads and data
- **Microsoft Certified: Azure Developer Associate** — cloud-native application engineering on Azure
- **Additional credentials:** Apache Druid Ingestion & Data Modeling · Certified Scrum Product Owner (CSPO) · INS 21 (Property & Liability Insurance Principles) · INS 22 (Personal Insurance)
- Certifications are a baseline; I keep current on practice rather than treating badges as the whole story.

---

## Experience highlights

High-level only. Details and timeline live on [LinkedIn](https://www.linkedin.com/in/sheshi-sheri-86406615).

| Role | Focus |
|------|--------|
| **Architecture Director / Cloud Application Architect** — Aspen Technology | Leading architecture and engineering for cloud application platforms |
| **Senior Solutions Architect** — Genworth Financial / CareScout | Solutions architecture and technology leadership |
| **Technology Lead / Technology Architect** — Infosys | Enterprise architecture and delivery |
| **Senior Software Engineer** — Lionbridge | Earlier software engineering and engineering leadership |

---

## Portfolio architecture case studies & reference implementations

The repositories below are **personal portfolio and reference work**. They are separate from my employment experience. Each one explores an architectural problem and the design or governance decision behind it.

Featured portfolio case studies:

| Repo | Architectural problem it explores |
|------|-----------------------------------|
| [AgenticConductor](https://github.com/sheshisheri-hi/AgenticConductor) | **Governed multi-agent workflows.** A YAML-driven orchestration kernel where a filter drops noise before any LLM call, stages can proceed, block, or escalate, plan mode stops before any change is made, and every decision goes to an append-only audit trail. Proof of concept. |
| [ai-system-testing-showcase](https://github.com/sheshisheri-hi/ai-system-testing-showcase) | **Evaluating an AI system before trusting it.** A quality pipeline for an HR Policy Copilot (RAG) that starts with deterministic, offline checks and adds schema validation, security red-teaming, semantic evaluation, guardrails, drift, performance, and cost gates. Includes ADRs. |
| [practical-ai-search-data-architecture](https://github.com/sheshisheri-hi/practical-ai-search-data-architecture) | **Choosing AI-ready search and data stores.** A book draft that compares options, includes "when not to use a vector database," and gives decision playbooks by organization size. |
| [mcp-ui-app-showcase](https://github.com/sheshisheri-hi/mcp-ui-app-showcase) | **Where the user interface should live in AI apps.** An MCP Apps reference implementation with multi-server orchestration, plus guidance on choosing between in-chat UI, headless tools, and a full web application. |
| [token-optimizer](https://github.com/sheshisheri-hi/token-optimizer) | **Controlling the cost of AI coding agents.** A toolkit (Copilot Slim) that trims verbose tool output and always-on context before it reaches the model in Cursor and GitHub Copilot. |
| [agent-harbor](https://github.com/sheshisheri-hi/agent-harbor) | **Identity and control for agents that take actions.** An educational security control plane with identity, namespaces, an RBAC gateway, audit trails, and a kill switch, shown on a fictional insurance-claims workflow. |

### Other public reference implementations

| Repo | Architectural problem it explores |
|------|-----------------------------------|
| [jev-vs-llm-stock-policy](https://github.com/sheshisheri-hi/jev-vs-llm-stock-policy) | **Model judgment vs. deterministic rules.** Compares free-form LLM answers with typed decisions on the same order-policy tickets, while hard rules in code keep the final say. |
| [evar-admit](https://github.com/sheshisheri-hi/evar-admit) | **Admitting only conclusions the evidence supports.** A reference implementation of an evidence-validated admission gate for reasoning over long documents. |
| [mcp-meta-gate-showcase](https://github.com/sheshisheri-hi/mcp-meta-gate-showcase) | **Audit is not authorization.** An MCP server gate that separates audit context from proof of an approved channel, and returns structured denials. |
| [mcp-call-attestation-lite](https://github.com/sheshisheri-hi/mcp-call-attestation-lite) | **Proving which tool call actually ran.** Pins the tool menu, attests each call, and keeps a hash-linked audit trail for MCP tool calls. |
| [mcp-atsa-admission](https://github.com/sheshisheri-hi/mcp-atsa-admission) | **Deciding which tool servers an agent may trust.** Verifies a signed clearance before an MCP server is admitted, separately from per-tool authorization. |
| [mcp-discovery-sanitizer](https://github.com/sheshisheri-hi/mcp-discovery-sanitizer) | **Not trusting discovery data by default.** Filters poisoned or oversized MCP discovery responses before agents treat them as instructions. |
| [conductor-sample-app](https://github.com/sheshisheri-hi/conductor-sample-app) | **A controlled test target for agent-driven remediation.** A sample app with intentional security and code-quality findings, used to test how Conductor agents analyze issues, plan fixes, and open PRs. Not for production use. |

More on my profile: [github.com/sheshisheri-hi](https://github.com/sheshisheri-hi) · personal site: [sheshisheri-hi.github.io](https://sheshisheri-hi.github.io/)

---

## Writing & contributions

- **[Hello Insurance](https://helloinsurance.substack.com)** — Co-authored insurance domain and core systems guides with a former colleague, including [Insurance Systems](https://github.com/hello-insurance/blog-dev/blob/main/src/content/blog/insurance-systems.md) and [Insurance 101](https://github.com/hello-insurance/blog-dev/blob/main/src/content/blog/insurance-101.md) (covering Underwriting, Policy Admin, Claims, Producer, and Actuarial systems).

---

## Connect

- **LinkedIn:** [linkedin.com/in/sheshi-sheri-86406615](https://www.linkedin.com/in/sheshi-sheri-86406615)
- **GitHub:** [github.com/sheshisheri-hi](https://github.com/sheshisheri-hi)
- **Site:** [sheshisheri-hi.github.io](https://sheshisheri-hi.github.io/)

Happy to talk about cloud and AI architecture decisions, when AI is and isn't the right answer, governance, security, and getting from pilot to production.

---

<sub>Architect for cloud and AI · decisions and trade-offs · secure, operable, production-ready</sub>
