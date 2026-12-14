<!-- Use this repo (Krustytoe/Krustytoe) when you want to update your public GitHub profile bio, career impact summary, and featured projects list. -->
### Hi, I'm Tony 👋

**Solutions Architect | SRE Lead | AWS, Azure, FedRAMP High / DoD IL5**

**25+ years in IT**, the last 15+ running SRE and cloud teams on AWS (commercial + GovCloud), Azure, and Kubernetes, and making platforms reliable, observable, and boring in the best way. Now applying the same discipline to **enterprise GenAI**: guardrailed, private, cost-governed RAG platforms on Amazon Bedrock and Azure OpenAI.

- 🏛️ Today: Solutions Architect / Tech Lead at a federal IT services firm, leading cloud and SRE delivery for seven enterprise and government customers, with FedRAMP Moderate/High, DoD IL5/IL6, NIST 800-53, and CMMC in scope. I also lead an 8-person onshore/offshore cloud operations team for a Fortune 50 healthcare customer
- 🌎 Before that: 10 years as SRE Tech Lead in regulated financial services, running a 12-person global onshore/offshore SRE team on AWS and Azure
- 🔐 GenAI in regulated work: helped write the rules for LLM use on FedRAMP High / IL5 programs (Claude Code on Amazon Bedrock only, behind ADFS/PIV sign-in, US-only inference, no customer data)
- 🧠 Lately: building production-shaped GenAI platforms (RAG with guardrails, private networking, per-team token budgets, and eval suites that gate every change) on AWS and Azure
- 🤖 Also: agentic Claude Code workflows that tie together cloud, observability, and incident tooling. Every project repo below ships agent instructions (`AGENTS.md` / `CLAUDE.md`) kept in sync by CI, so Claude Code, Codex and Gemini CLI all work in them out of the box

#### Impact

