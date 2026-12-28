<div align="center">

# Željko Popov
### Knowledge Graph & Ontology Engineering Portfolio

*Executable **W3C · OMG · ISO · EDM Council** semantics — from formal OWL 2 DL/EL axioms and dual-store parity to semantic layers, FAIR governance, and automated CI evidence.*

<p>
  <img src="https://img.shields.io/badge/OWL_2-DL_%26_EL-1f6feb?style=flat-square" alt="OWL 2 DL & EL" />
  <img src="https://img.shields.io/badge/Upper_Ontologies-BFO_2020_%C2%B7_FIBO_%C2%B7_CCO-0f766e?style=flat-square" alt="BFO 2020 FIBO CCO" />
  <img src="https://img.shields.io/badge/Validation-SHACL_%C2%B7_ShEx_%C2%B7_SWRL-2ea043?style=flat-square" alt="SHACL ShEx SWRL" />
  <img src="https://img.shields.io/badge/Dual--Store-SPARQL_1.1_%C2%B7_Cypher-8957e5?style=flat-square" alt="SPARQL 1.1 Cypher" />
  <img src="https://img.shields.io/badge/Governance-FAIR_%C2%B7_DCAT_3_%C2%B7_SKOS--XL-0969da?style=flat-square" alt="FAIR DCAT 3 SKOS-XL" />
  <img src="https://img.shields.io/badge/Serving_%26_Agents-FastAPI_%C2%B7_GraphQL_%C2%B7_MCP-6e7781?style=flat-square" alt="FastAPI GraphQL MCP" />
  <img src="https://img.shields.io/badge/Enterprise_ERP-SAP_S%2F4HANA_%C2%B7_IDoc-1d4ed8?style=flat-square" alt="SAP S/4HANA IDoc" />
  <a href="https://github.com/neurozeljko-kg/hcls-bfo-cco-semantic-mesh/actions/workflows/ontoops-ci.yml">
    <img src="https://github.com/neurozeljko-kg/hcls-bfo-cco-semantic-mesh/actions/workflows/ontoops-ci.yml/badge.svg" alt="HCLS OntoOps CI" />
  </a>
</p>

<p>
  <a href="#featured-public-repositories">Repositories</a> ·
  <a href="#semantic-architecture-map">Architecture Map</a> ·
  <a href="#core-engineering-coverage">Core Coverage</a> ·
  <a href="#verified-live-engine-evidence">Live Evidence</a> ·
  <a href="#cross-portfolio-note">SAP Companion</a>
</p>

</div>

---

## Featured Public Repositories

Each repository targets a distinct industrial domain with executable schemas, negative test fixtures, and automated verification rather than documentation-only prototypes.

