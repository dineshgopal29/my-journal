---
slug: aws-reinvent-2026-trusted-agents
title: "AWS re:Invent 2026: From Tokens to Trusted Agents"
image: /img/social/aws-reinvent-2026-trusted-agents.png
date: 2026-12-01
post_type: field-notes
authors:
  - dgopal
tags: [AWS Bedrock, AI Agents, AI Governance, Agentic Workflows, Generative AI]
description: "Field notes from the AWS re:Invent 2026 keynotes: why agent success now depends on context, identity, policy and observability, not token speed alone."
---

# AWS re:Invent 2026: From Tokens to Trusted Agents

**TL;DR**

- This is what I saw and photographed at the AWS re:Invent 2026 keynotes in Las Vegas, written for engineering leaders building agents.
- Biggest shift: the unit of value moved from tokens per second to **a task completed reliably, inside clear boundaries, at a cost you can sustain**.
- Four lessons: measure completed tasks, treat context as part of the product, keep identity and guardrails outside the prompt, and optimize the whole workflow.

I came to re:Invent expecting a model race. What I saw on stage was a stack: data and context, identity, policy, compute and ongoing observation, with the model as one part of it. That is a more useful lens than ranking models in isolation, and several of the announcements map directly onto problems I have been solving for my org and others: token budgeting, observability and governance.

<!-- truncate -->

## Context

I attended the keynotes and photographed the slides that mattered to my work. Everything below comes from what I saw in those photos, cross-checked against AWS's announcements. Where a slide carried a price, a speed or a benchmark, I report it as **AWS-presented**, not as something I measured. Several announcements were labelled preview or gated preview on stage, so check current AWS documentation before you plan around any of them.

![The AWS re:Invent 2026 stage wall with the aws and re:Invent logos](/img/posts/aws-reinvent-2026-trusted-agents/reinvent-stage.jpg)
*(Figure 1: The keynote stage at AWS re:Invent 2026, Las Vegas)*

## Lesson 1: Measure the completed task, not the token

AWS presented **Amazon Ergo** as an open-weight model for software engineering and agentic workflows. AWS's announcement describes it as now generally available on Amazon Bedrock, with customizable weights on Hugging Face and optimization for vLLM and SGLang. AWS cites public agentic benchmarks including DeepSWE, AutomationBench-AA and Terminal-Bench Science 0.1. The headline slide showed more than 400 output tokens per second and pricing of $1 per million input tokens and $3 per million output tokens.

![Amazon Ergo slide showing more than 400 output tokens per second, $1 per million input tokens and $3 per million output tokens](/img/posts/aws-reinvent-2026-trusted-agents/ergo-speed-pricing.jpg)
*(Figure 2: Amazon Ergo speed and pricing, as presented by AWS)*

The slide I found more interesting measured the whole task instead of the token. It compared time per task and cost per task on AI SWE (FMR-Bench), where lower is better:

| Model | Time per task (minutes) | Cost per task (USD) |
|---|---|---|
| Amazon Ergo | 14.3 | 1.41 |
| GPT-6 Astra | 20.1 | 5.28 |
| Kimi K3.1 Pro | 21.7 | 1.58 |
| GLM 5.3 | 47.7 | 5.73 |
| Opus 5.5 | 49.9 | 14.12 |

![AWS slide comparing time per task and cost per task for Ergo, GPT-6 Astra, Kimi K3.1 Pro, GLM 5.3 and Opus 5.5](/img/posts/aws-reinvent-2026-trusted-agents/ergo-time-cost-comparison.jpg)
*(Figure 3: Time and cost per task on AI SWE (FMR-Bench), as presented by AWS)*

These are AWS's numbers, from a comparison AWS chose, so treat them as a reference point and not a verdict. They do show the right unit of measure, though: how long a task takes and what it costs end to end. The question for your deployment is whether the model finishes *your* task accurately, quickly and economically. Token speed and benchmark scores are not substitutes for measuring task time, success rate and total cost on representative work.

The DoorDash example made the point concrete. The slide showed order data (items, weight and size, merchant readiness) and real-time signals (weather, traffic, time, historical trends) feeding a decision engine that evaluates delivery options: Dot, Air, Partner AV or Dasher. It cited **5.5 million scenarios built from real driving logs** and a weekly release rhythm. The value was not a faster model call. It was the decision system around the call, and the simulation that lets the team test it before trusting it.

