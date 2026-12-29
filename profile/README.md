<div align="center">

# Željko Popov
### Knowledge Graph & Ontology Engineering Portfolio

*Executable **W3C · OMG · ISO · EDM Council** semantics — from formal OWL 2 DL/EL axioms and dual/tri-store parity to causal reasoning, semantic layers, FAIR governance, and automated CI evidence.*

<p>
  <a href="https://github.com/neurozeljko-kg/industrial-energy-cco-lpg-fabric/actions/workflows/ci.yml">
    <img src="https://img.shields.io/github/actions/workflow/status/neurozeljko-kg/industrial-energy-cco-lpg-fabric/ci.yml?branch=main&amp;style=flat-square&amp;logo=githubactions&amp;logoColor=white&amp;label=Industrial%20CI&amp;labelColor=0F172A" alt="Industrial Energy CI" />
  </a>
  <a href="https://github.com/neurozeljko-kg/hcls-bfo-cco-semantic-mesh/actions/workflows/ontoops-ci.yml">
    <img src="https://img.shields.io/github/actions/workflow/status/neurozeljko-kg/hcls-bfo-cco-semantic-mesh/ontoops-ci.yml?branch=main&amp;style=flat-square&amp;logo=githubactions&amp;logoColor=white&amp;label=HCLS%20OntoOps%20CI&amp;labelColor=0F172A" alt="HCLS OntoOps CI" />
  </a>
  <img src="https://img.shields.io/badge/FAIR_Score-100%25_(16%2F16)-0F766E?style=flat-square&amp;labelColor=0F172A" alt="FAIR 100%" />
  <img src="https://img.shields.io/badge/RDF_%3D%3D_LPG-16%2F16_parity-4338CA?style=flat-square&amp;labelColor=0F172A" alt="RDF == LPG Parity" />
</p>

<p>
  <img src="https://img.shields.io/badge/OWL_2_DL_%26_EL-1E3A8A?style=flat-square" alt="OWL 2 DL & EL" />
  <img src="https://img.shields.io/badge/BFO_2020-0F766E?style=flat-square" alt="BFO 2020" />
  <img src="https://img.shields.io/badge/FIBO-1D4ED8?style=flat-square" alt="FIBO" />
  <img src="https://img.shields.io/badge/CCO_%C2%B7_IOF-0E7490?style=flat-square" alt="CCO & IOF" />
  <img src="https://img.shields.io/badge/SKOS--XL-0369A1?style=flat-square" alt="SKOS-XL" />
  <img src="https://img.shields.io/badge/SHACL_%C2%B7_ShEx-15803D?style=flat-square" alt="SHACL & ShEx" />
  <br />
  <img src="https://img.shields.io/badge/SPARQL_1.1-4338CA?style=flat-square" alt="SPARQL 1.1" />
  <img src="https://img.shields.io/badge/Neo4j_%C2%B7_Cypher-008CC1?style=flat-square&amp;logo=neo4j&amp;logoColor=white" alt="Neo4j & Cypher" />
  <img src="https://img.shields.io/badge/Gremlin-0B7285?style=flat-square" alt="Gremlin" />
  <img src="https://img.shields.io/badge/RDF--star-6F42C1?style=flat-square" alt="RDF-star" />
  <img src="https://img.shields.io/badge/GraphDB-334155?style=flat-square" alt="GraphDB" />
  <img src="https://img.shields.io/badge/Oxigraph-475569?style=flat-square" alt="Oxigraph" />
  <img src="https://img.shields.io/badge/Fuseki-3F4E5A?style=flat-square" alt="Apache Jena Fuseki" />
  <br />
  <img src="https://img.shields.io/badge/Ontop_OBDA-3730A3?style=flat-square" alt="Ontop OBDA" />
  <img src="https://img.shields.io/badge/GraphRAG-1E40AF?style=flat-square" alt="GraphRAG" />
  <img src="https://img.shields.io/badge/FastAPI_%C2%B7_MCP_%C2%B7_A2A-009688?style=flat-square" alt="FastAPI, MCP & A2A" />
</p>

<p>
  <a href="#featured-public-repositories">Repositories</a> ·
  <a href="#core-engineering-coverage">Core Coverage</a> ·
  <a href="#verified-live-engine-evidence">Live Evidence</a> ·
  <a href="#cross-portfolio-note">SAP Companion</a>
</p>

</div>

---

## Featured Public Repositories

