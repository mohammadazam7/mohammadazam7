## Mohammad Azam

I build open-source tools for data and AI work: making it safe to let agents query
databases, measuring whether retrieval and models actually work, and turning raw data
into tables people can trust.

Data Engineer at FGF Brands in Toronto. Master of Applied Computing (AI), University of
Windsor.

[Portfolio](https://mohammadazam7.github.io/mohammadazam7/) ·
[LinkedIn](https://www.linkedin.com/in/mohammad-azam) ·
[Email](mailto:moham4e1@uwindsor.ca)

### Released

| | |
|---|---|
| **[querygate](https://github.com/mohammadazam7/querygate)** 1.0.0 | A SQL firewall for AI agents. A model-written query runs only if it is one read, on allowed tables, away from denied columns, with a row limit. |
| **[leakcheck](https://github.com/mohammadazam7/leakcheck)** 1.0.0 | Finds data leakage in a train/test split before you trust the score: rows copied to both sides, shared customer or patient IDs, a column that predicts the target on its own, and dates from after the prediction. A CLI, a pytest helper and GitHub Actions annotations. |
| **[cloud-finops-analytics](https://github.com/mohammadazam7/cloud-finops-analytics)** 1.0.0 | Cloud cost analytics on FOCUS billing data: dbt cost models, spend forecasts with backtests, anomaly detection, attribution of a change in spend and commitment planning. |
| **[ml-research-agent](https://github.com/mohammadazam7/ml-research-agent)** 1.0.0 | An agent that runs ML experiments in a sandbox, while tested code, not the model, computes every score, withholds leaking columns and compares against baselines. |

Each is installable with `pip install git+https://github.com/mohammadazam7/NAME@v1.0.0`.

### Being built in the open

| Project | What it is | Release |
|---|---|---|
| [data-analyst-agent](https://github.com/mohammadazam7/data-analyst-agent) | Answers questions on a warehouse: writes SQL, checks it, runs it read-only and shows the query behind every number | Jan 2027 |
| [llm-gateway](https://github.com/mohammadazam7/llm-gateway) | One OpenAI-compatible endpoint in front of many model providers, with fallback, circuit breakers, budgets, caching and tracing | Jan 2027 |
| [ecommerce-data-ai-platform](https://github.com/mohammadazam7/ecommerce-data-ai-platform) | Data contracts, dbt marts and delivery-delay analysis on the public Olist marketplace data | Jan 2027 |
| [warehouse-mcp](https://github.com/mohammadazam7/warehouse-mcp) | An MCP server that gives agents read-only, policy-checked, audited access to a warehouse | Jan 2027 |
| [canada-job-market](https://github.com/mohammadazam7/canada-job-market) | Job Bank postings and Statistics Canada vacancy data in one DuckDB pipeline, with quality checks and a quarterly forecast | Jan 2027 |
| [rag-eval-platform](https://github.com/mohammadazam7/rag-eval-platform) | Retrieval with citations and an evaluation harness; on a 44-question benchmark plain BM25 beat hybrid search, and the README says so | Feb 2027 |
| [tiny-llm](https://github.com/mohammadazam7/tiny-llm) and [llm-inference-server](https://github.com/mohammadazam7/llm-inference-server) | A small GPT built to train on a CPU, and a server that batches and streams it | Feb 2027 |

### Live demos

- [City Pulse](https://mohammadazam7.github.io/nyc-taxi-data-lake/): 3D explorer for the NYC taxi data lake
- [Vision Control Room](https://mohammadazam7.github.io/ai_multimodal_assistant/): real-time object detection timeline

### How I work

Results are measured before they are claimed, synthetic data is labelled, and when a
number is worse than hoped it stays in the README. Every change goes through an issue
and a reviewed pull request. Issues marked
[good first issue](https://github.com/search?q=user%3Amohammadazam7+label%3A%22good+first+issue%22+state%3Aopen&type=issues)
are small on purpose; I reply to every one.

<details>
<summary>Experience and earlier projects</summary>

#### Experience

**Data Engineer, Analytics & Business Intelligence** · FGF Brands · Toronto, ON · *Sep 2026 to present*
<br>Previously Database & BI Co-op, Jan to Aug 2026
- Built Python and SQL pipelines that load 5 source systems (~50K rows/day) into reporting tables, saving 10 hours a week
- Added validation that caught 100+ data errors before they reached 4 downstream teams
- Delivered Power BI reporting for multiple plants, cutting turnaround from 2 days to 2 hours

**Data & Software Engineer** · Konarak Global Services · India · *Nov 2021 to Nov 2024*
- Built Python, C#/.NET and Java services and REST APIs for 3 production client applications
- Raised model accuracy from 82% to 90% through feature engineering (TensorFlow, scikit-learn)
- Set up Azure DevOps CI/CD with 150 automated tests per PR, taking releases from 1 day to under 1 hour

**AI/ML Engineer Intern** · Midas Consulting · India · *Jul to Oct 2021*
- Built staffing forecasts on hospital EHR data that improved accuracy by 25% and cut overtime costs by 15%

### Education

- **Master of Applied Computing, AI stream**, University of Windsor (2026). 80% cumulative average. First place, COMP 8967 Pitch Competition (Fall 2025); Demo Day 2nd place (Apr 2025)
- **B.Tech, Computer Science Engineering**, Glocal University (2021). Vice President, Computer Science Society

### Tools

**Languages:** Python, SQL, Java, C#/.NET, TypeScript ·
**Data:** Spark, dbt, Airflow, Kafka, Snowflake, Databricks, Redshift, PostgreSQL ·
**ML:** PyTorch, TensorFlow, scikit-learn ·
**Cloud & infra:** AWS, Azure, Docker, Kubernetes, Terraform, GitHub Actions ·
**BI:** Power BI, Tableau

---

<sub>Open to data engineering, ML engineering and software engineering roles.</sub>

#### All projects

[![City Pulse, the interactive 3D explorer for nyc-taxi-data-lake](https://raw.githubusercontent.com/mohammadazam7/nyc-taxi-data-lake/main/docs/demo/city-pulse.png)](https://github.com/mohammadazam7/nyc-taxi-data-lake/blob/main/docs/demo/city-pulse.mp4)

**City Pulse** ([live](https://mohammadazam7.github.io/nyc-taxi-data-lake/) · [demo video](https://github.com/mohammadazam7/nyc-taxi-data-lake/blob/main/docs/demo/city-pulse.mp4)):
an interactive 3D explorer, built in React and three.js, for the analytics produced by the
NYC taxi data lake.

**Business intelligence & analytics**

| Project | What it is | Stack |
|---|---|---|
| [cloud-support-bi](https://github.com/mohammadazam7/cloud-support-bi) | Single source of truth for a cloud support organization: dbt star schema, governed metrics (response time, SLA attainment, backlog, CSAT), Looker dashboards with row-level access, and an automated weekly leadership report | SQL · BigQuery SQL · dbt · Looker · Python |
| [cloud-finops-analytics](https://github.com/mohammadazam7/cloud-finops-analytics) | 1.0.0. Cloud cost analytics on FOCUS billing data: cost models, spend forecasting with backtests, anomaly detection, attribution and commitment planning | SQL · BigQuery SQL · dbt · Python · forecasting |

**Data engineering**

| Project | What it is | Stack |
|---|---|---|
| [nyc-taxi-data-lake](https://github.com/mohammadazam7/nyc-taxi-data-lake) | S3 data lake for NYC TLC trips: idempotent ingest, PySpark cleaning with quarantine, Redshift star schema, data-quality alerts, Terraform, and a [live 3D explorer](https://mohammadazam7.github.io/nyc-taxi-data-lake/) | Python · PySpark · Glue · Athena · Redshift · Terraform · React · three.js |
| [ecommerce-data-ai-platform](https://github.com/mohammadazam7/ecommerce-data-ai-platform) | *In progress.* Commerce data and ML platform on the public Olist marketplace data: data contracts, dbt marts, orchestration, customer lifetime value, delivery-delay analysis, ML models and experimentation | Python · SQL · dbt · scikit-learn · MLflow |

**Machine learning & AI**

| Project | What it is | Stack |
|---|---|---|
| [ai_multimodal_assistant](https://github.com/mohammadazam7/ai_multimodal_assistant) | Real-time object detection on live camera feeds with multi-stream batching, metrics and Kubernetes autoscaling ([demo video](https://github.com/mohammadazam7/ai_multimodal_assistant/blob/main/docs/demo/demo.mp4)) | PyTorch · FastAPI · React · Kubernetes |
| [rag-eval-platform](https://github.com/mohammadazam7/rag-eval-platform) | Retrieval-augmented QA with citations and an evaluation suite for recall, faithfulness and hallucination rate | Python · embeddings · BM25 · FastAPI |
| [recsys-two-tower](https://github.com/mohammadazam7/recsys-two-tower) | Two-tower retrieval and ranking recommender with ANN search and offline metrics | PyTorch · FAISS · FastAPI |
| [tiny-llm](https://github.com/mohammadazam7/tiny-llm) | *In progress.* GPT-style language model with its own tokenizer and training pipeline, plus model-size vs. loss experiments | PyTorch |
| [llm-inference-server](https://github.com/mohammadazam7/llm-inference-server) | *In progress.* LLM serving with continuous batching, paged KV cache, INT8 quantization and streaming; serves tiny-llm checkpoints | Python · PyTorch |

**Full-stack**

| Project | What it is | Stack |
|---|---|---|
| [Credify](https://github.com/mohammadazam7/Credify) | Compares credit cards across Canadian and U.S. banks with multi-criteria search | Java · Spring Boot · React · MySQL |
| [Dental Inventory System](https://github.com/Akshat-31/Dental-Inventory-System) | Stock tracking, reorder alerts and procurement workflows for clinics (team project) | Django · React · MySQL |

</details>
