# Awesome-Enterprise-Knowledge-Graph

## Top Enterprise Knowledge Graph Ecosystem



**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  

*Focused on Native Property Graph & RDF/SPARQL Triple-Store Databases, Semantic Ontologies, GraphRAG & AI Knowledge Engines, Enterprise Knowledge Search & Graph Visualization*  

**Last updated: December 2026**



This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Enterprise Knowledge Graphs**. These graph databases, semantic ontology engines, and GraphRAG platforms model complex multi-hop relationships across corporate entities, documents, people, and operational systems—enabling semantic reasoning, automated entity extraction, Graph-enhanced Retrieval-Augmented Generation (GraphRAG), fraud/supply-chain link analysis, and permission-aware enterprise knowledge discovery.



**Examples** include Palantir Foundry Ontology (Knowledge Graph), Neo4j AuraDB, Stardog, Amazon Neptune, TigerGraph, Ontotext GraphDB, Metaphor (Exa), Diffbot, Glean, and Guru (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, native property graph databases (Neo4j Community, Memgraph, Apache AGE, NebulaGraph, TerminusDB, FalkorDB), RDF/SPARQL semantic triple stores (Apache Jena, Oxigraph, Blazegraph, Virtuoso), GraphRAG & entity-extraction pipelines (Microsoft GraphRAG, LightRAG, Cognee), and enterprise knowledge portals (Onyx/Danswer, Outline) — ideal for knowledge engineers, AI/GraphRAG architects, data scientists, and enterprise ontologists.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Platform | Description | Starting Paid Pricing | Free Tier / Trial Limits |
| :--- | :--- | :--- | :--- |
| **[Palantir Foundry Ontology (Enterprise Knowledge Graph)](https://palantir.com)** | Enterprise semantic operating layer mapping real-world organizational objects, links, actions, and operational data into a live digital twin powering analytics and AIP agents. | Enterprise contracts (AWS Marketplace pay-as-you-go / custom enterprise agreements) | **Free Developer Tier (forever):** Up to 5 users, ~50–60 Ontology object/action types, throttled compute/API throughput (no credit card required). |
| **[Neo4j AuraDB](https://neo4j.com)** | Fully managed cloud native property graph database featuring Cypher querying, Graph Data Science algorithms, native vector indexes, and automated multi-region scaling. | **AuraDB Professional:** Starts at **$65/GB/month** (pay-as-you-go RAM sizing, 1 GB–128 GB) | **Free Forever Tier:** 1 instance, up to 200,000 nodes, 400,000 relationships, 1 GB storage; auto-pauses after 3 days of no writes (deleted after 30 days paused). |
| **[Stardog](https://stardog.com)** | Enterprise Knowledge Graph platform uniting RDF/OWL semantic reasoning, virtualized data fabric querying across SQL/NoSQL sources, and Voicebox LLM integration. | **Stardog Essentials / Enterprise:** Custom quote or AWS Marketplace consumption pricing | **Free Cloud Tier (forever):** 1 shared-cloud instance, up to 1 million stored edges, 3 databases, 3 Voicebox databases; **30-day free trial** on AWS Marketplace Enterprise. |
| **[Amazon Neptune](https://amazon.com)** | Fully managed AWS graph database service supporting both Property Graph (openCypher, Gremlin) and W3C RDF (SPARQL) models alongside Neptune Analytics for in-memory graph science. | **Neptune Serverless:** Starts at 1 NCU (~**$80/month** baseline); Provisioned `db.t3.medium`/`db.t4g.medium` (~**$250+/month**) | **30-day Free Trial (new users):** Up to 750 hours of `db.t3.medium` or `db.t4g.medium`, 10 million I/O requests, 1 GB database storage, and 1 GB backup storage. |
| **[TigerGraph Cloud](https://tigergraph.com)** | Distributed, native parallel graph database and analytics platform engineered for real-time deep-link traversal, GSQL queries, and large-scale enterprise entity resolution. | **TigerGraph Savanna:** Consumption-based above free tier; Community Edition self-hosted is free up to 300 GB | **Free Cloud Tier (forever):** Up to TG-4 (32 vCPUs / 256 GB RAM max), 1 Read/Write + 2 Read-Only workspaces, 1 manual backup; auto-stops after 1 hr inactivity (terminated after 7 days). |
| **[Ontotext GraphDB](https://ontotext.com)** | Enterprise semantic graph database compliant with W3C RDF and SPARQL standards featuring OWL inference reasoning, text mining, and Talk to Your Graph LLM capabilities. | **Standard / Enterprise Edition:** Per-server-CPU-core licensing (quote-based) | **GraphDB Free (forever):** Unlimited RDF statements/storage, capped at **2 concurrent database queries** at any time (requires free license). |
| **[Exa (formerly Metaphor)](https://exa.ai)** | Neural search and semantic web knowledge graph API trained to retrieve, structure, and synthesize deep web entities and research documents for AI agents. | **Developer Plan:** Pay-as-you-go starting at **$5 minimum** prepaid credits ($4/1K Lite searches, $7/1K Auto searches) | **Starter Plan (free forever):** **$10/month** in free API credits (resets monthly, no rollover), 10 QPS, 50 active agent runs, plus $10 one-time onboarding bonus. |
| **[Diffbot Knowledge Graph](https://diffbot.com)** | AI-constructed global knowledge graph continuously crawling and structuring billions of web entities (organizations, people, articles, products) into queryable graph APIs. | **Startup Plan:** Starts at **$299/month** (overages ~$0.001/credit) | **Free Plan (forever):** **10,000 credits/month** (1 credit/page extract, 25 credits/KG entity export or enhance), 1 concurrency thread, no credit card required. |
| **[Glean](https://glean.com)** | Enterprise AI work assistant and knowledge graph indexing 100+ workplace SaaS apps, people relationships, and activity signals to deliver permission-aware answers. | **Enterprise Flex / Core:** Reportedly **$50–$75/user/month** (quote-based) | **No free tier or self-serve trial:** Evaluated via sales-led **30–90 day Proof of Concept (POC)** (typically a paid engagement). |
| **[Guru](https://getguru.com)** | AI-powered enterprise knowledge management and wiki platform verifying organizational knowledge cards and surfacing contextual answers inside Slack, Teams, and browsers. | **Custom Enterprise:** Quote-based (last public self-serve rate was **$25/user/month** billed annually or **$30/user/month** monthly) | **No free tier or self-serve trial:** Evaluated via sales-led demo / custom pilot scoped with their team. |



## Open-Source GitHub Projects



- **[Neo4j Community Edition (`neo4j/neo4j`)](https://github.com)**  

  Flagship open-source native property graph database featuring ACID transactions, the declarative Cypher query language, built-in HNSW vector search, and APOC graph procedures.



- **[Memgraph (`memgraph/memgraph`)](https://github.com)**  

  Ultra-fast, in-memory open-source property graph database written in C++ supporting openCypher, streaming ingestion from Kafka/Redpanda, and real-time MAGE graph algorithms.



- **[Apache AGE (`apache/age`)](https://github.com)**  

  Open-source PostgreSQL extension adding openCypher property graph storage and multi-hop traversal queries directly alongside relational SQL tables and `pgvector` embeddings.



- **[FalkorDB (`FalkorDB/FalkorDB`)](https://github.com)**  

  Low-latency open-source property graph database using sparse adjacency matrices and linear algebra (GraphBLAS) engineered specifically for high-speed GraphRAG knowledge retrieval.



- **[NebulaGraph (`vesoft-inc/nebula`)](https://github.com)**  

  Distributed, cloud-native open-source graph database built in C++ capable of hosting super-large graphs with hundreds of billions of vertices and trillions of edges at millisecond latency.



- **[TerminusDB (`terminusdb/terminusdb`)](https://github.com)**  

  Open-source, Git-like versioned knowledge graph and document database written in Rust and Prolog supporting branching, merging, diffing, and strict schema validation.



- **[Apache Jena (`apache/jena`)](https://github.com)**  

  Industry-standard open-source Java framework for building Semantic Web and Linked Data applications—featuring the TDB2 triple store, Fuseki SPARQL server, and OWL/RDFS reasoners.



- **[Oxigraph (`oxigraph/oxigraph`)](https://github.com)**  

  Modern, lightweight open-source RDF triple store and SPARQL 1.1 graph database written in Rust backed by RocksDB with Python, JavaScript/Wasm, and CLI bindings.



- **[OpenLink Virtuoso (`openlink/virtuoso-opensource`)](https://github.com)**  

  High-performance open-source hybrid multi-model database and RDF quad store powering DBpedia and large-scale enterprise Linked Data SPARQL endpoints.



- **[Microsoft GraphRAG (`microsoft/graphrag`)](https://github.com)**  

  Pioneering open-source modular graph-based Retrieval-Augmented Generation system that extracts entities, relationships, and hierarchical community summaries from unstructured enterprise text.



- **[LightRAG (`HKUDS/LightRAG`)](https://github.com)**  

  Fast, incremental open-source GraphRAG framework combining dual-level (low-level entity and high-level theme) knowledge graph retrieval with vector search at a fraction of token costs.



- **[Cognee (`topoteretes/cognee`)](https://github.com)**  

  Developer-friendly open-source AI memory and knowledge graph engine in Python transforming documents, conversations, and structured data into interconnected graph + vector stores.



- **[Graphiti (`getzep/graphiti`)](https://github.com)**  

  Open-source framework for building temporally aware, real-time knowledge graphs for AI agents—continuously tracking how facts and relationships evolve over time.



- **[Onyx / Danswer (`onyx-dot-app/onyx`)](https://github.com)**  

  Premier open-source enterprise knowledge assistant and Glean alternative connecting 40+ workplace tools (Slack, Drive, Confluence, Jira, GitHub) with strict document-level RBAC.



- **[Outline (`outline/outline`)](https://github.com)**  

  Fast, collaborative open-source team wiki and knowledge base (Guru/Notion alternative) featuring nested collections, backlinks, SSO authentication, and instant full-text search.



- **[ArangoDB (`arangodb/arangodb`)](https://github.com)**  

  Scalable open-source multi-model database natively uniting property graphs, JSON documents, and key-value stores under a single declarative query language (AQL).



- **[SurrealDB (`surrealdb/surrealdb`)](https://github.com)**  

  Modern multi-model open-source database written in Rust uniting relational tables, schemafull documents, native graph relations, and real-time live queries.



- **[Dgraph (`dgraph-io/dgraph`)](https://github.com)**  

  Distributed, horizontally scalable open-source GraphQL-native graph database engineered in Go for low-latency deep traversals and multi-shard transactions.



- **[Cytoscape.js (`cytoscape/cytoscape.js`) & Sigma.js (`jacomyal/sigma.js`)](https://github.com)**  

  Industry-standard open-source WebGL and Canvas JavaScript libraries for rendering and exploring massive interactive enterprise knowledge graphs in the browser.



- **[Apache TinkerPop (`apache/tinkerpop`)](https://github.com)**  

  Vendor-agnostic open-source graph computing framework providing the Gremlin graph traversal language and JanusGraph interoperability across distributed storage backends.



### Additional Strong Open-Source Options



- **[JanusGraph (`JanusGraph/janusgraph`)](https://github.com)** — Scalable open-source distributed graph database backed by Cassandra, ScyllaDB, or HBase with Elasticsearch/OpenSearch indexing.

- **[Kuzu (`kuzudb/kuzu`)](https://github.com)** — Embeddable, ultra-fast open-source property graph database written in C++ ("the DuckDB of graph databases") supporting Cypher and vectorized execution.
