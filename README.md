# Nicholas Klos

**Forward Deployed Engineer · Applied AI.** I embed with operating teams and ship AI agents, evals, and data products that hold up in production, mostly on Palantir Foundry, Python, and TypeScript.

I started as a data engineer, as an intern on PwC's AI Operations team building pipelines in Foundry. In Foundry everyone starts as a data engineer, because every ontology, app, and model sits on the pipelines underneath it. That's where I fell for the work and saw how much good data makes possible. It's still the foundation of everything I build with AI.

### Currently working on - Open source

- **[QueryPilot](https://github.com/nickklos10/QueryPilot)**: safe, measurable SQL for AI agents. It gives agents read-only, policy-checked SQL tools over MCP, OpenAI, and Anthropic. An execution-truth eval harness backs it, and a CI gate runs real models against Postgres and Trino on every change. `pip install querypilot`
- **[Strategy Lab](https://github.com/nickklos10/strategy-lab)**: backtests, walk-forward validates, and paper trades stock and crypto strategies. It applies Romano–Wolf multiple-testing correction and exposes an MCP interface for coding agents.

### In the field

Most of my client work runs in private enterprise environments. Anonymized examples:

- **AI agents for leadership.** Foundry agents summarize initiatives, flag churn signals, and prepare executive briefings. They combine RAG, ontology-aware reasoning, and risk classification.
- **Sales targeting and market modeling.** I built AI enrichment pipelines that fill in account and market data. They feed a market model that sales and marketing use to decide which accounts to target and how to reach them.
- **Churn scoring.** I built PyTorch churn-prediction models and registered them in the Model Catalog. The scores are wired into the Ontology, so the apps account teams use act on them.
- **Agent and enrichment evals.** I built the evaluation suites for our go-to-market agents and for the content-enrichment agents that tag and apply content across content libraries. They use human-reviewed reference data, model comparisons, and quality gates. Content gets published faster and tagged more accurately, and nothing reaches production without passing them.
- **AI applications and pipelines.** I build OSDK and React apps on governed ontology data, plus pipelines that use LLM enrichment and semantic search over CRM and engagement data. They cut runtimes by 30% and downstream data errors by 50%.

### Research

**ML Research Assistant, UCF Florida Solar Energy Center (2022–23).** I studied how solar PV systems hold up in hurricanes and extreme weather. I compared machine learning methods for forecasting panel performance and reliability from about 1.5M field measurements across temperature, humidity, dust, and partial shading. I built the AWS pipeline that ingested about 500 GB/week of sensor data. Feature engineering plus a Temporal Fusion Transformer improved forecast accuracy by about 25% over the prior baseline. I also contributed to projects with the UCF Institute of Artificial Intelligence.

**Now (Dec 2026):** adding Databricks support and cross-agent hooks to QueryPilot.

**Stack:** Python · PySpark · SQL · TypeScript/React · Palantir Foundry (Pipeline Builder, Ontology, AIP, OSDK) · AWS · Docker · MCP

[LinkedIn](https://www.linkedin.com/in/nicholas-klos-16438422b/) · [Email](mailto:nicholask39@gmail.com)
