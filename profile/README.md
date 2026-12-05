# Željko Popov — Knowledge Graph, Ontology, Taxonomy & AI Knowledge Engineering

![Focus](https://img.shields.io/badge/Domains-Knowledge_Engineering_%7C_Graph_Engineering_%7C_Ontology_%7C_Taxonomy-1E3A8A?style=for-the-badge)
![W3C Stack](https://img.shields.io/badge/W3C_Standards-OWL_2_DL%2FRL_%7C_RDF--star_%7C_SHACL_%7C_SPARQL_1.1_%7C_JSON--LD-0F766E?style=for-the-badge)
![Vocabularies](https://img.shields.io/badge/Taxonomies_%26_Upper-SKOS_%7C_BFO_2020_%7C_SNOMED_CT_%7C_ISO_IDMP_%7C_PROV--O-7C3AED?style=for-the-badge)
![Engines & AI](https://img.shields.io/badge/Engines_%26_AI-GraphDB_%7C_Neo4j_%7C_Protégé_%7C_Python_%7C_GraphRAG-0369A1?style=for-the-badge)

Applied **Knowledge Engineering, Graph Engineering, Ontology Modeling, Taxonomy Design, and AI Knowledge Representation** portfolio. The repositories below demonstrate production-grade semantic architectures built on **W3C Semantic Web** standards, combining formal **OWL 2** reasoning, **SKOS** controlled vocabularies, **SHACL** data quality and constraint validation, **RDF-star** provenance, and **GraphRAG / Neuro-Symbolic AI** grounding.

---

## Core Competencies & Semantic Technology Coverage

| Engineering Pillar | Standards, Languages & Frameworks | Tooling & Applied Implementation |
| :--- | :--- | :--- |
| **Ontology Engineering** | **OWL 2 (DL / EL / RL)**, **RDFS**, **RDF 1.1**, **BFO 2020** (Basic Formal Ontology), `schema.org`, `DCAT` | TBox/ABox modeling, `owl:equivalentClass` & property chain axioms, disjointness constraints, **Protégé**, `owlready2` |
| **Taxonomy & Controlled Vocabularies** | **SKOS**, **SKOS-XL**, **Dublin Core**, **SNOMED CT**, **ISO IDMP** (`MPID`), `ICD` / `MeSH` alignment | Hierarchical concept schemes (`skos:broader`, `skos:narrower`, `skos:related`, `skos:exactMatch`), thesauri & metadata harmonization |
| **Graph Databases & Querying** | **SPARQL 1.1**, **SPARQL-star**, **Cypher**, Property Graphs & RDF Triple Stores | **Ontotext GraphDB 11.5**, **Neo4j**, repository indexing, federated querying, inference materialization & visual topology analysis |
| **Data Validation, Lineage & Provenance** | **SHACL** (Core & SPARQL-based constraints), **RDF-star** (`<< s p o >>`), **PROV-O** | Closed-world pre-commit data quality gates, cardinality/datatype shapes, statement-level confidence & evidence lineage |
| **AI Knowledge & GraphRAG** | **GraphRAG**, **Neuro-Symbolic AI**, Semantic Search, Entity Resolution & Entity Linking | Ontology-guided LLM grounding, hybrid vector + graph retrieval, hallucination mitigation via symbolic rules, knowledge extraction |
| **Programmatic KG Pipelines** | **Python**, **JSON-LD**, **Turtle (`.ttl`)**, **RDF/XML**, **N-Triples**, Git-based Ontology CI/CD | Automated graph ingestion, schema validation (`rdflib`, `pySHACL`), modular ontology versioning & Architectural Decision Records (ADRs) |

---

## Knowledge Graph, Ontology & Taxonomy Repositories

| # | Repository | Semantic Stack & Standards | Engineering Scope |
| :--- | :--- | :--- | :--- |
| **01** | [`01-pharma-snomed-idmp-kg`](https://github.com/neurozeljko-kg/01-pharma-snomed-idmp-kg) | **BFO 2020**, OWL 2 RL, RDF-star, SHACL, SPARQL-star, GraphDB 11.5, **SNOMED CT**, **ISO IDMP** | Biomedical TBox/ABox modeling, clinical terminology alignment, `CYP3A4` / `JAK1` deductive inference, and SHACL validation |
| **02** | `02-ai-governance-iso42001-neurosymbolic` *(In Progress)* | **OWL 2 RL**, **SHACL**, **RDF-star**, **PROV-O**, SPARQL-star, GraphDB 11.5 | Neuro-symbolic rule modeling, automated high-risk domain classification, SHACL constraint gating, and audit provenance |
| **03** | `03-enterprise-data-fabric-skos-shacl` *(Planned)* | **SKOS / SKOS-XL**, **DCAT**, **PROV-O**, OWL 2, SHACL, SPARQL 1.1, GraphDB | Multi-domain taxonomy engineering, controlled vocabulary mapping, metadata catalog modeling, and automated data quality shapes |

---

## Semantic Modeling & Graph Engineering Principles

- **Dual Open-World & Closed-World Architecture:** Separates deductive knowledge discovery—using **OWL 2 RL** class equivalences under the Open-World Assumption (OWA) to infer implicit relationships—from transactional data ingestion, which enforces strict **SHACL** shapes under the Closed-World Assumption (CWA) prior to triple-store commit.
- **Upper-Ontology Realism (`BFO 2020`) & Taxonomy Interoperability (`SKOS`):** Anchors domain classes in formal upper-level categories (`MaterialEntity`, `Disposition`, `GenericallyDependentContinuant`) while linking operational concepts to standardized external vocabularies (**SNOMED CT**, **ISO IDMP**) via **SKOS** mapping properties.
- **Verifiable AI Knowledge Grounding (`RDF-star` & `GraphRAG`):** Attaches empirical confidence scores, source citations, and **PROV-O** lineage directly to graph statements (`<< s p o >>`) so downstream **GraphRAG** and LLM agents retrieve traceable, auditable facts rather than ungrounded text.
