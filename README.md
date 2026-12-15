## Hi, I'm Shubham 👋

**Data engineer who builds AI agents on top of well-modeled, governed data.**

### Summary

I've spent ~15 years turning messy operational data into datasets people trust: first as a BI tech lead, now as a Senior Data Engineer at AWS. Lately that means putting AI agents on top of that data. I care about the unglamorous parts that make AI work in production: semantic definitions, guardrails, evaluation, and knowing when an agent should hand off to a human.

- 🤖 Built a multi-agent anomaly investigation platform (supervisor + task agents, RAG over SOPs, guarded SQL, self-verification) that cut time-to-root-cause from **1–2 hours to 10–15 minutes**
- 🧊 Migrated **200+ tables (~30–40 TB)** from Apache Hudi to managed Iceberg, and cleaned **9 PB → 200 TB** of storage, saving ~**$30K/month**
- 📈 Built clickstream and product telemetry pipelines whose funnel analysis drove a product redesign
- 🎓 Working toward the Claude Certified Architect (Foundations) certification

### Featured projects

Every project runs locally in minutes with no cloud account, ships with tests and CI, and treats evaluation as part of the product.

| Project | What it shows | Stack |
|---|---|---|
| ⭐ [agentic-anomaly-investigator](https://github.com/shubham87in/agentic-anomaly-investigator) | Multi-agent root-cause analysis: LLMs propose, code verifies every number twice, eval-gated publishing | Python · Claude · Snowflake |
| [governed-text2sql-mcp](https://github.com/shubham87in/governed-text2sql-mcp) | MCP server that gives AI agents governed access to dbt metrics: semantic-first, PII-aware SQL guard, execution-accuracy evals | MCP · dbt · Python |
| [sql-agent-redteam](https://github.com/shubham87in/sql-agent-redteam) | 25 OWASP-mapped attacks plus a mutation fuzzer against a SQL agent, and an ablation of 6 defense layers: 100% → 0% attack success, no legitimate question blocked | Python · LLM security |
| [dbt-pr-review-agent](https://github.com/shubham87in/dbt-pr-review-agent) | GitHub Action that diffs dbt manifests, finds breaking changes and blast radius, and posts a review, plus a Claude Code skills pack | dbt · GitHub Actions · Claude Code |
| [self-healing-dbt-agent](https://github.com/shubham87in/self-healing-dbt-agent) | Diagnoses failing dbt builds, proposes a minimal fix, verifies it in a sandbox, opens a draft PR, or escalates business decisions | dbt · agents · human-in-the-loop |
| [llm-usage-cost-analytics](https://github.com/shubham87in/llm-usage-cost-analytics) | AI unit economics in dbt: effective-dated token pricing, Cortex `AI_CLASSIFY` run once per prompt, margin-at-risk customers | dbt · Snowflake Cortex · DuckDB |
| [realtime-clickstream-snowflake](https://github.com/shubham87in/realtime-clickstream-snowflake) | Dedupe, event-time sessionization, an ordered funnel, and navigation-friction detection on dynamic tables | Snowflake · dbt · Snowpipe |
| [genie-agents-as-code](https://github.com/shubham87in/genie-agents-as-code) | Databricks Genie Agents generated from dbt docs, deployed from CI, and blocked when benchmark accuracy drops | Databricks · Genie · dbt |

### Guardrails & evals

Every project puts deterministic checks after each model step and gates releases on evals. The write-up, with what each layer catches and what failed along the way: **[Guardrails and evals across the portfolio](https://github.com/shubham87in/agentic-anomaly-investigator/blob/main/docs/guardrails-and-evals.md)**.

| Layer | Where |
|---|---|
| Input screening: prompt injection (direct and via retrieved runbooks), topic, encoding | [agentic-anomaly-investigator](https://github.com/shubham87in/agentic-anomaly-investigator) |
| Parser-based SQL guard, PII policy, cost rules | [governed-text2sql-mcp](https://github.com/shubham87in/governed-text2sql-mcp) · [sql-agent-redteam](https://github.com/shubham87in/sql-agent-redteam) |
| Ambiguity: ask instead of guessing | [governed-text2sql-mcp](https://github.com/shubham87in/governed-text2sql-mcp) |
| Edits that make a test green by hiding data | [self-healing-dbt-agent](https://github.com/shubham87in/self-healing-dbt-agent) |
| Output: groundedness, PII redaction, faithful narratives | [agentic-anomaly-investigator](https://github.com/shubham87in/agentic-anomaly-investigator) · [dbt-pr-review-agent](https://github.com/shubham87in/dbt-pr-review-agent) |
| Evals: golden sets, regression gates, calibrated judge, attack fuzzing, paraphrase robustness | all of the above · [genie-agents-as-code](https://github.com/shubham87in/genie-agents-as-code) |
| Guardrail and eval metrics next to AI cost | [llm-usage-cost-analytics](https://github.com/shubham87in/llm-usage-cost-analytics) |

How the repos fit together: each one is the piece of a data-to-agent stack it is named for, and each runs on its own.

```mermaid
flowchart TB
    subgraph L1["1 · Governed data (dbt)"]
        direction LR
        CS[realtime-clickstream-snowflake<br/>events → sessions → funnel]
        COST[llm-usage-cost-analytics<br/>AI cost next to guardrail and eval metrics]
    end
    subgraph L2["2 · Governed access for agents"]
        direction LR
        MCP[governed-text2sql-mcp<br/>semantic layer · SQL guard · clarify]
        GEN[genie-agents-as-code<br/>Genie from dbt docs · benchmarks]
    end
    subgraph L3["3 · Agents with guardrails and eval gates"]
        direction LR
        AAI[agentic-anomaly-investigator<br/>explains metric moves]
        SH[self-healing-dbt-agent<br/>fixes failing dbt builds]
        PR[dbt-pr-review-agent<br/>reviews dbt PRs]
    end
    RT[sql-agent-redteam<br/>attacks the SQL-guard pattern]
    L1 -.-> L2 -.-> L3
    RT -.-> L2
```

The arrows show roles, not live integrations: each repo ships its own synthetic data. Routing the investigator's queries through the MCP server is next on the roadmap.

### Toolbox

- **AI & agents:** Claude · Amazon Bedrock & AgentCore · LangGraph · MCP · RAG · evals & guardrails
- **Data:** dbt · Snowflake · Databricks · Spark · Apache Iceberg & Hudi · Redshift · Athena · Airflow · Kafka
- **Engineering:** Python · SQL · AWS (CDK, Lambda, Glue, S3) · GitHub Actions

### How I build

- Models propose, code verifies. Numbers shown to people are computed and checked by code.
- Governance belongs in the data layer (dbt contracts, access, PII metadata), not in a prompt.
- If it isn't evaluated, it isn't done. Every AI component here ships with a golden set and a CI gate.

📍 Seattle area
