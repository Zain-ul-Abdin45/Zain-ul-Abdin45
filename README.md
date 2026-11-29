<h1 align="center">Zain Ul Abdin</h1>
<h3 align="center">AI / Data Engineer · RAG · LLM Agents · MCP · Data Platforms</h3>
<p align="center">MSc Information Technology @ TH OWL · Working Student @ Lödige Industries · Lemgo, Germany</p>

<!-- ============ BADGE WALL ============ -->
<p align="center">
  <a href="https://www.linkedin.com/in/zain-ul-abdin-ds245/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/></a>
  <a href="https://medium.com/@zainkhoso45"><img src="https://img.shields.io/badge/Medium-000000?style=for-the-badge&logo=medium&logoColor=white"/></a>
  <a href="mailto:zainkhoso45@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white"/></a>
  <img src="https://img.shields.io/badge/Open%20to-Open--Source%20%7C%20AI%20Startup%20Contributions-2ea44f?style=for-the-badge"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/RAG-hybrid%20BM25%20%2B%20pgvector-6f42c1?style=flat-square"/>
  <img src="https://img.shields.io/badge/MCP-servers-111111?style=flat-square"/>
  <img src="https://img.shields.io/badge/Ollama-local%20LLMs-000000?style=flat-square&logo=ollama&logoColor=white"/>
  <img src="https://img.shields.io/badge/Evals-golden%20sets-ff6f00?style=flat-square"/>
  <img src="https://img.shields.io/badge/pgvector-PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white"/>
  <img src="https://img.shields.io/badge/Docling-doc%20parsing-0b7285?style=flat-square"/>
  <br/>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white"/>
  <img src="https://img.shields.io/badge/PySpark-E25A1C?style=flat-square&logo=apachespark&logoColor=white"/>
  <img src="https://img.shields.io/badge/dbt-FF694B?style=flat-square&logo=dbt&logoColor=white"/>
  <img src="https://img.shields.io/badge/SQLMesh-5b5bd6?style=flat-square"/>
  <img src="https://img.shields.io/badge/DuckDB-FFF000?style=flat-square&logo=duckdb&logoColor=black"/>
  <img src="https://img.shields.io/badge/Trino-DD00A1?style=flat-square&logo=trino&logoColor=white"/>
  <img src="https://img.shields.io/badge/Airflow-017CEE?style=flat-square&logo=apacheairflow&logoColor=white"/>
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white"/>
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white"/>
</p>

---

## What I build
I build **LLM systems that are grounded, measurable and private**: retrieval pipelines,
text-to-SQL over semantic layers, and MCP servers that give agents safe access to data tools.
They sit on 4+ years of production data engineering: banking data lakes, PySpark, and Oracle → medallion architecture.

**Currently**
- MSc Information Technology at TH OWL, focusing on ML systems
- Working Student in Marketing Analytics at Lödige Industries: ETL pipelines, PostgreSQL, Power BI
- Research on safety checks for small language models (KI-InnOMATiV, TH OWL)

<!-- ============ PROOF ============ -->
## Proof (measured, not claimed)