Each repository targets a distinct industrial domain with executable schemas, negative test fixtures, and automated verification rather than documentation-only prototypes.

<table width="100%">
  <thead>
    <tr>
      <th width="28%" align="left">Repository &amp; Domain</th>
      <th width="45%" align="left">Core Semantics, Reasoning &amp; Stack</th>
      <th width="27%" align="left">Applied Focus</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td valign="top">
        <b><a href="https://github.com/neurozeljko-kg/industrial-energy-cco-lpg-fabric">industrial-energy-cco-lpg-fabric</a></b><br />
        <sub>Industrial Energy, C-RME &amp; ESG · MIT</sub>
      </td>
      <td valign="top">
        BFO 2020, CCO, IOF Core, ISO 15926 / ISA-95, OWL 2 DL (3 TTL modules, 5/5 negative conflicts, offline catalogs), SSN/SOSA, OWL-Time, QUDT, GHG Protocol, SKOS (@en/@de, 4 schemes / 34 concepts, F1 = 1.0 vs. 0.2222), RDF-star (4/4 live in GraphDB Desktop), SHACL (12/12 isolated IND-01–IND-12), Multi-Spec Compiler (OData v4 / OpenAPI 3.1 / AsyncAPI 3.0 / ArchiMate–SysML XMI → 5 artifacts), Cross-Product ER (Delta Lake/Parquet), VKG / Ontop OBDA / pgvector / RML, Kafka (Avro/JSON), MongoDB mapper, Airflow (10 tasks), dbt, BPMN idempotent sync (pass2 = 0), Neo4j AuraDB (54N/60R live), 15 SPARQL + 15 Cypher (live) + 10 Gremlin, NetworkX (Louvain 7 / mod 0.6637), Hybrid Qdrant GraphRAG, NL2Query guard, JWT RBAC + tiered anonymizer (0 audit leaks), FastAPI v1.1.0, MCP (5 tools), A2A, Prometheus / OTel / OpenLineage, TypeScript client (5/5), Java OWL API + HermiT &amp; ROBOT proofs (CI), Jena <code>riot</code> 5.1.0, Helm / Bicep / Terraform, 6 ADRs (H1–H10), 6-stage CI green (3m 47s, live Neo4j 5 &amp; Fuseki, 54 pytest)
      </td>
      <td valign="top">
        Multi-site digital twin (DE / CN / CZ), causal fault trees &amp; counterfactual <i>do</i>-calculus (FLT-005: −42.47%), supplier blast radius (17N), Scope 1/2/3 GHG &amp; Copernicus geo-hazards, partner/public sanitized exports
      </td>
    </tr>
    <tr>
      <td valign="top">
        <b><a href="https://github.com/neurozeljko-kg/hcls-bfo-cco-semantic-mesh">hcls-bfo-cco-semantic-mesh</a></b><br />
        <sub>Healthcare &amp; Life Sciences</sub>
      </td>
      <td valign="top">
        BFO 2020, CCO, OWL 2 EL (v1→v2 non-breaking migration, offline OASIS catalogs, PIDs), SKOS-XL (@en/@de), DCAT 3, PROV-O, SHACL / SHACL-SPARQL (15/15 isolated), ShEx (5/5 edge cases), Delta Lake, Neo4j LPG snapshot, JSON Schema / JSON-LD / OpenAPI 3.1 / AsyncAPI 3.0 / UML XMI / ODCS v3 / ODPS, Metaphacts, dbt MetricFlow / DuckDB / Snowflake / SPARQL parity (6/6, Δ=0), OpenLineage, Collibra / OpenMetadata / DataHub, read-only NL2Query, FAIR (16/16), FastAPI + GraphQL, 25 SPARQL + 15 Cypher + 16/16 parity, CI (53 passed)
      </td>
      <td valign="top">
        Clinical trial eligibility &amp; OWA assertions (FHIR R5), NLP adverse-event triage, commercial pharma (IDMP / NDC / TRx–NRx / claims / HIPAA), CMC (ISA-88 / GxP 21 CFR Part 11) &amp; EU MDR / ISO 13485 MedTech PMS
      </td>
    </tr>
    <tr>
      <td valign="top">
        <b><a href="https://github.com/neurozeljko-kg/capital-markets-fibo-dual-kg">capital-markets-fibo-dual-kg</a></b><br />
        <sub>Capital Markets &amp; Banking</sub>
      </td>
      <td valign="top">
        FIBO MIREOT (35 classes / 25 properties), OWL 2 DL (Protégé/HermiT), DuckDB/Parquet Medallion Lakehouse, two-stage ER/MDM (0 owl:sameAs), R2RML / YARRRML / Stardog SMS2, SKOS (@en/@de), 7 DL-safe SWRL rules, SHACL / SHACL-SPARQL (FIN-01–FIN-12), pySHACL covenant gate, GraphDB 11.5.3 / Oxigraph + Neo4j 5 / Aura (25/25 live parity), Hybrid GraphRAG, AWS Neptune CSV, FastAPI, 6-stage CI
      </td>
      <td valign="top">
        Multi-layer UBO ownership, EUR credit exposure, sanction contagion, circular shareholding audits, covenant breach detection &amp; MDM governance
      </td>
    </tr>
    <tr>
      <td valign="top">
        <b><a href="https://github.com/neurozeljko-kg/agentic-knowledge-reasoning-platform">agentic-knowledge-reasoning-platform</a></b><br />
        <sub>AI Agent Governance</sub>
      </td>
      <td valign="top">
        OWL 2 DL + Punning, SKOS (@en/@de), SHACL / SHACL-SPARQL (SH-01–SH-12), DMN 1.3 (FIRST), N-Quads (4 named graphs), 25 SPARQL 1.1 CQs, FastAPI, MCP, 6-stage CI (riot, ROBOT/HermiT, pyshacl, Oxigraph, pytest)
      </td>
      <td valign="top">
        Multi-tenant neuro-symbolic governance &amp; pre-action control plane for AI agents
      </td>
    </tr>
    <tr>
      <td valign="top">
        <b><a href="https://github.com/neurozeljko-kg/cross-border-logistics-trade-kg">cross-border-logistics-trade-kg</a></b><br />
        <sub>Logistics &amp; Enterprise Trade</sub>
      </td>
      <td valign="top">
        OWL 2 DL, 6-language SKOS, W3C SHACL, SAP S/4HANA IDoc, UN/EDIFACT, Ontotext GraphDB, SPARQL 1.1, Python (rdflib, pyshacl, pytest)
      </td>
      <td valign="top">
        Cross-border logistics, customs clearance &amp; enterprise retail onboarding
      </td>
    </tr>
    <tr>
      <td valign="top">
        <b><a href="https://github.com/neurozeljko-kg/automotive-physical-ai-agentic-ontology">automotive-physical-ai-agentic-ontology</a></b><br />
        <sub>Automotive &amp; Physical AI</sub>
      </td>
      <td valign="top">
        Modular OWL 2, BFO 2020 / IOF / DnS, 4D bitemporal BOM, RDF-star, ODRL 2.2, SHACL-AF, Ontop OBDA, pytest CI (Python)
      </td>
      <td valign="top">
        Automotive Physical AI fleets, multi-tier supply-chain traceability, EU Battery Passport &amp; UN R155/R156
      </td>
    </tr>
  </tbody>
