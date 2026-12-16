<p align="center">
  <img src="assets/hero.svg" width="100%" alt="Amine Kabouche. Software Architect, Agentic AI. Cloud systems that ship. Coding agents that stay under control. .NET, AWS, Azure, Python. 12+ years. Montreal.">
</p>

### I design cloud systems, and I help teams ship faster with coding agents without losing control of what ships.

I'm **Amine Kabouche**, a software architect in Montreal with 12+ years across web, mobile and cloud, mostly in C#/.NET, Java and Python. At Slalom I lead AI-assisted delivery for US clients: I set the architecture, bring in agentic workflows the team can trust, and stay close to the code until it ships.

On my own time I build [Sandyard](https://github.com/atlas-shipyard/sandyard), an open-source safety launcher for autonomous coding agents.

<p align="center">
  <a href="https://www.linkedin.com/in/amine24h"><b>Connect on LinkedIn →</b></a>
</p>

<p align="center">
  <img src="assets/stats.svg" width="100%" alt="12+ years building web, mobile and cloud systems. About 10 weeks to build a vehicle intelligence platform. 86 pull requests in the first three days of Sandyard. 44,000 lines of tests behind 32,000 lines of Rust.">
</p>

<h2><img src="assets/h-help.svg" width="100%" alt="01 · How I can help"></h2>

| | |
| --- | --- |
| **Agentic development, done safely** | Claude Code, Codex and GitHub Copilot set up with clear specs, review gates and sandboxes, so agents speed delivery up instead of adding risk. I train the team, so the practice stays when I step back. |
| **Event-driven systems on AWS** | APIs and event processors on Lambda, API Gateway, SNS and SQS, with CI/CD in Azure DevOps. |
| **GenAI features** | Azure OpenAI, RAG and MCP integrations, prompt design, and Python/FastAPI back ends with React front ends. |
| **.NET and Azure architecture** | .NET 8 APIs, Azure Functions and Durable Functions, Service Bus, Terraform. |
| **Technical leadership** | Architecture decisions, code review, unblocking and mentoring developers. I have stepped into the lead role mid-project and kept delivery on track. |

<h2><img src="assets/h-sandyard.svg" width="100%" alt="02 · Proof: Sandyard"></h2>

[**atlas-shipyard/sandyard**](https://github.com/atlas-shipyard/sandyard) · Rust · Linux · Apache-2.0 · version 0.1, not released yet

Coding agents are most useful with permission prompts off, and that is exactly when they can read your keys, reach any server or push work nobody reviewed. Sandyard runs Claude Code, Codex or any CLI agent inside a closed workspace, a *yard*, with its own Git copy of the project. The walls sit outside the agent:

<p align="center">
  <img src="assets/yard.svg" width="100%" alt="How a yard is built, outside in: a systemd user service with memory, CPU, process and time limits; a supervisor; a private user and network namespace; bubblewrap with an empty root; nono with Landlock and seccomp; a starter; then the agent (Claude Code, Codex or any CLI) working in its own Git copy. A network filter lets only allowlisted HTTPS servers through and refuses plain HTTP and private addresses. SSH keys, the home folder and other repositories stay hidden from the agent.">
</p>

- **Files:** the agent sees only its copy. Your home folder and other projects stay hidden.
- **Network:** only the HTTPS servers you allow. Every decision is logged outside the yard.
- **Limits:** memory, CPU, process and time limits per yard, so unattended runs stop cleanly.
- **Review:** you read the diff, security-sensitive files first, and land the commits yourself.

No virtual machine, no extra user account, and if a protection is missing it refuses to start.

**How it was built is the part I bring to client teams.** Sandyard is written in Rust by coding agents under my direction. Agents work only on branches. A different model checks every change and proves each security test fails when its protection is switched off. Agents never merge: I review and I merge.

<p align="center">
  <img src="assets/pipeline.svg" width="100%" alt="The agentic workflow: 1. Spec, reviewed first. 2. Coding agent writes on a branch. 3. A second model checks every change. 4. Human review: I read the diff. 5. Merge: only I merge. Then the next task starts.">
</p>

The result in the first three days: 86 pull requests, about 32,000 lines of Rust and 44,000 lines of tests. **[Read the full write-up →](sandyard.md)**

<h2><img src="assets/h-work.svg" width="100%" alt="03 · Recent work"></h2>

*Client names kept private.*

<p align="center">
  <img src="assets/eventflow.svg" width="100%" alt="Event-driven microservices on AWS: requests enter through API Gateway to Lambda APIs, which publish events to an SNS topic. SQS queues feed Lambda processors, which call APIs and publish new events for other processors. CI/CD runs in Azure DevOps.">
</p>

- **US automotive retailer · 2026 to now.** Microservice, event-driven architecture on AWS. APIs and processors run on Lambda behind API Gateway; processors consume events from SNS and SQS, call APIs and publish new events for other processors. CI/CD in Azure DevOps, stories in Jira. I stepped in as technical lead, rolled out agentic workflows with GitHub Copilot and spec-driven development, and the team built a vehicle intelligence platform in about 10 weeks and exceeded its Q1 and Q2 commitments.
- **US law firm, GenAI assistant · ended Jan 2026.** Python/FastAPI and React features, and a rewrite of the assistant's system prompt for new business goals. Features delivered ahead of schedule, then a stable launch and a smooth handover to the client's own team.
- **Global relocation company.** Back-end API features in C# and .NET 8, front-end features in TypeScript and React.
- **Cloud migration toolbox · 2023 to 2024.** Saga pattern with Azure Durable Functions and AWS Lambda, messaging over Azure Service Bus, AWS SNS and Kafka, infrastructure in Terraform.

<h2><img src="assets/h-experience.svg" width="100%" alt="04 · Experience"></h2>

<p align="center">
  <img src="assets/timeline.svg" width="100%" alt="Career timeline: software engineer in Algiers from 2012; software development team lead at Algérienne des Eaux from 2017; senior developer at Mediq from 2022; lead developer at Levio from 2023; architect at Slalom from 2024 to now.">
</p>

- **Architect, Slalom** · Sep 2024 to now · AI-assisted delivery for US clients
- **Lead Developer, Levio** · 2023 to 2024 · cloud migration tooling on Azure and AWS
- **Senior Software Developer, Mediq** · 2022 to 2023 · healthcare mobile apps for Android and iOS in C#
- **Software Development Team Lead, Algérienne des Eaux** · 2017 to 2021 · led the team that built a new customer management system with Java, Spring Boot and Angular
- **Independent Team Lead** · 2020 to 2021 · designed and led two products with ASP.NET Core, CQRS and Angular
- **Software Engineer** · from 2012 · Android, Java and C# applications

Master's in software engineering (USTHB) · Arabic, French, English

<h2><img src="assets/h-stack.svg" width="100%" alt="05 · Stack"></h2>

<p align="center">
  <img src="assets/stack.svg" width="100%" alt="Tech stack. AI and agents: Claude Code, OpenAI Codex, GitHub Copilot, Azure OpenAI, RAG, MCP. Languages: C#, Python, TypeScript, Java. Back and front end: .NET 8, ASP.NET Core, FastAPI, React, Angular. AWS: Lambda, API Gateway, SNS, SQS. Azure: Functions, Durable Functions, Service Bus, AI Foundry. Delivery: Azure DevOps, Terraform, Docker, Kubernetes, Jira.">
</p>

<details>
<summary>Stack as text</summary>
<br>

| Area | Tools |
| --- | --- |
| AI and agents | Claude Code · OpenAI Codex · GitHub Copilot · Azure OpenAI · RAG · MCP |
| Languages | C# · Python · TypeScript · Java |
| Back end and front end | .NET 8 · ASP.NET Core · FastAPI · React · Angular |
| AWS | Lambda · API Gateway · SNS · SQS |
| Azure | Functions · Durable Functions · Service Bus · AI Foundry |
| Delivery | Azure DevOps · Terraform · Docker · Kubernetes · Jira |

</details>

<h2><img src="assets/h-certs.svg" width="100%" alt="06 · Certifications"></h2>

<p align="center">
  <img src="assets/certs.svg" width="100%" alt="Certifications: AWS Certified AI Practitioner (valid to Oct 2028), AWS Certified Cloud Practitioner (valid to Jan 2029), GitHub Copilot (valid to Sep 2027), AI Enabled Engineer (Slalom internal), Azure AI Fundamentals (AI-900), Azure Fundamentals (AZ-900), Google Cloud Generative AI Leader (in progress).">
</p>

<details>
<summary>Certifications as text</summary>
<br>

- AWS Certified AI Practitioner · valid to Oct 2028
- AWS Certified Cloud Practitioner · valid to Jan 2029
- GitHub Copilot · valid to Sep 2027
- AI Enabled Engineer · Slalom internal
- Azure AI Fundamentals (AI-900)
- Azure Fundamentals (AZ-900)
- Google Cloud Generative AI Leader · in progress

</details>

<sub>Expired: Azure Developer Associate (AZ-204), Sep 2024 to Sep 2026 · Azure AI Engineer Associate (AI-102), Feb 2025 to Feb 2026</sub>

<br>

<p align="center">
  <a href="https://www.linkedin.com/in/amine24h"><img src="assets/cta.svg" width="100%" alt="Let's build something. Connect on LinkedIn: linkedin.com/in/amine24h"></a>
</p>

<p align="center">
  <b>Amine Kabouche</b> · Software Architect · Montreal, Canada · <a href="https://www.linkedin.com/in/amine24h">LinkedIn</a>
</p>
