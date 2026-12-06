<div align="center">

# K1-MathInfo

**Sixteen years of academic archives, searchable and cited: hybrid retrieval, a knowledge graph and an analytics warehouse.**

*Master's project, University of Ngaoundéré (Cameroon) · two-person team · 2025–2026*

[![Live demo](https://img.shields.io/badge/Live_demo-k1.archicam--ai.com-0F766E?style=for-the-badge)](https://k1.archicam-ai.com)
[![Article](https://img.shields.io/badge/Dev.to-write--up-0A0A0A?style=for-the-badge&logo=devdotto&logoColor=white)](https://dev.to/gervais_marie/building-a-zero-hallucination-academic-graphrag-1379-nodes-multi-agent-orchestration-local-4mfo)
![Code](https://img.shields.io/badge/source_code-private_(university)-6B7280?style=for-the-badge)

![Python](https://img.shields.io/badge/Python-FastAPI-3776AB?style=flat-square&logo=python&logoColor=white)
![Neo4j](https://img.shields.io/badge/Neo4j-Cypher-008CC1?style=flat-square&logo=neo4j&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-pgvector-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-cache-DC382D?style=flat-square&logo=redis&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-agents-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-compose-2496ED?style=flat-square&logo=docker&logoColor=white)

</div>

> **This is a showcase repository.** The source code is private because it belongs to a university project. This page shows what the system does, how it is built, and real screenshots. A walkthrough of the code is available on request.

<p align="center">
  <img src="screenshots/k1-home.webp" alt="K1-MathInfo home screen" width="100%">
  <br><sub>Real home screen of the live demo, captured on 6 December 2026.</sub>
</p>

---

## The problem

The Department of Mathematics and Computer Science holds **525 academic works from 2010 to 2026**: 39 PhD theses, 466 Master's dissertations and 20 professional projects, spread across four research labs. Finding who worked on what, which supervisor to contact, or which topics are growing meant digging through folders by hand.

## What we built

| Capability | How it works |
|---|---|
| **Search that cites its sources** | Four search modes fused into one ranking: dense vectors (sentence embeddings in pgvector), keyword search (BM25), graph traversal (Neo4j) and a time filter, combined with **Reciprocal Rank Fusion (k = 60)** |
| **Says "not documented"** | When the archive does not contain the answer, the assistant says so instead of guessing |
| **Explainable recommendations** | Works and supervisors matched with a **weighted multi-facet Jaccard similarity** on the graph (shared theses, methods and expertise), so each suggestion can be explained |
| **Knowledge graph** | Works, supervisors, labs and fields as a Neo4j graph you can explore |
| **Analytics warehouse** | A **six-dimension star schema** with OLAP views for corpus indicators |

<p align="center">
  <img src="screenshots/k1-graph-app.webp" alt="Academic graph view in K1-MathInfo" width="49%">
  <img src="screenshots/k1-interface.webp" alt="K1-MathInfo main interface" width="49%">
  <br><sub>Left: the real academic graph (supervisors, works, labs, fields). Right: the main interface.</sub>
</p>

## Architecture

```mermaid
flowchart LR
    Q[Question] --> R[Router &<br/>LangGraph agent]
    R --> S{Hybrid search}
    S --> D[Dense · pgvector]
    S --> L[Keyword · BM25]
    S --> G[Graph · Neo4j]
    S --> T[Time filter]
    D & L & G & T --> F[RRF fusion<br/>k = 60]
    F --> A[Answer with references<br/>or "not documented"]
    W[(Star-schema<br/>warehouse)] --> O[OLAP dashboards]
```

## Engineering in numbers

- **85 backend Python modules** (FastAPI)
- **350+ automated tests** (pytest); continuous integration runs the core suites (security guardrails, evaluation, parser) on every push
- Observability with OpenTelemetry; services packaged with Docker Compose (Neo4j, PostgreSQL, Redis)

## My role

Built in a **two-person team with ABDOUL AZIZ Hamadou**. I worked across retrieval, the knowledge graph and the analytics layer.

## Honest scope

- Answer quality depends on the corpus and on how the question is asked; every answer must stay checkable through its references.
- Student personal data is not shown here.

## Author

**KOA Marie Gervais Nelly**, AI engineer (Master's in Applied AI, University of Ngaoundéré, in progress).

[Portfolio](https://portfolio-gervais.vercel.app/?lang=en) · [LinkedIn](https://www.linkedin.com/in/marie-gervais-koa) · [GitHub](https://github.com/gervais-afk)

<details>
<summary><b>🇫🇷 En français</b></summary>

<br>

**K1-MathInfo** rend consultables 525 travaux du Département de Mathématiques et Informatique de l'Université de Ngaoundéré (2010–2026) : 39 thèses, 466 mémoires de Master, 20 projets professionnels.

- Recherche hybride à 4 modes (vecteurs, BM25, graphe, période) fusionnés par RRF, avec références, et abstention quand l'information n'est pas documentée.
- Recommandations expliquées (similarité de Jaccard pondérée), graphe Neo4j et entrepôt en étoile à six dimensions.
- Projet de Master en binôme avec ABDOUL AZIZ Hamadou. Code privé (université) ; démonstration en ligne : [k1.archicam-ai.com](https://k1.archicam-ai.com).

</details>