</table>

---

## Core Engineering Coverage

<table width="100%">
  <thead>
    <tr>
      <th width="28%" align="left">Capability Area</th>
      <th width="72%" align="left">Standards, Engines &amp; Applied Focus</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td valign="top"><b>Ontology &amp; Metamodeling</b></td>
      <td valign="top">
        OWL 2 DL / EL · Punning · FIBO (MIREOT) · BFO 2020 · CCO · IOF Core · ISO 15926 / ISA-95 · DnS · offline <code>catalog-v001.xml</code> · PID registries · OntoOps drift gates · SPARQL <code>.ru</code> migrations<br />
        <sub>Entity-vs-Role &amp; OWA assertion patterns, disjointness proofs, property chains, non-breaking v1→v2 evolution, multi-spec compilation.</sub>
      </td>
    </tr>
    <tr>
      <td valign="top"><b>Taxonomies, Lineage &amp; FAIR</b></td>
      <td valign="top">
        SKOS (@en/@de &amp; 6-language) · SKOS-XL · DCAT 3 · PROV-O · RDF-star · SSN/SOSA · OWL-Time · QUDT · GHG Protocol · GLEIF · Copernicus · schema.org · gist · Dublin Core · HL7 FHIR R5 · ISO IDMP · MeSH<br />
        <sub>Controlled vocabulary alignment without <code>owl:sameAs</code> collapse, bi-temporal lifecycles, unit &amp; citation provenance, FAIR scoring (16/16).</sub>
      </td>
    </tr>
    <tr>
      <td valign="top"><b>Reasoning, Validation &amp; Policy</b></td>
      <td valign="top">
        HermiT / ELK · DL-safe SWRL · Causal fault trees &amp; <i>do</i>-calculus · SHACL Core / SPARQL / AF · ShEx · OMG DMN 1.3 · ODRL 2.2 · ISA-88 / Allotrope · 21 CFR Part 11 · EU MDR · HIPAA<br />
        <sub>Counterfactual intervention scoring, pre-write covenant &amp; GxP gates, sanction contagion, quarantine isolation, NLP triage, tiered anonymization.</sub>
      </td>
    </tr>
    <tr>
      <td valign="top"><b>Multi-Store &amp; Contracts</b></td>
      <td valign="top">
        SPARQL 1.1 · Cypher / ISO GQL · TinkerPop Gremlin · N-Quads · GraphDB 11.5.3 · Oxigraph · Apache Jena Fuseki · Neo4j 5 / AuraDB (<code>n10s</code>) · Ontop OBDA · R2RML / RML / YARRRML / SMS2 · Neptune CSV · OData v4 · OpenAPI 3.1 · AsyncAPI 3.0 · JSON Schema · JSON-LD · ArchiMate / SysML / UML 2.5 XMI · ODCS v3 / ODPS · Metaphacts · BPMN sync<br />
        <sub>Tenant isolation, SPARQL == Cypher parity, Neptune-compatible traversals, ERP-to-RDF integration, idempotent process-to-work sync.</sub>
      </td>
    </tr>
    <tr>
      <td valign="top"><b>Lakehouse, Streaming &amp; GraphRAG</b></td>
      <td valign="top">
        DuckDB / Parquet · Delta Lake · Kafka (Avro / JSON Schema) · MongoDB mapper · Apache Airflow · dbt / MetricFlow · BigQuery / Snowflake views · OpenLineage · Collibra · OpenMetadata · DataHub MCPs · NetworkX (PageRank / Louvain / blast radius) · Qdrant / pgvector Hybrid GraphRAG · LEI/BIC + Monge-Elkan ER<br />
        <sub>Cross-engine KPI parity (SQL == SPARQL == MetricFlow, Δ = 0), priority survivorship, URI-grounded multi-hop retrieval &amp; community detection.</sub>
      </td>
    </tr>
    <tr>
      <td valign="top"><b>Verification, Security &amp; Platform</b></td>
      <td valign="top">
        Python (rdflib, pyshacl, PyShEx, pytest, pydantic) · TypeScript MCP Client · Java OWL API (Maven) · FastAPI · Strawberry GraphQL · JWT RBAC · MCP · A2A Agent Card · Prometheus / OpenTelemetry · Read-only NL2Query AST/IRI guards · Jena <code>riot</code> · ROBOT / HermiT · Docker Compose · Kubernetes Helm · Azure Bicep · Terraform · GitHub Actions · ADRs (H1–H10 KPIs)<br />
        <sub>Negative OWL/SHACL/ShEx suites, drift-injection tests, mutation/SSRF blocking, ontology authoring agents &amp; multi-cloud IaC validation.</sub>
      </td>
    </tr>
  </tbody>
