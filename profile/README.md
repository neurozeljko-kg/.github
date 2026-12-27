# Željko Popov — Knowledge Graph & Ontology Portfolio

Knowledge Graph & Ontology Engineering focused on executable W3C/OMG and EDM Council semantics: **OWL 2 DL** (punning, BFO 2020 & **FIBO MIREOT**), **SKOS**, **SWRL**, **SHACL / SHACL-SPARQL**, **SPARQL 1.1**, **Cypher**, **DMN 1.3**, **R2RML / YARRRML**, **Ontop OBDA**, **PROV-O**, and deterministic verification pipelines (**Python**, **DuckDB**, **Oxigraph**, **Ontotext GraphDB**, **Neo4j 5 / Aura**, **GitHub Actions CI**).

- **LinkedIn:** [linkedin.com/in/neurozeljko](https://www.linkedin.com/in/neurozeljko)
- **SAP BTP & Integration Companion (35 blueprints):** [github.com/neurozeljko](https://github.com/neurozeljko)
- **Engagement Format:** Async, deliverables-based semantic modeling, ontology engineering & AI governance (EU/DACH, UK, US).

---

## Featured Public Repositories

| Repository | Core Semantics, Reasoning & Stack | Domain & Focus |
| :--- | :--- | :--- |
| **[`capital-markets-fibo-dual-kg`](https://github.com/neurozeljko-kg/capital-markets-fibo-dual-kg)** | FIBO MIREOT (`35` classes / `25` properties), OWL 2 DL (`Protégé`/`HermiT`), DuckDB/Parquet Medallion Lakehouse, two-stage ER/MDM (`0` `owl:sameAs`), R2RML / YARRRML / Stardog SMS2, SKOS (`@en`/`@de`), `7` DL-safe SWRL rules, SHACL / SHACL-SPARQL (`FIN-01`–`FIN-12`), `pySHACL` covenant gate, GraphDB 11.5.3 / Oxigraph (`SPARQL 1.1`) + Neo4j 5 / Aura (`Cypher`) `25/25` live parity, Hybrid GraphRAG, AWS Neptune CSV, FastAPI, 6-stage CI | Capital markets multi-layer UBO ownership, EUR credit exposure, sanction contagion, circular shareholding audits, covenant breach detection & MDM governance |
| **[`agentic-knowledge-reasoning-platform`](https://github.com/neurozeljko-kg/agentic-knowledge-reasoning-platform)** | OWL 2 DL + Punning, SKOS (`@en`/`@de`), SHACL / SHACL-SPARQL (`SH-01`–`SH-12`), DMN 1.3 (`FIRST`), N-Quads (4 named graphs), 25 SPARQL 1.1 CQs, FastAPI, MCP, 6-stage CI (`riot`, `ROBOT/HermiT`, `pyshacl`, `Oxigraph`, `pytest`) | Multi-tenant neuro-symbolic governance & pre-action control plane for AI agents |
| **[`cross-border-logistics-trade-kg`](https://github.com/neurozeljko-kg/08-cross-border-logistics-trade-kg)** | OWL 2 DL, 6-language SKOS, W3C SHACL, SAP S/4HANA IDoc, UN/EDIFACT, Ontotext GraphDB, SPARQL 1.1, Python (`rdflib`, `pyshacl`, `pytest`) | Cross-border logistics, customs clearance & B2B retail onboarding |
| **[`automotive-physical-ai-agentic-ontology`](https://github.com/neurozeljko-kg/11-automotive-physical-ai-agentic-ontology)** | Modular OWL 2, BFO 2020 / IOF / DnS, 4D bitemporal BOM, RDF-star, ODRL 2.2, SHACL-AF, Ontop OBDA, `pytest` CI (Python) | Automotive Physical AI fleets, multi-tier supply-chain traceability, EU Battery Passport & UN R155/R156 |

*Each public repository targets a distinct domain with executable code, schemas, and automated verification rather than documentation-only prototypes.*

---

## Core Engineering Coverage (Backed by Public Code)

| Area | Standards, Engines & Tooling | Applied Focus |
| :--- | :--- | :--- |
| **Ontology & Metamodeling** | OWL 2 DL, OWL 2 Punning, FIBO (MIREOT), BFO 2020, IOF, DnS, `catalog-v001.xml` | Entity-vs-Role pattern, n-ary temporal ownership, disjointness, property chains, irreflexive/functional axioms, offline import resolution |
| **Taxonomies & Provenance** | SKOS (bilingual `@en`/`@de` and 6-language schemes), PROV-O, RDF-star, `schema.org`, `gist`, Dublin Core | Controlled vocabulary alignment without `owl:sameAs` collapse, source lineage, `MDMConflictRecord` auditing, bi-temporal lifecycles |
| **Reasoning, Validation & Policy** | DL-safe SWRL, SHACL Core, SHACL-SPARQL, SHACL-AF, OMG DMN 1.3 (`FIRST`), ODRL 2.2 | Pre-write covenant gates (`pySHACL`), sanction contagion & breach propagation, cycle/quarantine isolation, deontic conflict handling |
| **Dual-Store Querying & Virtualization** | SPARQL 1.1, Cypher, N-Quads partitioning, GraphDB 11.5.3, Oxigraph, Neo4j 5 / Aura, Ontop OBDA, R2RML / YARRRML / Stardog SMS2, AWS Neptune CSV | Zero-leak tenant and graph-scope isolation, exact ordered `SPARQL == Cypher` parity suites, ERP/SQL-to-RDF integration (`SAP IDoc`, `UN/EDIFACT`) |
| **Lakehouse, ER/MDM & Hybrid GraphRAG** | DuckDB / Parquet (Bronze–Silver–Gold), deterministic LEI/BIC + Monge-Elkan / Soft Jaccard matching, priority survivorship, ontology-guided GraphRAG | Quarantine splitting, cross-source conflict resolution, multi-hop retrieval with URI provenance over partitioned graphs |
| **Verification & Agent Delivery** | Python (`rdflib`, `pyshacl`, `pytest`, `pydantic`, `FastAPI`, `MCP`), Apache Jena `riot`, `ROBOT` / `HermiT`, Docker Compose, GitHub Actions | Negative OWL/SHACL fixtures, golden evaluation suites, AI Data Readiness & KG Freshness Gates, automated evidence reports |

---

## Verified Live-Engine Evidence

- **[`capital-markets-fibo-dual-kg`](https://github.com/neurozeljko-kg/capital-markets-fibo-dual-kg)** ([CI Run #2](https://github.com/neurozeljko-kg/capital-markets-fibo-dual-kg/actions/workflows/ci.yml)): Live screenshots from **Protégé + HermiT**, **Ontotext GraphDB 11.5.3**, and **Neo4j AuraDB Free** paired with a green 6-stage CI pipeline (`Neo4j 5.26.35` + `Oxigraph`), `25/25` exact ordered SPARQL/Cypher parity, `12/12` isolated SHACL shape checks, `7/7` generated reports, and `pytest` (`6/6`, `12.99s`). ER (`P=1.0 / R=1.0 / F1=1.0`) and Hybrid GraphRAG (`100.0%` vs. `18.4%` vector-only mean fact recall) are measured over curated synthetic benchmark corpora.

---

## Cross-Portfolio Note

For enterprise ERP integration work (SAP S/4HANA Clean Core, CPI, Event Mesh, Groovy/Spock TDD), see **[github.com/neurozeljko](https://github.com/neurozeljko)**.
