# Željko Popov — Knowledge Graph & Ontology Portfolio

Knowledge Graph & Ontology Engineering focused on executable W3C/OMG semantics: **OWL 2 DL** (with punning & BFO 2020), **SKOS**, **SHACL / SHACL-SPARQL**, **SPARQL 1.1**, **DMN 1.3**, **Ontop OBDA**, **PROV-O**, and deterministic verification pipelines (**Python**, **Oxigraph**, **Ontotext GraphDB**, **GitHub Actions CI**).

- **LinkedIn:** [linkedin.com/in/neurozeljko](https://www.linkedin.com/in/neurozeljko)
- **SAP BTP & Integration Companion (35 blueprints):** [github.com/neurozeljko](https://github.com/neurozeljko)
- **Engagement Format:** Async, deliverables-based semantic modeling, ontology engineering & AI governance (EU/DACH, UK, US).

---

## Featured Public Repositories

| Repository | Core Semantics, Reasoning & Stack | Domain & Focus |
| :--- | :--- | :--- |
| **[`agentic-knowledge-reasoning-platform`](https://github.com/neurozeljko-kg/agentic-knowledge-reasoning-platform)** | OWL 2 DL + Punning, SKOS (`@en`/`@de`), SHACL / SHACL-SPARQL (`SH-01`–`SH-12`), DMN 1.3 (`FIRST`), N-Quads (4 named graphs), 25 SPARQL 1.1 CQs, FastAPI, MCP, 6-stage CI (`riot`, `ROBOT/HermiT`, `pyshacl`, `Oxigraph`, `pytest`) | Multi-tenant neuro-symbolic governance & pre-action control plane for AI agents |
| **[`08-cross-border-logistics-trade-kg`](https://github.com/neurozeljko-kg/08-cross-border-logistics-trade-kg)** | OWL 2 DL, 6-language SKOS, W3C SHACL, SAP S/4HANA IDoc, UN/EDIFACT, Ontotext GraphDB, SPARQL 1.1, Python (`rdflib`, `pyshacl`, `pytest`) | Cross-border logistics, customs clearance & B2B retail onboarding |
| **[`11-automotive-physical-ai-agentic-ontology`](https://github.com/neurozeljko-kg/11-automotive-physical-ai-agentic-ontology)** | Modular OWL 2, BFO 2020 / IOF / DnS, 4D bitemporal BOM, RDF-star, ODRL 2.2, SHACL-AF, Ontop OBDA, `pytest` CI (Python) | Automotive Physical AI fleets, multi-tier supply-chain traceability, EU Battery Passport & UN R155/R156 |
<!--
| **[`capital-markets-fibo-dual-kg`](https://github.com/neurozeljko-kg/capital-markets-fibo-dual-kg)** | FIBO MIREOT, R2RML / YARRRML, SWRL, SHACL, Oxigraph (SPARQL 1.1) + Neo4j (Cypher) dual-store parity, unstructured covenant extraction | Capital markets UBO ownership, credit exposure & covenant breach detection |
-->

*Each public repository targets a distinct domain with executable code, schemas, and automated verification rather than documentation-only prototypes.*

---

## Core Engineering Coverage (Backed by Public Code)

| Area | Standards, Engines & Tooling | Applied Focus |
| :--- | :--- | :--- |
| **Ontology & Metamodeling** | OWL 2 DL, OWL 2 Punning, BFO 2020, IOF, DnS, MIREOT alignment, `catalog-v001.xml` | Disjointness, property chains, irreflexive/asymmetric axioms, offline import resolution, class-level stewardship |
| **Taxonomies & Provenance** | SKOS (multilingual `@en`/`@de` and 6-language schemes), PROV-O, RDF-star, `gist`, Dublin Core | Controlled vocabulary alignment without `owl:sameAs` collapse, source citations, bi-temporal lifecycles |
| **Closed-World Validation & Policy** | SHACL Core, SHACL-SPARQL, SHACL-AF, OMG DMN 1.3 (`FIRST`), ODRL 2.2 | Pre-action guardrails, isolation audits, deontic conflict detection, deterministic human-in-the-loop escalation |
| **Querying, Stores & Virtualization** | SPARQL 1.1, N-Quads named-graph partitioning, Ontotext GraphDB 11.5.3, Oxigraph, Ontop OBDA | Zero-leak tenant isolation, competency query suites, ERP/SQL-to-RDF integration (`SAP IDoc`, `UN/EDIFACT`) |
| **Verification & Agent Delivery** | Python (`rdflib`, `pyshacl`, `pytest`, `pydantic`, `FastAPI`, `MCP`), Apache Jena `riot`, `ROBOT` / `HermiT`, Docker Compose, GitHub Actions | Negative OWL/SHACL fixtures, golden evaluation suites, AI Data Readiness Gates, automated evidence reports |

---

## In Development

- **`capital-markets-fibo-dual-kg`** — Capital markets financial KG combining a MIREOT FIBO subset, W3C R2RML/YARRRML SQL ingestion, unstructured credit covenant extraction behind a SHACL gate, SWRL risk rules, and tested SPARQL 1.1 vs. Neo4j Cypher parity (`25/25` queries).

---

## Cross-Portfolio Note

For enterprise ERP integration work (SAP S/4HANA Clean Core, CPI, Event Mesh, Groovy/Spock TDD), see **[github.com/neurozeljko](https://github.com/neurozeljko)**.