| Repository & Domain | Core Semantics, Reasoning & Stack | Applied Focus |
| :--- | :--- | :--- |
| **[`hcls-bfo-cco-semantic-mesh`](https://github.com/neurozeljko-kg/hcls-bfo-cco-semantic-mesh)**<br>*Healthcare & Life Sciences* | **BFO 2020**, **CCO**, **OWL 2 EL** (`v1.0.0 → v2.0.0` non-breaking migration, offline OASIS catalogs, PIDs), **SKOS-XL** (`@en`/`@de`), **DCAT 3**, **PROV-O**, **SHACL / SHACL-SPARQL** (`15/15` isolated), **ShEx** (`5/5` edge cases), **Delta Lake**, **Neo4j LPG snapshot**, single-source registry (**JSON Schema 2020-12**, **JSON-LD 1.1**, **OpenAPI 3.1**, **AsyncAPI 3.0**, **UML 2.5 XMI**, **ODCS v3**, **ODPS**, **Metaphacts**), **OntoOps Drift Gate**, **dbt MetricFlow** / DuckDB / Snowflake / SPARQL parity (`6/6` KPIs, `Δ=0`), **OpenLineage**, **Collibra** / **OpenMetadata** / **DataHub**, read-only **NL2Query** sandbox, **FAIR** (`16/16 = 100.0%`), **FastAPI** + **Strawberry GraphQL**, `25` SPARQL + `15` Cypher + `16/16` RDF==LPG parity, **GitHub Actions CI** (`53 passed`) | Clinical trial eligibility & OWA assertions (FHIR R5), pharmacovigilance NLP triage, commercial pharma (`ISO IDMP`/`NDC`/`TRx`/`NRx`/claims/`HIPAA`), CMC manufacturing (`ISA-88`/`Allotrope`/`QUDT`/`21 CFR Part 11` GxP) & EU MDR / ISO 13485 MedTech PMS |
| **[`capital-markets-fibo-dual-kg`](https://github.com/neurozeljko-kg/capital-markets-fibo-dual-kg)**<br>*Capital Markets & Banking* | **FIBO MIREOT** (`35` classes / `25` properties), **OWL 2 DL** (Protégé/HermiT), **DuckDB/Parquet** Medallion Lakehouse, two-stage ER/MDM (`0 owl:sameAs`), **R2RML / YARRRML / Stardog SMS2**, **SKOS** (`@en`/`@de`), `7` DL-safe **SWRL** rules, **SHACL / SHACL-SPARQL** (`FIN-01`–`FIN-12`), `pySHACL` covenant gate, **GraphDB 11.5.3 / Oxigraph** (SPARQL 1.1) + **Neo4j 5 / Aura** (Cypher) `25/25` live parity, **Hybrid GraphRAG**, **AWS Neptune CSV**, **FastAPI**, `6`-stage CI | Multi-layer UBO ownership, EUR credit exposure, sanction contagion, circular shareholding audits, covenant breach detection & MDM governance |
| **[`agentic-knowledge-reasoning-platform`](https://github.com/neurozeljko-kg/agentic-knowledge-reasoning-platform)**<br>*AI Agent Governance* | **OWL 2 DL + Punning**, **SKOS** (`@en`/`@de`), **SHACL / SHACL-SPARQL** (`SH-01`–`SH-12`), **DMN 1.3** (`FIRST`), **N-Quads** (`4` named graphs), `25` SPARQL 1.1 CQs, **FastAPI**, **MCP**, `6`-stage CI (`riot`, `ROBOT`/`HermiT`, `pyshacl`, Oxigraph, `pytest`) | Multi-tenant neuro-symbolic governance & pre-action control plane for AI agents |
| **[`cross-border-logistics-trade-kg`](https://github.com/neurozeljko-kg/cross-border-logistics-trade-kg)**<br>*Logistics & Enterprise Trade* | **OWL 2 DL**, `6`-language **SKOS**, **W3C SHACL**, **SAP S/4HANA IDoc**, **UN/EDIFACT**, **Ontotext GraphDB**, **SPARQL 1.1**, Python (`rdflib`, `pyshacl`, `pytest`) | Cross-border logistics, customs clearance & enterprise retail onboarding |
| **[`automotive-physical-ai-agentic-ontology`](https://github.com/neurozeljko-kg/automotive-physical-ai-agentic-ontology)**<br>*Automotive & Physical AI* | Modular **OWL 2**, **BFO 2020 / IOF / DnS**, 4D bitemporal BOM, **RDF-star**, **ODRL 2.2**, **SHACL-AF**, **Ontop OBDA**, `pytest` CI (Python) | Automotive Physical AI fleets, multi-tier supply-chain traceability, EU Battery Passport & UN R155/R156 |

---

## Semantic Architecture Map

```mermaid
flowchart TB
    subgraph D["Industrial Domains (5 Public Repositories)"]
        HCLS["HCLS Semantic Mesh\nClinical · Pharma · CMC · MedTech\n(BFO 2020 · CCO · OWL 2 EL)"]
        FIN["Capital Markets Dual KG\nUBO · Exposure · Covenants\n(FIBO MIREOT · OWL 2 DL)"]
        AGT["Agentic Reasoning Platform\nPre-Action Governance\n(OWL 2 DL + Punning · DMN 1.3)"]
        LOG["Cross-Border Logistics KG\nCustoms · B2B Onboarding\n(SAP IDoc · UN/EDIFACT)"]
        AUTO["Automotive Physical AI\nSupply Chain · Battery Passport\n(BFO 2020 · IOF · DnS · ODRL)"]
    end

    subgraph S["Shared Semantic & Metamodeling Core"]
        ONT["Formal Ontologies & Offline Catalogs\nOWL 2 DL/EL · BFO 2020 · FIBO · CCO · IOF · PIDs"]
        VOC["Vocabularies, Lineage & FAIR\nSKOS / SKOS-XL · DCAT 3 · PROV-O · RDF-star · OpenLineage"]
        VAL["Reasoning & Quality Gates\nHermiT / ELK · DL-safe SWRL · SHACL / SHACL-AF · ShEx · DMN 1.3"]
    end

    subgraph P["Storage, Contracts & Semantic Layer"]
        STORE["Dual-Store Persistence\nGraphDB · Oxigraph · Neo4j 5/Aura · Delta Lake · DuckDB/Parquet"]
        REG["Single-Source Registry & Catalogs\nOpenAPI 3.1 · AsyncAPI 3.0 · JSON-LD · ODCS/ODPS · UML XMI\nMetricFlow KPIs · Collibra · OpenMetadata · DataHub"]
    end

    subgraph A["Serving, Retrieval & Automated CI"]
        API["Delivery & AI Safety\nFastAPI · Strawberry GraphQL · MCP\nHybrid GraphRAG · Read-Only NL2Query Sandbox"]
        CI["Automated Verification\nGitHub Actions · riot · ROBOT · pySHACL · PyShEx\nRDF == LPG Parity · Drift Gates · pytest"]
    end

    D --> ONT
    D --> VOC
    ONT --> VAL
    VOC --> VAL
    VAL --> STORE
    ONT --> REG
    STORE --> REG
    STORE --> API
    REG --> API
    API --> CI
    VAL --> CI
```

---

## Core Engineering Coverage

| Capability Area | Standards, Engines & Tooling | Applied Focus |
| :--- | :--- | :--- |
| **Ontology & Metamodeling** | **OWL 2 DL / EL**, OWL 2 Punning, **FIBO (MIREOT)**, **BFO 2020**, **CCO**, **IOF**, **DnS**, `catalog-v001.xml`, PID registries, `OntoOps` drift gates, SPARQL `.ru` migrations | Entity-vs-Role & OWA assertion patterns, n-ary temporal ownership, disjointness proofs, property chains, irreflexive/functional axioms, backward-compatible `v1 → v2` evolution, offline import resolution |
| **Taxonomies, Provenance & FAIR** | **SKOS** (`@en`/`@de` & `6`-language schemes), **SKOS-XL**, **DCAT 3**, **PROV-O**, **RDF-star**, `schema.org`, `gist`, Dublin Core, **HL7 FHIR R5**, **ISO IDMP** (`MPID`/`PhPID`), `MeSH` | Controlled vocabulary alignment without `owl:sameAs` collapse, source lineage, `MDMConflictRecord` auditing, bi-temporal lifecycles, programmatic **FAIR** maturity scoring (`16/16 = 100.0%`) |
| **Reasoning, Validation & Policy** | **HermiT / ELK**, DL-safe **SWRL**, **SHACL Core**, **SHACL-SPARQL**, **SHACL-AF**, **ShEx**, **OMG DMN 1.3** (`FIRST`), **ODRL 2.2**, **ISA-88 / Allotrope / QUDT**, **21 CFR Part 11**, **EU MDR / ISO 13485**, **HIPAA** | Pre-write covenant & GxP gates (`pySHACL` / `PyShEx`), sanction contagion & breach propagation, quarantine isolation, low-confidence NLP triage, deontic & privacy policy enforcement |
| **Dual-Store Querying, Contracts & Virtualization** | **SPARQL 1.1**, **Cypher**, N-Quads partitioning, **GraphDB 11.5.3**, **Oxigraph**, **Neo4j 5 / Aura**, **Ontop OBDA**, **R2RML / YARRRML / Stardog SMS2**, **AWS Neptune CSV**, **JSON Schema 2020-12**, **JSON-LD 1.1**, **OpenAPI 3.1**, **AsyncAPI 3.0**, **UML 2.5 XMI**, **ODCS v3 / ODPS**, **Metaphacts** | Zero-leak tenant & graph-scope isolation, exact ordered `SPARQL == Cypher` parity suites, ERP/SQL-to-RDF integration (SAP IDoc, UN/EDIFACT), single-source API/event/data-contract compilation |
| **Lakehouse, Semantic Layer, ER/MDM & GraphRAG** | **DuckDB / Parquet** (Bronze–Silver–Gold), **Delta Lake**, **dbt MetricFlow** YAML, BigQuery / Snowflake semantic views, **OpenLineage**, **Collibra**, **OpenMetadata**, **DataHub MCPs**, LEI/BIC + Monge-Elkan / Soft Jaccard ER, ontology-guided **Hybrid GraphRAG** | Cross-engine KPI parity (`SQL == SPARQL == MetricFlow`, `Δ = 0.000000`), quarantine splitting, cross-source survivorship, end-to-end lineage & catalog exports, multi-hop retrieval with URI provenance |
| **Verification, Security & Agent Delivery** | Python (`rdflib`, `pyshacl`, `PyShEx`, `pytest`, `pydantic`, **FastAPI**, **Strawberry GraphQL**, **MCP**), read-only **NL2Query** AST/IRI/label/property guards, Apache Jena `riot`, **ROBOT / HermiT**, **Docker Compose**, **GitHub Actions** | Negative OWL/SHACL/ShEx fixtures, SQL/YAML/schema drift injection tests, prompt/mutation/SSRF attack blocking, AI Data Readiness & KG Freshness Gates, automated evidence reports |

---

## Verified Live-Engine Evidence

### 1. `hcls-bfo-cco-semantic-mesh` — Protégé (`ELK`), Swagger NL2Query, GraphiQL & OntoOps CI

<p align="center">
  <a href="https://github.com/neurozeljko-kg/hcls-bfo-cco-semantic-mesh/blob/main/docs/screenshots/01_protege_v2_elk_class_hierarchy.png">
    <img src="https://raw.githubusercontent.com/neurozeljko-kg/hcls-bfo-cco-semantic-mesh/main/docs/screenshots/01_protege_v2_elk_class_hierarchy.png" width="49%" alt="Protégé v2.0.0 ELK Class Hierarchy" />
  </a>
  <a href="https://github.com/neurozeljko-kg/hcls-bfo-cco-semantic-mesh/blob/main/docs/screenshots/02_protege_owl_negative_disjoint_proof.png">
    <img src="https://raw.githubusercontent.com/neurozeljko-kg/hcls-bfo-cco-semantic-mesh/main/docs/screenshots/02_protege_owl_negative_disjoint_proof.png" width="49%" alt="Protégé OWL 2 EL Disjointness Proof" />
  </a>
  <br />
  <a href="https://github.com/neurozeljko-kg/hcls-bfo-cco-semantic-mesh/blob/main/docs/screenshots/07_fastapi_swagger_nl2query.png">
    <img src="https://raw.githubusercontent.com/neurozeljko-kg/hcls-bfo-cco-semantic-mesh/main/docs/screenshots/07_fastapi_swagger_nl2query.png" width="49%" alt="FastAPI Swagger Read-Only NL2Query" />
  </a>
  <a href="https://github.com/neurozeljko-kg/hcls-bfo-cco-semantic-mesh/blob/main/docs/screenshots/08_graphql_playground_unified_mesh.png">
    <img src="https://raw.githubusercontent.com/neurozeljko-kg/hcls-bfo-cco-semantic-mesh/main/docs/screenshots/08_graphql_playground_unified_mesh.png" width="49%" alt="Strawberry GraphiQL Unified Mesh" />
  </a>
</p>

- **[`hcls-bfo-cco-semantic-mesh`](https://github.com/neurozeljko-kg/hcls-bfo-cco-semantic-mesh) ([OntoOps CI Run #52299376873](https://github.com/neurozeljko-kg/hcls-bfo-cco-semantic-mesh/actions/runs/52299376873)):** Green end-to-end pipeline completed in **`1m 30s`** covering Phases `1`–`6` and `pytest` (**`53 passed` in `33.95s`**). Verified `v1.0.0 → v2.0.0` non-breaking migration (`6,119` / `6,313` quads), `15/15` isolated SHACL rules + `5/5` ShEx edge cases, `7` generated contracts + Metaphacts, `6/6` KPI parity (`abs_delta = 0.000000`), OpenLineage (`18` inputs / `4` outputs), Collibra (`43`), DataHub (`51` MCPs), `FAIR 100.0% (16/16)`, `8/8` blocked NL2Query attacks, `25/25` SPARQL CQs, `15/15` read-only Cypher CQs, and `16/16` RDF == Neo4j LPG snapshot parity. *(Full 9-capture gallery available in the repository README.)*

### 2. `capital-markets-fibo-dual-kg` — GraphDB 11.5.3, Neo4j AuraDB & Protégé (`HermiT`)

- **[`capital-markets-fibo-dual-kg`](https://github.com/neurozeljko-kg/capital-markets-fibo-dual-kg) (CI Run #2):** Captures live screenshots from **Protégé + HermiT**, **Ontotext GraphDB 11.5.3**, and **Neo4j AuraDB Free**, backed by a green `6`-stage CI pipeline (**Neo4j 5.26.35 + Oxigraph**), `25/25` exact ordered SPARQL/Cypher parity, `12/12` isolated SHACL shape checks, `7/7` generated reports, and `pytest` (`6/6`, `12.99s`). ER (`P=1.0 / R=1.0 / F1=1.0`) and Hybrid GraphRAG (`100.0%` vs. `18.4%` vector-only mean fact recall) are measured over curated synthetic benchmark corpora.

---

## Cross-Portfolio Note

For enterprise ERP integration work (**SAP S/4HANA Clean Core**, **CPI**, **Event Mesh**, **Groovy/Spock TDD**), see **[github.com/neurozeljko](https://github.com/neurozeljko)**.

<div align="center">
  <sub>Semantic Engineering · Async, Deliverables-Based Collaboration · <a href="https://github.com/neurozeljko">SAP BTP Companion</a></sub>
</div>