- 🏦 **Led a 12-person global SRE team** in regulated banking (AWS + Azure): cut MTTR **~35%** and pages per on-call engineer **25–30%** with Datadog dashboards, Watchdog anomaly detection, forecast/outlier monitors, and alert correlation
- 🔁 Cut repeat incidents **~20%** by feeding Dynatrace Davis AI root cause analysis into ServiceNow problem management
- 📈 Met a **99.95% availability target** on customer-facing banking platforms, with HA/DR built in
- 🛡️ Brought **3 FedRAMP High / DoD IL5 environments** to ATO readiness on schedule, and continue to run their security controls
- 🚚 **50+ services** migrated or re-platformed across multi-account AWS and EKS, built on standardized, reusable Terraform modules
- 🧰 Built [claude-code-skills](https://github.com/Krustytoe/claude-code-skills), which my delivery team uses for Terraform plan risk scoring, incident triage, SLO burn-rate alerts, and GovCloud readiness checks. Nothing is applied without an engineer's approval

#### What I work on

| | |
|---|---|
| **AI / GenAI platforms** | Claude Code, Codex CLI, Gemini CLI (multi-agent repo setup with Ruler), Abacus AI, Cline, Amazon Bedrock (Guardrails, Knowledge Bases, S3 Vectors), Azure OpenAI (content filters, Prompt Shields), Azure AI Search (hybrid + semantic ranking), APIM AI gateway, RAG, promptfoo evals / red-teaming, OpenTelemetry GenAI metrics |
| **AIOps** | Datadog Watchdog, Dynatrace Davis AI, alert correlation, capacity forecasting |
| **Reliability & operations** | SLOs, SLIs, error budgets, incident response, capacity planning, HA/DR, cost optimization (FinOps) |
| **Cloud & platform** | AWS (incl. GovCloud: EC2, Lambda, VPC, IAM, S3, CloudFormation, Route 53), Azure, Windows infrastructure (IIS, AD, PowerShell remoting), SQL Server AG/WSFC, Linux |
| **Containers** | Kubernetes (EKS / AKS), Docker, Helm |
| **Infrastructure as Code** | Terraform, Ansible, PowerShell, Python, Bash |
| **Observability as Code** | Prometheus, Grafana / Alloy / Grafonnet, OpenTelemetry, Datadog, Dynatrace, AppDynamics, Splunk, CloudWatch, PagerDuty |
| **Delivery** | Azure DevOps, GitHub Actions, GitLab, Jenkins, Octopus Deploy, GitOps, blue/green deployments |
| **Network & security** | F5 BIG-IP (iControl REST), Fortinet security architecture, DoD SCCA |
| **Compliance & supply chain** | FedRAMP, DoD IL5/IL6, NIST 800-53, CMMC, CUI handling, SBOMs, vulnerability-remediation SLAs |

#### Certifications

- AWS Certified Cloud Practitioner (CLF-C02)
- CompTIA Security+
- DevOps Institute: Site Reliability Engineering Foundation (SRE-F)
- Microsoft Certified Solutions Expert (MCSE): Cloud Platform & Infrastructure (legacy)
- AWS Certified Solutions Architect – Associate (SAA-C03): *in progress*

#### Projects

| Repo | When to use | What's in it |
|---|---|---|
| [aws-genai-platform](https://github.com/Krustytoe/aws-genai-platform) | Deploy or update a private, guardrailed AI document-Q&A app on AWS (Bedrock) with per-team cost tracking | RAG platform on Amazon Bedrock: Terraform for guardrails (enforced by IAM deny), S3 Vectors knowledge base, private endpoints and invocation audit logging; FastAPI service with PII redaction, citations and per-team cost metrics; promptfoo evals in CI |
| [azure-genai-platform](https://github.com/Krustytoe/azure-genai-platform) | Deploy or update a private, keyless AI document-Q&A app on Azure (OpenAI + AI Search) with per-team quotas | Keyless RAG platform on Azure OpenAI + AI Search: Terraform for an APIM AI gateway with per-team token limits, Prompt Shields content filtering and private endpoints; same API and eval suite as the AWS build |
| [claude-code-skills](https://github.com/Krustytoe/claude-code-skills) | Build or share step-by-step AI assistant playbooks for Terraform reviews, alerts, incident triage, and GovCloud checks | Claude Code plugin: Terraform plan risk review, alert authoring, incident triage, GovCloud readiness. Skills also install into Codex CLI and Gemini CLI |
| [observability-as-code](https://github.com/Krustytoe/observability-as-code) | Define, unit-test, and deploy Prometheus alerts, Grafana dashboards, and runbooks from code instead of a UI | Prometheus rules with promtool unit tests, multi-burn-rate SLO alerts, Grafonnet dashboards, Terraform deploys |
| [terraform-aws-platform-modules](https://github.com/Krustytoe/terraform-aws-platform-modules) | Stand up foundational AWS infra (VPCs, passwordless GitHub OIDC roles, encrypted alerts) in commercial AWS or GovCloud | Partition-aware Terraform modules (VPC baseline, GitHub OIDC role, encrypted SNS alerting) with offline `terraform test` suites |
| [terraform-azure-platform-modules](https://github.com/Krustytoe/terraform-azure-platform-modules) | Stand up foundational Azure infra (VNets, passwordless GitHub OIDC identities, alert groups) in commercial Azure or Azure Gov | Partition-aware Azure Terraform modules (VNet baseline, GitHub OIDC role, Monitor action group) with offline `terraform test` suites |
| [kubernetes-platform-modules](https://github.com/Krustytoe/kubernetes-platform-modules) | Spin up security-hardened EKS (AWS) or AKS (Azure) Kubernetes clusters in commercial or government clouds | Terraform modules for EKS and AKS: private endpoints, IMDSv2, workload identity, KMS secrets encryption, Azure Policy add-on, optional customer-managed-key disk encryption, offline `terraform test` suites |
| [platform-workflows](https://github.com/Krustytoe/platform-workflows) | Give other repos shared GitHub Actions CI/CD for Terraform plan/apply, Trivy scans, and passwordless AWS/Azure auth | Reusable GitHub Actions workflows (Terraform plan/apply, Trivy scan) and composite actions (AWS + Azure OIDC auth, Terraform setup) |

#### How I like to build

- **Git is the source of truth.** ClickOps is just a crime with no witnesses.
- **validate → plan → approve → apply.** Never apply → pray → write the RCA.
- **Tests for alerts, not just code.** An alert that never fires isn't quiet. It's broken.
- **Evals for AI, not just demos.** "It worked in the demo" is not a metric.
- **Least privilege by default.** Nobody needs `*:*`. Not even me. *Especially* not me.
- **Automate the second time, not the fifth.** By the fifth time it's a personality trait.

#### Get in touch

💼 [LinkedIn](https://www.linkedin.com/in/tonyle214)