</table>

---

## Verified Live-Engine Evidence

### 1. `industrial-energy-cco-lpg-fabric` — GraphDB RDF-star, Neo4j AuraDB Digital Twin, Causal Faults & ESG

<table width="100%">
  <tr>
    <td width="50%" align="center" valign="top">
      <a href="https://github.com/neurozeljko-kg/industrial-energy-cco-lpg-fabric/blob/main/docs/images/02_graphdb_sparql_rdfstar.png">
        <img src="https://raw.githubusercontent.com/neurozeljko-kg/industrial-energy-cco-lpg-fabric/main/docs/images/02_graphdb_sparql_rdfstar.png" width="100%" alt="GraphDB Desktop RDF-star Causal Provenance" />
      </a>
      <br /><sub><b>GraphDB Desktop</b> — Live RDF-star causal provenance (4/4 rows, 0.1s)</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <a href="https://github.com/neurozeljko-kg/industrial-energy-cco-lpg-fabric/blob/main/docs/images/03_neo4j_aura_digital_twin.png">
        <img src="https://raw.githubusercontent.com/neurozeljko-kg/industrial-energy-cco-lpg-fabric/main/docs/images/03_neo4j_aura_digital_twin.png" width="100%" alt="Neo4j AuraDB Full Digital Twin" />
      </a>
      <br /><sub><b>Neo4j AuraDB</b> — 12 labels, 60 rels (53 connected shown / 54 total)</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top">
      <a href="https://github.com/neurozeljko-kg/industrial-energy-cco-lpg-fabric/blob/main/docs/images/04_neo4j_aura_causal_fault_tree.png">
        <img src="https://raw.githubusercontent.com/neurozeljko-kg/industrial-energy-cco-lpg-fabric/main/docs/images/04_neo4j_aura_causal_fault_tree.png" width="100%" alt="Neo4j AuraDB Causal Fault Tree" />
      </a>
      <br /><sub><b>Causal Fault Tree</b> — 5 FaultEvents, 2 Interventions &amp; 2 WorkOrders</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <a href="https://github.com/neurozeljko-kg/industrial-energy-cco-lpg-fabric/blob/main/docs/images/05_neo4j_aura_esg_hazards.png">
        <img src="https://raw.githubusercontent.com/neurozeljko-kg/industrial-energy-cco-lpg-fabric/main/docs/images/05_neo4j_aura_esg_hazards.png" width="100%" alt="Neo4j AuraDB ESG and Copernicus Hazards" />
      </a>
      <br /><sub><b>ESG &amp; Geo-Hazards</b> — DE/CN/CZ sites, Scope 2 (890.75 tCO2e) &amp; risk zones</sub>
    </td>
  </tr>
