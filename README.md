<p align="center">
  <img src="assets/banner.svg" alt="Amine Kabouche, software architect: agentic AI development, .NET, AWS, Azure, Python. Open to part-time remote work." width="100%">
</p>

I design and ship cloud systems, and I help teams build faster with coding agents **without losing control of what ships**. 12+ years across web, mobile and cloud, mostly C#/.NET, Java and Python. Today I lead AI-assisted delivery for US clients at Slalom.

**Available for part-time remote freelance work**, up to 20 hours a week, with teams in Canada and the US. → [Contact me on LinkedIn](https://www.linkedin.com/in/amine24h)

## Right now

- **Building** [Sandyard](https://github.com/atlas-shipyard/sandyard), a safety launcher for autonomous coding agents
- **Delivering** event-driven microservices on AWS for a US automotive retailer
- **Studying** for the Google Cloud Generative AI Leader certification

## How I can help your team

| | |
| --- | --- |
| **Agentic development** | Set up Claude Code, Codex and GitHub Copilot with specs, review gates and safe sandboxes, so agents speed delivery up instead of adding risk. |
| **Event-driven systems on AWS** | APIs and event processors on Lambda, API Gateway, SNS and SQS, with CI/CD in Azure DevOps. |
| **GenAI features** | Azure OpenAI, RAG and MCP integrations, prompt design, Python/FastAPI back ends with React front ends. |
| **.NET and Azure architecture** | .NET 8 APIs, Azure Functions and Durable Functions, Service Bus, Terraform. |

## Featured project: Sandyard

[**atlas-shipyard/sandyard**](https://github.com/atlas-shipyard/sandyard) · Rust · Linux · Apache-2.0 · version 0.1 in development

Coding agents are most useful with permission prompts off, and that's exactly when they can read your keys, reach any server or push work nobody reviewed. Sandyard runs Claude Code, Codex or any CLI agent inside a closed workspace (a *yard*) with its own Git copy of the project:

- **Files:** the agent sees only its copy; your home folder and other projects stay hidden.
- **Network:** only the HTTPS servers you allow; every decision is logged outside the yard.
- **Limits:** memory, CPU, process and time limits per yard, so unattended runs stop cleanly.
- **Review:** you read the diff, security-sensitive files first, and land the commits yourself.

No virtual machine, no extra user account, and if a protection is missing it refuses to start.

### How I built it: the agentic workflow I bring to client teams

```mermaid
flowchart LR
  A[Spec and plan<br/>reviewed first] --> B[Coding agent<br/>writes on a branch]
  B --> C[Second model checks<br/>tests must fail with<br/>the protection off]
  C --> D[I review<br/>and merge]
  D -. next task .-> B
```

86 pull requests in the first three days, about 32,000 lines of Rust and 44,000 lines of tests. [Read the full write-up](sandyard.md)

## Recent work

*Client names kept private.*

- **US automotive retailer (2026 to now):** microservice, event-driven architecture on AWS. APIs and processors run on Lambda behind API Gateway; processors consume events from SNS and SQS, call APIs and publish new events for other processors. CI/CD in Azure DevOps, stories in Jira. I stepped in as technical lead, rolled out agentic workflows with GitHub Copilot and spec-driven development, and the team built a vehicle intelligence platform in about 10 weeks.
- **US law firm, GenAI assistant (ended Jan 2026):** Python/FastAPI and React features, and a rewrite of the assistant's system prompt for new business goals.
- **Cloud migration toolbox (2023 to 2024):** Saga pattern with Azure Durable Functions and AWS Lambda, messaging over Azure Service Bus, AWS SNS and Kafka, infrastructure in Terraform.

## Tech I use

| Area | Tools |
| --- | --- |
| AI and agents | Claude Code · OpenAI Codex · GitHub Copilot · Azure OpenAI · RAG · MCP |
| Languages | C# · Python · TypeScript · Java |
| Back end and front end | .NET 8 · ASP.NET Core · FastAPI · React · Angular |
| AWS | Lambda · API Gateway · SNS · SQS |
| Azure | Functions · Durable Functions · Service Bus · AI Foundry |
| Delivery | Azure DevOps · Terraform · Docker · Kubernetes · Jira |

## Certifications

AWS Certified AI Practitioner · AWS Certified Cloud Practitioner · GitHub Copilot · AI Enabled Engineer (Slalom internal) · Azure AI Fundamentals (AI-900) · Azure Fundamentals (AZ-900) · Google Cloud Generative AI Leader (in progress)

<sub>Expired: Azure Developer Associate (AZ-204), Sep 2024 to Sep 2026 · Azure AI Engineer Associate (AI-102), Feb 2025 to Feb 2026</sub>

---

<p align="center"><a href="https://www.linkedin.com/in/amine24h"><b>Let's talk on LinkedIn</b></a> · Montreal, Canada · remote only</p>
