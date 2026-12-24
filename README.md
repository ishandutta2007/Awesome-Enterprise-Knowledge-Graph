<p align="center">
  <img src="assets/banner.svg" alt="Awesome Enterprise Knowledge Graph Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Enterprise-Knowledge-Graph/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen?style=for-the-badge" alt="PRs Welcome" /></a>
  <img src="https://img.shields.io/badge/Last%20Updated-December%202026-blue?style=for-the-badge" alt="Last Updated" />
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🧠 Awesome Enterprise Knowledge Graph

**Curated List of Enterprise Knowledge Graph SaaS Platforms, Graph Databases, RDF/SPARQL Triple Stores, Semantic Ontologies & Open-Source GraphRAG Frameworks**

*Focused on Native Property Graphs, RDF/SPARQL Triple-Store Databases, Semantic Ontologies, GraphRAG & AI Knowledge Engines, Enterprise Knowledge Search & Graph Visualization*

This repository tracks the leading **SaaS/commercial platforms** and **open-source GitHub projects** for **Enterprise Knowledge Graphs (EKG)**. These graph databases, semantic ontology engines, and GraphRAG platforms model complex multi-hop relationships across corporate entities, documents, people, and operational systems—enabling semantic reasoning, automated entity extraction, Graph-enhanced Retrieval-Augmented Generation (GraphRAG), fraud/supply-chain link analysis, and permission-aware enterprise knowledge discovery.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Enterprise Knowledge Graph Platforms](#️-saas--hosted-enterprise-knowledge-graph-platforms)
- [🔓 Open-Source GitHub Projects (Sorted by Stars)](#-open-source-github-projects-sorted-by-stars)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚠️ Disclaimer](#️-disclaimer)

---

## 📊 Sector Overview & Market Dynamics

- **Estimated Market Size:** The global Enterprise Knowledge Graph (EKG) market is valued at **$1.7 billion to $3.5 billion in 2026** (up from $1.4B–$2.9B in 2025), growing at a **19%–30%+ CAGR** driven by enterprise Generative AI, GraphRAG grounding, and semantic data fabric adoption.
- **Market Structure:** The sector is **moderately concentrated at the top, yet highly fragmented underneath**. Hyperscalers and large enterprise platforms (AWS, Palantir, Microsoft) command significant cloud/platform share alongside pure-play graph leader Neo4j, while dozens of specialized semantic, GraphRAG, and open-source vendors compete across custom ontologies and industry-specific entity-resolution niches.

---

## ☁️ SaaS / Hosted Enterprise Knowledge Graph Platforms

*Sorted descending by Company Size (Valuation / Revenue).*

| Platform | Description | Company Size (Valuation / Revenue) | Starting Paid Pricing | Free Tier / Trial Limits |
| :--- | :--- | :--- | :--- | :--- |
| **[Amazon Neptune](https://amazon.com)** | Fully managed AWS graph database service supporting Property Graph (openCypher, Gremlin) and W3C RDF (SPARQL) models alongside Neptune Analytics. | **~$2T+ market cap** (Amazon / AWS conglomerate; $100B+ AWS ARR) | **Neptune Serverless:** Starts at 1 NCU (~**$80/month** baseline); Provisioned `db.t3.medium`/`db.t4g.medium` (~**$250+/month**) | **30-day Free Trial (new users):** Up to 750 hours of `db.t3.medium` or `db.t4g.medium`, 10 million I/O requests, 1 GB database storage, and 1 GB backup storage. |
| **[Palantir Foundry Ontology](https://palantir.com)** | Enterprise semantic operating layer mapping real-world organizational objects, links, actions, and operational data into a live digital twin powering analytics and AIP agents. | **~$400B+ market cap** (NASDAQ: PLTR; ~$8.15B–$8.53B FY26 est. revenue) | Enterprise contracts (AWS Marketplace pay-as-you-go / custom enterprise agreements) | **Free Developer Tier (forever):** Up to 5 users, ~50–60 Ontology object/action types, throttled compute/API throughput (no credit card required). |
| **[Glean](https://glean.com)** | Enterprise AI work assistant and knowledge graph indexing 100+ workplace SaaS apps, people relationships, and activity signals to deliver permission-aware answers. | **~$7.2B private valuation** ($300M+ ARR) | **Enterprise Flex / Core:** Reportedly **$50–$75/user/month** (quote-based) | **No free tier or self-serve trial:** Evaluated via sales-led **30–90 day Proof of Concept (POC)** (typically a paid engagement). |
| **[Exa (formerly Metaphor)](https://exa.ai)** | Neural search and semantic web knowledge graph API trained to retrieve, structure, and synthesize deep web entities and research documents for AI agents. | **~$7.0B private valuation** ($100M+ ARR) | **Developer Plan:** Pay-as-you-go starting at **$5 minimum** prepaid credits ($4/1K Lite searches, $7/1K Auto searches) | **Starter Plan (free forever):** **$10/month** in free API credits (resets monthly, no rollover), 10 QPS, 50 active agent runs, plus $10 one-time onboarding bonus. |
| **[Neo4j AuraDB](https://neo4j.com)** | Fully managed cloud native property graph database featuring Cypher querying, Graph Data Science algorithms, native vector indexes, and automated multi-region scaling. | **~$1.1B–$2.0B private valuation** (~$300M ARR) | **AuraDB Professional:** Starts at **$65/GB/month** (pay-as-you-go RAM sizing, 1 GB–128 GB) | **Free Forever Tier:** 1 instance, up to 200,000 nodes, 400,000 relationships, 1 GB storage; auto-pauses after 3 days of no writes (deleted after 30 days paused). |
| **[TigerGraph Cloud](https://tigergraph.com)** | Distributed, native parallel graph database and analytics platform engineered for real-time deep-link traversal, GSQL queries, and large-scale enterprise entity resolution. | **~$417M–$600M private valuation** (~$30M–$83M ARR) | **TigerGraph Savanna:** Consumption-based above free tier; Community Edition self-hosted is free up to 300 GB | **Free Cloud Tier (forever):** Up to TG-4 (32 vCPUs / 256 GB RAM max), 1 Read/Write + 2 Read-Only workspaces, 1 manual backup; auto-stops after 1 hr inactivity (terminated after 7 days). |
| **[Guru](https://getguru.com)** | AI-powered enterprise knowledge management and wiki platform verifying organizational knowledge cards and surfacing contextual answers inside Slack, Teams, and browsers. | **~$150M–$220M historical private valuation** | **Custom Enterprise:** Quote-based (last public self-serve rate was **$25/user/month** billed annually or **$30/user/month** monthly) | **No free tier or self-serve trial:** Evaluated via sales-led demo / custom pilot scoped with their team. |
| **[Stardog](https://stardog.com)** | Enterprise Knowledge Graph platform uniting RDF/OWL semantic reasoning, virtualized data fabric querying across SQL/NoSQL sources, and Voicebox LLM integration. | **~$134M–$188M est. private valuation** (~$13M–$27M ARR) | **Stardog Essentials / Enterprise:** Custom quote or AWS Marketplace consumption pricing | **Free Cloud Tier (forever):** 1 shared-cloud instance, up to 1 million stored edges, 3 databases, 3 Voicebox databases; **30-day free trial** on AWS Marketplace Enterprise. |
| **[Ontotext GraphDB](https://ontotext.com)** | Enterprise semantic graph database compliant with W3C RDF and SPARQL standards featuring OWL inference reasoning, text mining, and Talk to Your Graph LLM capabilities. | **PE-backed** (Integral Venture Partners; ~$11M–$20M est. annual revenue) | **Standard / Enterprise Edition:** Per-server-CPU-core licensing (quote-based) | **GraphDB Free (forever):** Unlimited RDF statements/storage, capped at **2 concurrent database queries** at any time (requires free license). |
| **[Diffbot Knowledge Graph](https://diffbot.com)** | AI-constructed global knowledge graph continuously crawling and structuring billions of web entities (organizations, people, articles, products) into queryable graph APIs. | **~$40M est. private valuation** (~$3.1M–$3.8M annual revenue) | **Startup Plan:** Starts at **$299/month** (overages ~$0.001/credit) | **Free Plan (forever):** **10,000 credits/month** (1 credit/page extract, 25 credits/KG entity export or enhance), 1 concurrency thread, no credit card required. |

---

## 🔓 Open-Source GitHub Projects (Sorted by Stars)

*Sorted descending by GitHub Stars_Count. Click any Stars_Badge to view its stargazers.*

- **[Outline (`outline/outline`)](https://github.com/outline/outline)** [![GitHub_Stars](https://img.shields.io/github/stars/outline/outline?style=social&color=white)](https://github.com/outline/outline/stargazers)  
  Fast, collaborative open-source team wiki and knowledge base (Guru/Notion alternative) featuring nested collections, backlinks, SSO authentication, and instant full-text search.

- **[LightRAG (`HKUDS/LightRAG`)](https://github.com/HKUDS/LightRAG)** [![GitHub_Stars](https://img.shields.io/github/stars/HKUDS/LightRAG?style=social&color=white)](https://github.com/HKUDS/LightRAG/stargazers)  
  Fast, incremental open-source GraphRAG framework combining dual-level (low-level entity and high-level theme) knowledge graph retrieval with vector search at a fraction of token costs.

- **[Microsoft GraphRAG (`microsoft/graphrag`)](https://github.com/microsoft/graphrag)** [![GitHub_Stars](https://img.shields.io/github/stars/microsoft/graphrag?style=social&color=white)](https://github.com/microsoft/graphrag/stargazers)  
  Pioneering open-source modular graph-based Retrieval-Augmented Generation system that extracts entities, relationships, and hierarchical community summaries from unstructured enterprise text.

- **[Cognee (`topoteretes/cognee`)](https://github.com/topoteretes/cognee)** [![GitHub_Stars](https://img.shields.io/github/stars/topoteretes/cognee?style=social&color=white)](https://github.com/topoteretes/cognee/stargazers)  
  Developer-friendly open-source AI memory and knowledge graph engine in Python transforming documents, conversations, and structured data into interconnected graph + vector stores.

- **[Onyx / Danswer (`onyx-dot-app/onyx`)](https://github.com/onyx-dot-app/onyx)** [![GitHub_Stars](https://img.shields.io/github/stars/onyx-dot-app/onyx?style=social&color=white)](https://github.com/onyx-dot-app/onyx/stargazers)  
  Premier open-source enterprise knowledge assistant and Glean alternative connecting 40+ workplace tools (Slack, Drive, Confluence, Jira, GitHub) with strict document-level RBAC.

- **[Graphiti (`getzep/graphiti`)](https://github.com/getzep/graphiti)** [![GitHub_Stars](https://img.shields.io/github/stars/getzep/graphiti?style=social&color=white)](https://github.com/getzep/graphiti/stargazers)  
  Open-source framework for building temporally aware, real-time knowledge graphs for AI agents—continuously tracking how facts and relationships evolve over time.

- **[Dgraph (`dgraph-io/dgraph`)](https://github.com/dgraph-io/dgraph)** [![GitHub_Stars](https://img.shields.io/github/stars/dgraph-io/dgraph?style=social&color=white)](https://github.com/dgraph-io/dgraph/stargazers)  
  Distributed, horizontally scalable open-source native GraphQL and graph database built in Go with ACID transactions, Raft consensus, and low-latency deep joins.

- **[Neo4j Community Edition (`neo4j/neo4j`)](https://github.com/neo4j/neo4j)** [![GitHub_Stars](https://img.shields.io/github/stars/neo4j/neo4j?style=social&color=white)](https://github.com/neo4j/neo4j/stargazers)  
  Flagship open-source native property graph database featuring ACID transactions, the declarative Cypher query language, built-in HNSW vector search, and APOC graph procedures.

- **[ArangoDB (`arangodb/arangodb`)](https://github.com/arangodb/arangodb)** [![GitHub_Stars](https://img.shields.io/github/stars/arangodb/arangodb?style=social&color=white)](https://github.com/arangodb/arangodb/stargazers)  
  Native multi-model open-source database combining graph, document, and key-value data models with a unified AQL query language and built-in GraphRAG/vector capabilities.

- **[NebulaGraph (`vesoft-inc/nebula`)](https://github.com/vesoft-inc/nebula)** [![GitHub_Stars](https://img.shields.io/github/stars/vesoft-inc/nebula?style=social&color=white)](https://github.com/vesoft-inc/nebula/stargazers)  
  Distributed, cloud-native open-source graph database built in C++ capable of hosting super-large graphs with hundreds of billions of vertices and trillions of edges at millisecond latency.

- **[FalkorDB (`FalkorDB/FalkorDB`)](https://github.com/FalkorDB/FalkorDB)** [![GitHub_Stars](https://img.shields.io/github/stars/FalkorDB/FalkorDB?style=social&color=white)](https://github.com/FalkorDB/FalkorDB/stargazers)  
  Low-latency open-source property graph database using sparse adjacency matrices and linear algebra (GraphBLAS) engineered specifically for high-speed GraphRAG knowledge retrieval.

- **[JanusGraph (`JanusGraph/janusgraph`)](https://github.com/JanusGraph/janusgraph)** [![GitHub_Stars](https://img.shields.io/github/stars/JanusGraph/janusgraph?style=social&color=white)](https://github.com/JanusGraph/janusgraph/stargazers)  
  Scalable open-source distributed graph database optimized for storing and querying graphs with hundreds of billions of vertices and edges across multi-machine clusters (Cassandra, HBase, ScyllaDB).

- **[Neo4j LLM Graph Builder (`neo4j-labs/llm-graph-builder`)](https://github.com/neo4j-labs/llm-graph-builder)** [![GitHub_Stars](https://img.shields.io/github/stars/neo4j-labs/llm-graph-builder?style=social&color=white)](https://github.com/neo4j-labs/llm-graph-builder/stargazers)  
  Open-source application turning unstructured PDFs, docs, and web pages into structured Neo4j knowledge graphs using LLMs, entity extraction, and GraphRAG chat.

- **[Apache AGE (`apache/age`)](https://github.com/apache/age)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/age?style=social&color=white)](https://github.com/apache/age/stargazers)  
  Open-source PostgreSQL extension adding openCypher property graph storage and multi-hop traversal queries directly alongside relational SQL tables and `pgvector` embeddings.

- **[Memgraph (`memgraph/memgraph`)](https://github.com/memgraph/memgraph)** [![GitHub_Stars](https://img.shields.io/github/stars/memgraph/memgraph?style=social&color=white)](https://github.com/memgraph/memgraph/stargazers)  
  Ultra-fast, in-memory open-source property graph database written in C++ supporting openCypher, streaming ingestion from Kafka/Redpanda, and real-time MAGE graph algorithms.

- **[Kuzu (`kuzudb/kuzu`)](https://github.com/kuzudb/kuzu)** [![GitHub_Stars](https://img.shields.io/github/stars/kuzudb/kuzu?style=social&color=white)](https://github.com/kuzudb/kuzu/stargazers)  
  Embeddable, ultra-fast open-source property graph database written in C++ ("the DuckDB of graph databases") supporting Cypher and vectorized execution.

- **[TerminusDB (`terminusdb/terminusdb`)](https://github.com/terminusdb/terminusdb)** [![GitHub_Stars](https://img.shields.io/github/stars/terminusdb/terminusdb?style=social&color=white)](https://github.com/terminusdb/terminusdb/stargazers)  
  Open-source, Git-like versioned knowledge graph and document database written in Rust and Prolog supporting branching, merging, diffing, and strict schema validation.

- **[Oxigraph (`oxigraph/oxigraph`)](https://github.com/oxigraph/oxigraph)** [![GitHub_Stars](https://img.shields.io/github/stars/oxigraph/oxigraph?style=social&color=white)](https://github.com/oxigraph/oxigraph/stargazers)  
  Modern, lightweight open-source RDF triple store and SPARQL 1.1 graph database written in Rust backed by RocksDB with Python, JavaScript/Wasm, and CLI bindings.

- **[Apache Jena (`apache/jena`)](https://github.com/apache/jena)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/jena?style=social&color=white)](https://github.com/apache/jena/stargazers)  
  Industry-standard open-source Java framework for building Semantic Web and Linked Data applications—featuring the TDB2 triple store, Fuseki SPARQL server, and OWL/RDFS reasoners.

- **[OpenLink Virtuoso (`openlink/virtuoso-opensource`)](https://github.com/openlink/virtuoso-opensource)** [![GitHub_Stars](https://img.shields.io/github/stars/openlink/virtuoso-opensource?style=social&color=white)](https://github.com/openlink/virtuoso-opensource/stargazers)  
  High-performance open-source hybrid multi-model database and RDF quad store powering DBpedia and large-scale enterprise Linked Data SPARQL endpoints.

---

## 🤝 How to Contribute

Contributions are welcome! Open a Pull Request to add or update entries. Please keep descriptions factual, include official links, and follow the existing formatting.

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Enterprise-Knowledge-Graph&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Enterprise-Knowledge-Graph&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Enterprise Knowledge Graph**! If you find this list helpful, please consider:
- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing new tools or updates
- 📢 **Sharing** it with your network
- ☕ **Buying a coffee** via the [GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007)

---

## ⚠️ Disclaimer

Pricing, valuations, and GitHub Stars_Counts are point-in-time estimates (December 2026) compiled from public sources and may change. Always verify current pricing and licensing on the respective vendor's official website.
