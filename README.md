# Hi, I'm Kevin

I'm a Chicago-based product and data professional with 5+ years of experience across analytics engineering, analytics products, and workflow automation. I like turning messy business questions into tested data products and practical automation that people actually use.

**Open to:** Analytics Engineering · Data & Product Analytics · Applied AI · Data & AI Product roles

## Professional experience: Data & analytics engineering

At ConData Global, I worked at the intersection of data engineering, analytics, and product delivery, taking business needs from requirements and data modeling through implementation, validation, and ongoing support.

| Area | Representative experience |
|---|---|
| **Analytics engineering** | Built and automated data transformation workflows using SQL, Python, dbt, and Databricks; worked with SQL Server and Snowflake. |
| **Analytics products** | Owned 60+ Tableau dashboards and analytics products, including KPI definitions, metric reconciliation, access governance, and ongoing improvements. |
| **Data quality & reliability** | Used automated data quality tests, reconciliation, and exception-handling workflows to support accurate, reviewable business outputs. |
| **Modernization & delivery** | Migrated 10+ legacy analytics programs to Tableau and supported onboarding for 100+ clients, partnering with business and technical stakeholders. |

**Representative workflow:** Automated recurring claim preparation using Python, SQL, and dbt, with scheduled Databricks workflows, validation and reconciliation, and exception outputs for human review. This reduced manual preparation while preserving the business review step.

I bring the same engineering principles to AI systems: authoritative sources, clear data boundaries, reproducible workflows, and explicit validation.

## Featured projects: Personal AI Assistants

Three personalized AI assistants I designed and actively use in my own life. Each combines curated reference data, context engineering, structured workflows, and safeguards for handling uncertainty. I designed the workflows and data structures using existing AI platforms rather than building the underlying model or runtime.

| Assistant | What it does | Engineering focus | See it in action |
|---|---|---|---|
| **[Theo — Career agent](https://github.com/kevinterrier43-byte/theo-career-agent)** (Claude) | Discovers roles, tailors resumes, prepares applications, and supports networking | Modular orchestration, two-stage resume architecture, relationship-aware contact selection using warmth and relevance | [Illustrative end-to-end workflow](https://github.com/kevinterrier43-byte/theo-career-agent/blob/main/examples/v3-sample-run.md) |
| **[Curie — Personal tutor](https://github.com/kevinterrier43-byte/curie-ai-tutor)** (ChatGPT) | Designs curricula, hands-on labs, knowledge checks, and study resources | Adaptive instruction, evidence-based learning, knowledge synthesis | [Real Applied AI Engineering lesson](https://github.com/kevinterrier43-byte/curie-ai-tutor/blob/main/examples/real-lesson-applied-ai-engineering.md) |
| **[Serena — Personal stylist](https://github.com/kevinterrier43-byte/serena-ai-stylist)** (ChatGPT) | Makes context-grounded styling, shopping, and sizing recommendations | Preference modeling, fit uncertainty, data provenance | [Real fit-advice case study](https://github.com/kevinterrier43-byte/serena-ai-stylist/blob/main/examples/real-fit-advice.md) |

Each repository contains architecture diagrams, engineering decisions, illustrative or real examples, and reliability considerations.

## How I design AI systems

| Engineering principle | Application |
|---|---|
| **Context engineering** | Provide the relevant user preferences, instructions, and authoritative reference material for each task. |
| **Modularity & separation of concerns** | Separate workflows by responsibility; use structured inputs and outputs between stages where appropriate. |
| **Data architecture & governance** | Distinguish **Reference Data** (authoritative and read-only by default) from **Operational Data** (writable state and derived outputs where implemented). |
| **Data provenance** | Distinguish verified facts and user-confirmed preferences from unvalidated AI inferences or recommendations. |
| **Uncertainty handling** | Surface missing evidence and distinguish assumptions from confirmed information rather than inventing facts. |
| **Human-in-the-loop** | Define approval boundaries and preserve human control over consequential changes and external actions. |

These are workflow and instruction-level design decisions. Operational tracking and automated enforcement vary by assistant; the individual repositories explain what is implemented and what is planned.

### Human-centered AI design

My design philosophy is to make AI assistants feel like working with a knowledgeable human rather than operating a piece of software.

I gave Theo, Curie, and Serena distinct names to make interactions feel more natural and personal, provide a recognizable identity when using voice conversations, and begin shaping each assistant into a distinct product experience.

### From personal assistants to products

I'm actively dogfooding these assistants in everyday workflows to understand what works and where they fall short. My next steps are developing structured feedback mechanisms, output quality evaluations, and regression testing for instruction and workflow changes. I see a path toward configurable products that other users can personalize with their own preferences, relevant documents, and goals. Formal evaluation results are pending.

## Technical stack

- **Data & analytics engineering:** SQL (SQL Server, Snowflake, Databricks), Python (Pandas), dbt (models and tests), ETL/ELT, data modeling, data pipelines, data quality and reconciliation, Git/GitHub
- **Analytics & BI:** Tableau, Excel, KPI development, A/B testing, dashboard development, BI governance, OpenMetadata, Confluence
- **Applied AI:** agent workflow design, prompt and context engineering, LLM output validation, cross-model review, human-in-the-loop approval, tool and connector integration (Gmail, Google Drive, Sheets), browser agents
- **AI platforms:** Claude (Projects, Skills), ChatGPT (Projects, agent mode), Perplexity (Computer, Comet, Model Council), Copilot
- **Product & delivery:** requirements gathering, roadmapping, backlog prioritization, UAT, Agile/Scrum, Jira

## Currently building

**Pebble (iOS, early prototype):** my first native iPhone app, a small, character-driven self-development app I'm designing and building in my spare time with Swift and SwiftUI. The code is private while it's in early development, and I'm happy to walk through it in conversation.

## Background

M.S. Mechanical Engineering, Northwestern University · B.S. Engineering Mechanics, University of Illinois Urbana-Champaign

Languages: English and French (native), Mandarin Chinese (conversational)

**Connect:** [LinkedIn](https://www.linkedin.com/in/kevin-terrier)