</table>

<sub>Additional screenshots: <a href="https://github.com/neurozeljko-kg/industrial-energy-cco-lpg-fabric/blob/main/docs/images/01_protege_ontology_hierarchy.png">Protégé + HermiT</a> · <a href="https://github.com/neurozeljko-kg/industrial-energy-cco-lpg-fabric/blob/main/docs/images/06_prometheus_metrics_1.png">Prometheus /metrics (1)</a> · <a href="https://github.com/neurozeljko-kg/industrial-energy-cco-lpg-fabric/blob/main/docs/images/06_prometheus_metrics_2.jpg.png">Prometheus /metrics (2)</a> · <a href="https://github.com/neurozeljko-kg/industrial-energy-cco-lpg-fabric/blob/main/docs/images/07_fastapi_swagger_docs.png">FastAPI Swagger v1.1.0</a></sub>

### 2. `hcls-bfo-cco-semantic-mesh` — Protégé (ELK), Swagger NL2Query, GraphiQL & OntoOps CI

<table width="100%">
  <tr>
    <td width="50%" align="center" valign="top">
      <a href="https://github.com/neurozeljko-kg/hcls-bfo-cco-semantic-mesh/blob/main/docs/screenshots/01_protege_v2_elk_class_hierarchy.png">
        <img src="https://raw.githubusercontent.com/neurozeljko-kg/hcls-bfo-cco-semantic-mesh/main/docs/screenshots/01_protege_v2_elk_class_hierarchy.png" width="100%" alt="Protégé v2.0.0 ELK Class Hierarchy" />
      </a>
      <br /><sub><b>Protégé + ELK</b> — v2.0.0 BFO 2020 → CCO → HCLS hierarchy</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <a href="https://github.com/neurozeljko-kg/hcls-bfo-cco-semantic-mesh/blob/main/docs/screenshots/02_protege_owl_negative_disjoint_proof.png">
        <img src="https://raw.githubusercontent.com/neurozeljko-kg/hcls-bfo-cco-semantic-mesh/main/docs/screenshots/02_protege_owl_negative_disjoint_proof.png" width="100%" alt="Protégé OWL 2 EL Disjointness Proof" />
      </a>
      <br /><sub><b>Negative OWL Proof</b> — <code>continuant ⊥ occurrent</code> explanation</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top">
      <a href="https://github.com/neurozeljko-kg/hcls-bfo-cco-semantic-mesh/blob/main/docs/screenshots/07_fastapi_swagger_nl2query.png">
        <img src="https://raw.githubusercontent.com/neurozeljko-kg/hcls-bfo-cco-semantic-mesh/main/docs/screenshots/07_fastapi_swagger_nl2query.png" width="100%" alt="FastAPI Swagger Read-Only NL2Query" />
      </a>
      <br /><sub><b>FastAPI Swagger</b> — Read-only <code>POST /v1/nl2query</code> execution</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <a href="https://github.com/neurozeljko-kg/hcls-bfo-cco-semantic-mesh/blob/main/docs/screenshots/08_graphql_playground_unified_mesh.png">
        <img src="https://raw.githubusercontent.com/neurozeljko-kg/hcls-bfo-cco-semantic-mesh/main/docs/screenshots/08_graphql_playground_unified_mesh.png" width="100%" alt="Strawberry GraphiQL Unified Mesh" />
      </a>
      <br /><sub><b>Strawberry GraphiQL</b> — Unified mesh + FAIR 100.0% (16/16)</sub>
    </td>
  </tr>
