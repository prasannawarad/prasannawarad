<a href="https://prasannawarad.com"><img src="./assets/hero.svg" width="100%" alt="Prasanna Warad. I build software, data pipelines, and the AI that runs on them."></a>

I'm a software developer in West Palm Beach, building new apps for power delivery at FPL (Florida Power & Light). Before that I built retail data pipelines, AI hiring workflows and retrieval systems.

**[prasannawarad.com](https://prasannawarad.com)** · [Resume](https://prasannawarad.com/resume/) · [LinkedIn](https://www.linkedin.com/in/prasannawarad) · [waradprasanna@gmail.com](mailto:waradprasanna@gmail.com)

> **Rather ask than scroll?** [My site](https://prasannawarad.com) has a chatbot that answers as me. Common questions get an instant answer, and everything else goes to an AI behind a Cloudflare Worker. It also takes commands: try `help` or `grep spark`.

## Start with these three

### [RAGBase](https://github.com/prasannawarad/RAGbase)

Ask questions across your own documents and get answers that link back to the exact passage. [Read the case study](https://prasannawarad.com/work/ragbase/).

- **How it works:** keyword search finds the right words and misses the meaning. Vector search does the opposite. RAGBase runs both and merges the two rankings with reciprocal rank fusion.
- **Where it falls short:** the released version pulls every chunk's text to the server on each question, which is wrong for a real library. A rewrite on a public branch moves both rankings into Postgres.

`Next.js 15` `TypeScript` `Supabase pgvector` `Gemini embeddings` `Groq`

### [Market Research Copilot](https://github.com/prasannawarad/market-research-copilot)

A stock-research agent on Databricks that saves its conclusions where people will see them. [Read the case study](https://prasannawarad.com/work/market-research-copilot/).

- **How it works:** Spark computes returns, volatility, unusual volume and drawdown, then joins them to same-day news. An MCP server gives the agent 11 tools. Four of them write, so its reports land in the same tables the app reads.
- **Where it falls short:** prices are end-of-day only, and Databricks' free edition can't write to Lakebase directly. The pipeline generates a SQL file that I load by hand. Every statement is an upsert, so running it twice does no harm.

`PySpark` `Delta + Unity Catalog` `Lakebase pgvector` `FastMCP` `Flask`

### [CodeLens AI](https://github.com/prasannawarad/codelens-ai)

Scores a codebase from 0 to 100, lists what's wrong, and tracks what gets fixed. [Read the case study](https://prasannawarad.com/work/codelens-ai/).

- **How it works:** audits run through a queue. Each file is hashed, so only the ones that changed go back to the model.
- **Where it falls short:** I labeled 13 defects by hand to test the reviewer. The demo mode, which uses no AI, finds 4 of them with no false alarms. I haven't published a score for the AI yet, so I don't claim one.

`React` `Node.js + Express` `BullMQ + Redis` `Prisma + Postgres` `Gemini`

## More projects

| Project | What it does |
|---|---|
| **[SEC Filing Intelligence](https://github.com/prasannawarad/sec-rag-intel)** | Cited answers from the annual reports of eight companies. My own test showed it was reliable on one company (0.92 faithfulness) and shaky on several (0.52), so each company now gets its own search.<br>`LangChain` `Pinecone + ChromaDB` `RAGAS` `FastAPI` |
| **[Incident Room](https://github.com/prasannawarad/incident-room)**<br>[Live demo](https://incident-room-pw.app.space) | A live timeline everyone in an outage writes to together. Afterwards it drafts the postmortem, and any source the AI made up is thrown out before it's saved.<br>`TypeScript` `React` `DeepSpace SDK` `Claude Code` |
| **[InvestIQ](https://github.com/prasannawarad/InvestIQ)**<br>5th place, Goldman Sachs / UTD hackathon | A portfolio co-pilot for beginner investors, built with a hackathon team. A deterministic engine does the rebalancing math, and an AI called Kuber only explains it. I built the Chrome extension, and helped plan the features and how Kuber talks to people.<br>`Next.js` `Groq` `ElevenLabs` `Chrome extension` |
| **[Weather Prediction MCP Agent](https://github.com/prasannawarad/databricks-weather-prediction-mcp-agent)** | Forecast tools an AI agent can call directly, with structured replies and explicit handling for bad inputs and failed requests.<br>`FastMCP` `Databricks Apps` `Agent Bricks` |
| **[Weather Intelligence Retrieval](https://github.com/prasannawarad/weather-intelligence-retrieval-service)** | Turns free-text National Weather Service alerts into something you can search by meaning.<br>`Databricks` `Lakebase pgvector` `Sentence Transformers` `Flask` |
| **[PrepAI Pro](https://github.com/prasannawarad/prepai-pro)**<br>[Live demo](https://prepai.prasannawarad.com) | Company research, interview stories built from your resume, and five-question mock interviews with a scorecard.<br>`React 19` `Gemini` `Groq web search` |
| **[DataDoc AI](https://github.com/prasannawarad/DataDoc_AI)**<br>[Live demo](https://datadocai.netlify.app) | Upload a CSV, ask questions in plain English, and get data-quality issues, SQL fixes and charts.<br>`React` `Gemini` `In-browser SQL` `Plotly` |
| **[Lakebase Support Desk](https://github.com/prasannawarad/databricks-support-desk-prasanna)** | A ticketing app whose rules live in the database, so a bad status is rejected even when the app has a bug.<br>`Databricks Apps` `Lakebase Postgres` `Flask` |
| **[Credit Risk Modeling](https://github.com/prasannawarad/credit-risk-default-prediction)** | Predicting defaults on 255K+ loans. Always guessing "no default" is already 88% accurate, so I judged models on ROC-AUC instead. XGBoost led at 0.74.<br>`Python` `XGBoost` `scikit-learn` `SMOTE` |
| **[CardioRisk](https://github.com/prasannawarad/CardioRisk)** | Predicting heart disease from 319K+ CDC health records. Naive Bayes did best at 0.79 AUC. A decision tree had higher accuracy at 0.50 AUC, which means it had learned nothing.<br>`R` `Statistical modeling` |

No live link means the demo is offline for now, or there isn't a public one. All the code is here on GitHub.

## Experience

**Software Developer, FPL (Florida Power & Light)** · Nov 2026 to now<br>
Power Delivery Diagnostic Center

I build new, scalable apps for power delivery, the lines and substations that bring electricity to people. That means working with a lot of electrical data.

- Start with the requirements, and find out what slows people down.
- Design and build something new that fixes it, including the logic around the data.
- Use AI where it helps someone make a better decision or skip routine work.

That's as much as I can share publicly.

**Software Engineer Intern, AI & Data Engineering, Cloud BC Labs** · Oct 2025 to May 2026<br>
Reston, VA

Built the first version of an AI system that screens job candidates, from the job description onward. No real candidates have used it.

- Automated the hand-offs with n8n and a Groq LLM: a new job description writes its own role-specific questions and emails the candidates. The automated steps take under 2 minutes.
- Connected DeepFace for identity, Groq for scoring, Whisper for transcription and MediaPipe for proctoring, with nobody moving files between them.
- Designed the PostgreSQL schema from scratch, so every score, flag and decision can be traced.

**Data Engineer, HCLTech, for Dollar General** · Feb 2023 to Jul 2024<br>
Noida, India

Optimized the Spark and Airflow pipelines behind Dollar General's retail analytics.

- Tuned the pipelines with partition pruning and query caching, across an analytics stack serving 19,000+ stores. That contributed to a 28% cut in reporting latency.
- Checked 2M+ transaction records with Python and SQL anomaly detection, and fixed the data gaps that made inventory forecasts less accurate.
- Built a model with scikit-learn and PyTorch that reads AWS system logs and flags what is likely to fail before it does. It helped cut incident response time by 25%.

## How I work

- **People first.** I sit down with the people who will use it before I build anything, to learn what slows them down.
- **Simple beats clever.** If I can't explain a design on a whiteboard, it's too complicated.
- **Show the source.** Answers come with their sources, and I measure whether they're true.
- **Math first, then AI.** Reproducible math works out the numbers. The AI explains them.

## What I work with

- **Languages and backend:** Python, SQL, TypeScript, R, React, Bash, FastAPI, Flask, Node.js, Express, Docker, GitHub Actions
- **Agentic AI and LLMs:** RAG, hybrid search, reciprocal rank fusion, MMR, RAGAS, LangChain, MCP, FastMCP, n8n, Groq, Ollama, Whisper
- **Data engineering:** ETL / ELT, Apache Spark, PySpark, Apache Airflow, Databricks, Delta Lake / Unity Catalog, lakehouse architecture, data modeling, query optimization, data quality validation
- **ML and statistics:** scikit-learn, PyTorch, pandas, NumPy, classification, model evaluation, DeepFace, MediaPipe
- **Databases and cloud:** PostgreSQL, pgvector, ChromaDB, Pinecone, Supabase, Snowflake, Databricks Lakebase, AWS

## Education and certifications

- **MS, Information Technology & Management**, The University of Texas at Dallas, 2026. GPA 3.88, Dean's Excellence Scholar, with a graduate certificate in Business Analytics & Data Mining.
- **BE, Electrical Engineering**, Savitribai Phule Pune University, 2022.
- **Certifications:** DataExpert.io AI Data Engineer, Snowflake SnowPro Platform Associate, Salesforce Certified AI Associate, KNIME Basic Proficiency, HIPAA Awareness.

## Away from work

I play cricket, pickleball and table tennis, and watch soccer every single week. I read fiction and philosophy, binge Suits, Billions and Modern Family, and I'm a big Marvel and anime fan.