| Project | What it shows | Evidence |
|---|---|---|
| [data-copilot](https://github.com/Zain-ul-Abdin45/data-copilot) | Grounded text-to-SQL on a dbt/MetricFlow semantic layer, PII masking, 3 engines | 18 golden + 19 stress eval cases · dbt tests 23/23 pass · ![CI](https://github.com/Zain-ul-Abdin45/data-copilot/actions/workflows/tests.yml/badge.svg) |
| [dataveil](https://github.com/Zain-ul-Abdin45/dataveil) | Local PII classification and data profiling, aggregate-only (no LLM-written code) | [Benchmarks on 1M / 10M rows](https://zain-ul-abdin45.github.io/dataveil/benchmarks/) · ![CI](https://github.com/Zain-ul-Abdin45/dataveil/actions/workflows/ci.yml/badge.svg) |
| [sqlmesh-mcp](https://github.com/Zain-ul-Abdin45/sqlmesh-mcp) | MCP server: column-level lineage, plans, audits for LLM agents | ![CI](https://github.com/Zain-ul-Abdin45/sqlmesh-mcp/actions/workflows/ci.yml/badge.svg) |
| [rag-assistant](https://github.com/Zain-ul-Abdin45/rag-assistant) | Hybrid RAG (BM25 + pgvector + RRF), conversation memory, streaming | Design and failure analysis: [write-up](https://medium.com/@zainkhoso45/vector-search-was-not-enough-fixing-the-five-problems-naive-rag-theory-predicts-dd6d99617edc) · [hallucination bug post-mortem](https://medium.com/@zainkhoso45/rag-system-quietly-trusting-its-own-hallucinations-1a262beea9ff) |
| [easy-language-safety-checks](https://github.com/Zain-ul-Abdin45/easy-language-safety-checks) | Research PROJECT (TH OWL, inIT KI-InnOMATiV): safety checks for small LMs | Pre-registered gates; negative results investigation |
| Habib Bank Limited (prod) | Data lake over 8 banking source systems | Credit-card ETL **2 h → < 10 min** |

<!-- ============ FEATURED REPOS ============ -->
## Featured repos
<p align="center">
  <a href="https://github.com/Zain-ul-Abdin45/data-copilot"><img src="https://github-readme-stats.vercel.app/api/pin/?username=Zain-ul-Abdin45&repo=data-copilot&hide_border=true&theme=transparent"/></a>
  <a href="https://github.com/Zain-ul-Abdin45/rag-assistant"><img src="https://github-readme-stats.vercel.app/api/pin/?username=Zain-ul-Abdin45&repo=rag-assistant&hide_border=true&theme=transparent"/></a>
  <a href="https://github.com/Zain-ul-Abdin45/sqlmesh-mcp"><img src="https://github-readme-stats.vercel.app/api/pin/?username=Zain-ul-Abdin45&repo=sqlmesh-mcp&hide_border=true&theme=transparent"/></a>
  <a href="https://github.com/Zain-ul-Abdin45/dataveil"><img src="https://github-readme-stats.vercel.app/api/pin/?username=Zain-ul-Abdin45&repo=dataveil&hide_border=true&theme=transparent"/></a>
  <a href="https://github.com/Zain-ul-Abdin45/easy-language-safety-checks"><img src="https://github-readme-stats.vercel.app/api/pin/?username=Zain-ul-Abdin45&repo=easy-language-safety-checks&hide_border=true&theme=transparent"/></a>
  <a href="https://github.com/Zain-ul-Abdin45/CERT-VDE-Advisory-Pilot"><img src="https://github-readme-stats.vercel.app/api/pin/?username=Zain-ul-Abdin45&repo=CERT-VDE-Advisory-Pilot&hide_border=true&theme=transparent"/></a>
</p>

<!-- ============ STAT CARDS ============ -->
## GitHub stats
<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=Zain-ul-Abdin45&show_icons=true&include_all_commits=true&count_private=true&hide_border=true&hide_rank=true&theme=transparent"/>
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Zain-ul-Abdin45&layout=compact&hide_border=true&theme=transparent&exclude_repo=airflow,open-webui,docling"/>
</p>

<!-- ============ ACTIVITY (snake, generated daily by .github/workflows/snake.yml) ============ -->
## Activity
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Zain-ul-Abdin45/Zain-ul-Abdin45/output/github-snake-dark.svg"/>
  <img alt="contribution snake" src="https://raw.githubusercontent.com/Zain-ul-Abdin45/Zain-ul-Abdin45/output/github-snake.svg"/>
</picture>

---

<!-- ============ WRITING ============ -->
## Writing
I write build logs on Medium: what broke, why, and how I measured the fix.<br/>
**Topics:** RAG architecture and failure modes · LLM evaluation and grounding · data systems for LLMs · async Python and backend · ML fundamentals

**Start here:**
- [Vector Search Was Not Enough: Fixing the Five Problems Naive RAG Theory Predicts](https://medium.com/@zainkhoso45/vector-search-was-not-enough-fixing-the-five-problems-naive-rag-theory-predicts-dd6d99617edc)
- [RAG System Quietly Trusting Its Own Hallucinations](https://medium.com/@zainkhoso45/rag-system-quietly-trusting-its-own-hallucinations-1a262beea9ff)
- [What does an LLM actually need to see in order to help clean a database?](https://medium.com/@zainkhoso45/what-does-an-llm-actually-need-to-see-in-order-to-help-clean-a-database-167aa781909b)
- [When Your AI Says It Sees the Image But Doesn't](https://medium.com/@zainkhoso45/when-your-ai-says-it-sees-the-image-but-doesnt-8b23a2c9836b)

<a href="https://medium.com/@zainkhoso45"><img src="https://img.shields.io/badge/All%20articles%20on%20Medium-000000?style=for-the-badge&logo=medium&logoColor=white"/></a>

<!-- ============ EDUCATION ============ -->
## Education
- **MSc Information Technology**, TH OWL, Lemgo (2025 – present)
- **BSc Electrical Engineering**, Mehran UET, Jamshoro (2017 – 2021) · GPA 3.59/4.0 (German grade 1.6)