</table>

<table width="100%">
  <tr>
    <td width="33%" valign="top">
      <b><a href="https://github.com/neurozeljko-kg/industrial-energy-cco-lpg-fabric/actions/runs/52566780676">Industrial CI Run #52566780676</a></b><br />
      <sub>Green in <b>3m 47s</b> · 6/6 stages (<code>e6be497</code>) · 1 artifact · Live AuraDB + GraphDB</sub>
      <ul>
        <li>Stages 1–4: Jena <code>riot</code> 5.1.0, Java OWL API + HermiT, ROBOT proofs, Compiler, SHACL &amp; Terraform</li>
        <li>Stages 5–6: Live Neo4j 5 &amp; Fuseki (RDF-star), Pytest, TS client, Helm &amp; Reports (54s)</li>
        <li>4 specs → 5 artifacts · 12/12 isolated SHACL · 5/5 OWL proofs · 54 pytest / 5 TS tests</li>
        <li>15/15 SPARQL · 15/15 Cypher (live AuraDB) · 10/10 Gremlin · 4/4 RDF-star</li>
        <li><code>FLT-005</code>: <code>0.700206</code> → <code>0.402814</code> (−42.47%) · GraphRAG: 1.0 vs. 0.4167</li>
      </ul>
      <sub><i>GraphRAG measured over curated synthetic multi-hop manuals + LPG (Qdrant in-memory).</i></sub>
    </td>
    <td width="33%" valign="top">
      <b><a href="https://github.com/neurozeljko-kg/hcls-bfo-cco-semantic-mesh/actions/runs/52299376873">HCLS OntoOps CI Run #52299376873</a></b><br />
      <sub>Green in <b>1m 30s</b> · Phases 1–6 · <b>53 pytest passed</b> (33.95s)</sub>
      <ul>
        <li><code>v1 → v2</code> non-breaking migration (6,119 / 6,313 quads)</li>
        <li>15/15 isolated SHACL + 5/5 ShEx edge cases</li>
        <li>7 contracts + 6/6 KPI parity (Δ = 0) + 51 DataHub MCPs</li>
        <li>8/8 blocked NL2Query attacks · FAIR 100.0% (16/16)</li>
        <li>25/25 SPARQL · 15/15 Cypher · 16/16 RDF == LPG parity</li>
      </ul>
    </td>
    <td width="34%" valign="top">
      <b><a href="https://github.com/neurozeljko-kg/capital-markets-fibo-dual-kg">capital-markets-fibo-dual-kg</a> (CI Run #2)</b><br />
      <sub>Protégé + HermiT · GraphDB 11.5.3 · Neo4j AuraDB Free</sub>
      <ul>
        <li>6-stage CI (Neo4j 5.26.35 + Oxigraph) · pytest 6/6 (12.99s)</li>
        <li>25/25 exact ordered SPARQL / Cypher parity</li>
        <li>12/12 isolated SHACL checks · 7/7 generated reports</li>
        <li>ER benchmark: P = 1.0 / R = 1.0 / F1 = 1.0</li>
        <li>Hybrid GraphRAG: 100.0% vs. 18.4% vector-only recall</li>
      </ul>
      <sub><i>Measured over curated synthetic benchmark corpora.</i></sub>
    </td>
  </tr>
</table>

---

## Cross-Portfolio Note

<div align="center">

Enterprise ERP integration work (**SAP S/4HANA Clean Core · CPI · Event Mesh · Groovy/Spock TDD**) lives at **[github.com/neurozeljko](https://github.com/neurozeljko)**.

<br />

<sub>Semantic Engineering &nbsp;·&nbsp; Async, Deliverables-Based Collaboration &nbsp;·&nbsp; <a href="https://github.com/neurozeljko">SAP BTP Companion</a></sub>

</div>
