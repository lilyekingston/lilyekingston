### Hi there 👋
I'm interested in working in data + engineering. I love problem solving unprecedented challenges. Other fun things I like to do in my free time include knitting, drawing, sewing, and painting. I love creativity and the ability to blend the left and right side of my brain! 

I'm currently working on an side project for fun of an agent that watches data pipelines, figures out what went wrong when something breaks, and fixes it safely.

I'm a knitter, so the pipelines track the yarn world: yarn and pattern data from the **Ravelry API** alongside textile industry price indexes from the **Federal Reserve's FRED API**, loaded into **Postgres**.

**The goal:** when a pipeline fails or the data looks off (an API rate limit, a missing field, a late or revised government data release), an LLM agent investigates using read-only tools, diagnoses the root cause, and responds by choosing from a YAML-defined runbook of approved actions, with human approval required for anything risky. Every decision is logged.

**Built so far**
- Python API clients with retries, pagination, and typed errors
- Pydantic validation with quarantine for bad records
- Run logging, idempotent loads, and revision tracking for FRED data
- Data quality checks (row counts, schema drift, null rates, freshness, revisions) with pytest coverage
- Event-driven alerting: failed runs and failed checks become structured events with severity
- Chaos scenarios that inject 7 realistic failure types, all detected by the quality checks
An LLM agent (Claude, tool calling) that investigates events with read-only tools, submits a structured diagnosis, and acts only through a YAML runbook enforced by deterministic guardrails, with human approval for risky actions and a full audit log

**Coming next:** GitHub Issues integration, CI/CD, and an eval suite of injected failures.



📫 How to reach me:
  - www.linkedin.com/in/lily-kingston-08

<!--
**lilyekingston/lilyekingston** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->