![DoorDash slide: order data and real-time data feed ingest, a decision engine, option evaluation and dispatch to Dot, Air, Partner AV or Dasher](/img/posts/aws-reinvent-2026-trusted-agents/doordash-decision-engine.jpg)
*(Figure 4: DoorDash's delivery decision pipeline)*

## Lesson 2: Treat context as part of the product

An agent can only make a sound decision about data it understands. **AWS Context** was presented as shared business knowledge for agents at scale: a governed knowledge graph that maps relationships across data and exposes business rules and domain knowledge at runtime. The slide listed sources such as Amazon SageMaker AI, Amazon MSK, Amazon Kinesis Data Streams, AWS Glue Streaming Schema Registry, Amazon Data Firehose, Snowflake and Databricks, and named ontologies, a feedback loop and a context agent. It was marked available in preview.

![AWS Context slide: shared business knowledge for agents at scale, with data sources, third-party catalogs, ontologies, feedback loop and context agent, marked available in preview](/img/posts/aws-reinvent-2026-trusted-agents/aws-context.jpg)
*(Figure 5: AWS Context, available in preview)*

Another slide summarized the data foundation for agents in four steps: simplified querying, speed, efficiency and data understanding. I find that a useful checklist. A connected data source does not give an agent the definitions, joins or rules it needs to use the data correctly.

![Slide titled Build the ideal data foundation for agents in four easy steps, with simplified querying, speed, efficiency and data understanding checked off](/img/posts/aws-reinvent-2026-trusted-agents/data-foundation-checklist.jpg)
*(Figure 6: The four-step data foundation checklist)*

I also want to call out **DuckDB**, an in-process SQL engine that the keynote showed on a PyPI monthly-downloads chart alongside Spark. [AWS's preview announcement of Athena powered by DuckDB](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-athena-now-powered-by-duckdb/) makes the agent use case explicit: agents run many exploratory queries, so you can prototype SQL locally and scale it on Athena. AWS reports up to 2x faster queries and up to 50% lower cost on large datasets versus Athena version 3; actual results depend on the workload. That makes it a fast analytical layer for agents, not a replacement for governed source systems or the business context they need.

The practical lesson for my own work: data definitions, trusted join paths, permissions and usage rules are not cleanup to postpone until after the agent is built. They are the agent's operating environment, and an advantage when curated once and reused across workflows.

## Lesson 3: Keep identity and guardrails outside the prompt

The governance announcements addressed several distinct parts of trust:

- **Amazon Bedrock Gateway** (gated preview): govern AI requests centrally. Tie every request to a user or application identity, control model access across multiple accounts and enforce spend budgets.
- **AWS IAM for agents** (preview): give each workload, including agents and sub-agents, its own verifiable identity and credentials that work across AWS and multicloud environments, so requests trace back to a specific agent.
- **AWS Greenlight** (preview): an automated-reasoning service that checks actions against approved policies using deterministic logic outside the model. The "trust in depth" sequence on stage was the part I wrote down twice: **Scope** (before it runs), **Know** (at development), **Bound** (while it runs), **Observe** (after each run), with rules improved over time.
- **AWS Continuum for agents** (gated preview): visibility across deployed agents, with example types such as a fraud agent, a research agent and a coding agent. AWS's announcement says it is designed to inventory agents across AWS, Azure and Google Cloud, including ones never formally registered.

Two related pieces surfaced alongside these. **AWS Assurance** continuously collects evidence and maps it to regulatory and custom frameworks, including for agents built with AgentCore, which is the audit trail an agent program needs. **[Strands Box](https://aws.amazon.com/blogs/opensource/introducing-strands-box-ai-agent-sandboxes-powered-by-dogwood/)**, an open-source sandbox for agents that launched in developer preview in October, is one of the places Greenlight deploys policies to.

The common thread is that a prompt is not an access-control system. Identity, policy enforcement, auditability and cost controls have to be designed into the platform. The goal is not to approve every step by hand. It is to make the permitted space explicit and enforceable.

![Amazon Bedrock Gateway slide: tie every request to an identity, control model access across accounts, manage spend with an enforceable budget; gated preview](/img/posts/aws-reinvent-2026-trusted-agents/bedrock-gateway.jpg)
*(Figure 7: Amazon Bedrock Gateway, gated preview)*

![AWS IAM for agents slide: each workload, including AI agents and sub-agents, gets its own verifiable identity; available in preview](/img/posts/aws-reinvent-2026-trusted-agents/iam-for-agents.jpg)
*(Figure 8: AWS IAM for agents, available in preview)*

![Trust in depth slide with four layers: Scope before it runs, Know at development, Bound while it runs, Observe after each run](/img/posts/aws-reinvent-2026-trusted-agents/greenlight-trust-in-depth.jpg)
*(Figure 9: The trust-in-depth sequence presented with AWS Greenlight)*

Sam Altman also appeared on stage to introduce GPT Cyber models in Amazon Bedrock. I did not capture a slide for that segment, so check AWS's and OpenAI's own announcements for the details.

## Lesson 4: Optimize the whole workflow, not one chip

One slide said it plainly: **agentic workflows are CPU-heavy**. The diagram runs from agent orchestration to reasoning (plan the next step), code execution, evaluating the result, and finally response and memory store. Only one of those boxes is model inference.

The keynote connected Amazon Ergo (model), the Neuron software and inference stack, and Trainium3 hardware, with captions like "inference optimized for Trainium3". It also stressed that AI workloads need CPUs, memory, storage and networking, not only accelerators. Faster inference helps, but it does not remove the time spent running tests, querying data or executing tools. Another slide marked Amazon Bedrock as "private and secure by design"; my handwritten note beside it says *zero operator access*.

![Diagram titled Agentic workflows are CPU-heavy: user request, agent orchestration, reasoning, code execution, evaluate result, response and memory store, with CPU markers](/img/posts/aws-reinvent-2026-trusted-agents/agentic-workflows-cpu-heavy.jpg)
*(Figure 10: "Agentic workflows are CPU-heavy")*

## What these announcements are not

- **Not independent results.** The speed, price and benchmark figures were presented by AWS. I did not run Ergo.
- **Not all generally available.** Context, IAM for agents, Bedrock Gateway, Greenlight and Continuum were labelled preview or gated preview on the slides I captured, and details can change.
- **Not a complete record.** I photographed slides, not a transcript. Where my photo was illegible, such as the PyPI chart values, I say so rather than guess.

## What I'm taking back to the team

- Evaluate agents on task success, end-to-end time and total cost, not tokens per second alone.
- Treat domain context and data permissions as first-class parts of the design.
- Give each agent a clear identity and least-privilege access, and put deterministic checks around consequential actions.
- Observe the whole workflow: tool use, compute, data access and spend.

---

## Wrapping Up

The shift I saw is not simply toward smarter models. It is toward systems that give agents enough context to act, enough authority to make progress, and enough control for teams to trust the outcome. The model matters, but production-ready agents are built from the model, data, compute, identity and controls working together.

**Key takeaways**
- Judge an agent by completed tasks, end-to-end time and total cost on your own workload.
- Context, identity and policy are architecture, not afterthoughts, and none of them belongs inside the prompt.
- Optimize the whole path from request to verified result, because inference is only one step of it.

**Discuss:** Which of these controls would you put in place first on an agent you already run? I'd like to hear how others are handling identity and spend budgets.

**Related reading:**
- [Context Engineering: The Missing Layer in Agentic Applications](./2026-03-12-context-engineering.md)
- [Getting Started with Building AI Agents](./2026-01-19-getting-started-with-agents.md)
- [Securing RAG & Agentic Chatbots with OWASP LLM Top 10](./2025-08-19-building-secure-responsible-ai-apps.md)

---

## References and Further Reading

- [AWS builds for more ambitious agents](https://aws.amazon.com/blogs/aws/aws-builds-for-more-ambitious-agents/)
- [Context intelligence for your data and AI agents at scale](https://aws.amazon.com/blogs/machine-learning/context-intelligence-for-your-data-and-ai-agents-at-scale)
- [AWS IAM agent workload identity announcement](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-iam-agent-workload-identity/)
- [AWS Greenlight preview announcement](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-greenlight-preview/)
- [AWS Continuum for agents gated preview announcement](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-continuum-for-agents-gated-preview/)
- [Amazon Athena powered by DuckDB, now available in preview](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-athena-now-powered-by-duckdb/)
- [Introducing Strands Box: AI agent sandboxes powered by Dogwood](https://aws.amazon.com/blogs/opensource/introducing-strands-box-ai-agent-sandboxes-powered-by-dogwood/)
