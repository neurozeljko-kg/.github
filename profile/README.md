# Željko Popov — Neuro-Symbolic Knowledge Graph, Ontology & AI Governance Catalog

![Ontology](https://img.shields.io/badge/Ontology-BFO_2020_%7C_OWL_2_DL%2FRL_%7C_SKOS-1E3A8A?style=for-the-badge)
![Semantic Web](https://img.shields.io/badge/W3C_Stack-RDF--star_%7C_SHACL_%7C_SPARQL_1.1-0F766E?style=for-the-badge)
![AI Governance](https://img.shields.io/badge/Governance-ISO%2FIEC_42001_%7C_EU_AI_Act-7C3AED?style=for-the-badge)
![Triple Store](https://img.shields.io/badge/Engine-Ontotext_GraphDB_11.5_%7C_Protégé-EA580C?style=for-the-badge)

Welcome to my **Neuro-Symbolic Knowledge Graph & AI Governance Reference Library**. This portfolio complements my [SAP BTP & Enterprise Integration Catalog](https://github.com/neurozeljko) and showcases production-grade semantic architectures combining **BFO 2020** upper-level ontological realism, **OWL 2 DL/RL** deductive reasoning, **RDF-star** statement-level provenance, and **SHACL** closed-world regulatory validation.

---

## Executive Knowledge Graph & AI Governance Matrix

| # | Reference Repository | Core Standards & Semantic Stack | Domain & Reasoning Focus |
| :--- | :--- | :--- | :--- |
| **01** | [`01-pharma-snomed-idmp-kg`](https://github.com/neurozeljko-kg/01-pharma-snomed-idmp-kg) | **BFO 2020**, OWL 2 RL, RDF-star, SHACL, SPARQL-star, GraphDB 11.5, **ISO IDMP**, **SNOMED CT**, NDC/NPI | Pharmacovigilance (`CYP3A4` DDI), `JAK1` drug repurposing, and closed-world regulatory gating |
| **02** | `02-ai-governance-iso42001-neurosymbolic` *(In Progress)* | **ISO/IEC 42001** (Annex A.9.3), **EU AI Act** (Annex III & Art. 14), OWL 2 RL, RDF-star, SHACL | High-risk AI system auditability, human-oversight enforcement, and compliance provenance |
| **03** | `03-enterprise-data-fabric-skos-shacl` *(Planned)* | **SKOS**, **PROV-O**, OWL 2, SHACL, SPARQL 1.1, GraphDB | Cross-domain master data taxonomy alignment and automated data-quality gating |

---

## Core Architectural Pillars

- **Hybrid Open-World & Closed-World Governance:** Combines **OWL 2 RL** deductive classification (inferring implicit domain risks and therapeutic candidates under the Open-World Assumption) with **SHACL** transactional shape validation (enforcing strict regulatory cardinality under the Closed-World Assumption prior to database commit).
- **Statement-Level Epistemic Provenance (`RDF-star` & `PROV-O`):** Attaches confidence scores, clinical validation stages, and auditor citations directly to triple assertions (`<< s p o >>`) without RDF 1.1 blank-node reification bloat.
- **Upper-Level Ontological Alignment (`BFO 2020`):** Grounds domain classes in Basic Formal Ontology (`MaterialEntity`, `Disposition`, `GenericallyDependentContinuant`) to prevent semantic drift across healthcare, pharmaceutical, and regulatory systems.
