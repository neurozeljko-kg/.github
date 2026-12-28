<div align="center">

# Željko Popov
### Knowledge Graph & Ontology Engineering Portfolio

*Executable **W3C · OMG · ISO · EDM Council** semantics — from formal OWL 2 DL/EL axioms and dual-store parity to semantic layers, FAIR governance, and automated CI evidence.*

<br />

<p>
  <img src="https://img.shields.io/badge/OWL_2-DL_%26_EL-1f6feb?style=flat-square" alt="OWL 2 DL & EL" />
  <img src="https://img.shields.io/badge/Upper_Ontologies-BFO_2020_%C2%B7_FIBO_%C2%B7_CCO-0f766e?style=flat-square" alt="BFO 2020 FIBO CCO" />
  <img src="https://img.shields.io/badge/Validation-SHACL_%C2%B7_ShEx_%C2%B7_SWRL-2ea043?style=flat-square" alt="SHACL ShEx SWRL" />
  <img src="https://img.shields.io/badge/Dual--Store-SPARQL_1.1_%C2%B7_Cypher-8957e5?style=flat-square" alt="SPARQL 1.1 Cypher" />
  <br />
  <img src="https://img.shields.io/badge/Governance-FAIR_%C2%B7_DCAT_3_%C2%B7_SKOS--XL-0969da?style=flat-square" alt="FAIR DCAT 3 SKOS-XL" />
  <img src="https://img.shields.io/badge/Serving_%26_Agents-FastAPI_%C2%B7_GraphQL_%C2%B7_MCP-334155?style=flat-square" alt="FastAPI GraphQL MCP" />
  <img src="https://img.shields.io/badge/Enterprise_ERP-SAP_S%2F4HANA_%C2%B7_IDoc-1d4ed8?style=flat-square" alt="SAP S/4HANA IDoc" />
  <a href="https://github.com/neurozeljko-kg/hcls-bfo-cco-semantic-mesh/actions/workflows/ontoops-ci.yml">
    <img src="https://github.com/neurozeljko-kg/hcls-bfo-cco-semantic-mesh/actions/workflows/ontoops-ci.yml/badge.svg" alt="HCLS OntoOps CI" />
  </a>
</p>

<p>
  <a href="#featured-public-repositories"><b>Repositories</b></a> &nbsp;·&nbsp;
  <a href="#semantic-architecture-map"><b>Architecture Map</b></a> &nbsp;·&nbsp;
  <a href="#core-engineering-coverage"><b>Core Coverage</b></a> &nbsp;·&nbsp;
  <a href="#verified-live-engine-evidence"><b>Live Evidence</b></a> &nbsp;·&nbsp;
  <a href="#cross-portfolio-note"><b>SAP Companion</b></a>
</p>

</div>

---

## Featured Public Repositories

<sub>Each repository delivers executable schemas, negative test fixtures, and automated CI verification — built as working platforms rather than documentation-only prototypes.</sub>

<table width="100%">
  <tr>
    <td colspan="2" valign="top">
      <sub><b>HEALTHCARE &amp; LIFE SCIENCES</b> &nbsp;·&nbsp; FLAGSHIP PLATFORM</sub><br />
      <h3><a href="https://github.com/neurozeljko-kg/hcls-bfo-cco-semantic-mesh">hcls-bfo-cco-semantic-mesh</a></h3>
      <p><b>Focus:</b> Clinical trial eligibility &amp; OWA assertions (FHIR R5), pharmacovigilance NLP triage, commercial pharma (ISO IDMP / NDC / TRx–NRx / claims / HIPAA), CMC manufacturing (ISA-88 / Allotrope / QUDT / 21 CFR Part 11 GxP) &amp; EU MDR / ISO 13485 MedTech PMS.</p>
      <p>
        <b>Semantics &amp; Gates:</b> BFO 2020 · CCO · OWL 2 EL (v1→v2 non-breaking migration) · SKOS-XL (en/de) · DCAT 3 · PROV-O · SHACL (15/15 isolated) · ShEx (5/5 edge cases)<br />
        <b>Contracts &amp; Layer:</b> JSON Schema · JSON-LD · OpenAPI 3.1 · AsyncAPI 3.0 · UML 2.5 XMI · ODCS v3 / ODPS · Metaphacts · dbt MetricFlow · DuckDB / Snowflake · OpenLineage · Collibra / OpenMetadata / DataHub<br />
        <b>Serving &amp; Stores:</b> Delta Lake · Neo4j LPG snapshot · FastAPI · Strawberry GraphQL · Read-only NL2Query sandbox · OntoOps Drift Gate · GitHub Actions CI
      </p>
      <sub><b>Verified:</b> 6/6 KPIs (Δ = 0) &nbsp;·&nbsp; FAIR 100.0% (16/16) &nbsp;·&nbsp; 25 SPARQL &amp; 15 Cypher &nbsp;·&nbsp; 16/16 RDF == LPG &nbsp;·&nbsp; 53 pytest passed</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <sub><b>CAPITAL MARKETS &amp; BANKING</b></sub><br />
      <h4><a href="https://github.com/neurozeljko-kg/capital-markets-fibo-dual-kg">capital-markets-fibo-dual-kg</a></h4>
      <p>Multi-layer UBO ownership, EUR credit exposure, sanction contagion, circular shareholding audits, covenant breach detection &amp; MDM governance.</p>
      <p>
        <b>Stack:</b> FIBO MIREOT (35 classes / 25 props) · OWL 2 DL (Protégé / HermiT) · DuckDB/Parquet Medallion · ER/MDM (0 owl:sameAs) · R2RML / YARRRML / SMS2 · SKOS (en/de) · 7 SWRL rules · SHACL (FIN-01–FIN-12) · GraphDB 11.5.3 / Oxigraph + Neo4j 5 / Aura · Hybrid GraphRAG · Neptune CSV · FastAPI
      </p>
      <sub><b>Verified:</b> 25/25 live parity &nbsp;·&nbsp; 12/12 SHACL &nbsp;·&nbsp; 6-stage CI</sub>
    </td>
    <td width="50%" valign="top">
      <sub><b>AI AGENT GOVERNANCE</b></sub><br />
      <h4><a href="https://github.com/neurozeljko-kg/agentic-knowledge-reasoning-platform">agentic-knowledge-reasoning-platform</a></h4>
      <p>Multi-tenant neuro-symbolic governance &amp; pre-action control plane for autonomous AI agents.</p>
      <p>
        <b>Stack:</b> OWL 2 DL + Punning · SKOS (en/de) · SHACL / SHACL-SPARQL (SH-01–SH-12) · OMG DMN 1.3 (FIRST) · N-Quads (4 named graphs) · 25 SPARQL 1.1 CQs · FastAPI · MCP · Apache Jena riot · ROBOT / HermiT · Oxigraph
      </p>
      <sub><b>Verified:</b> 6-stage CI &nbsp;·&nbsp; Isolated tenants &nbsp;·&nbsp; pytest</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <sub><b>LOGISTICS &amp; ENTERPRISE TRADE</b></sub><br />
      <h4><a href="https://github.com/neurozeljko-kg/cross-border-logistics-trade-kg">cross-border-logistics-trade-kg</a></h4>
      <p>Cross-border logistics, customs clearance &amp; B2B enterprise retail client onboarding.</p>
      <p>
        <b>Stack:</b> OWL 2 DL · 6-language SKOS · W3C SHACL · SAP S/4HANA IDoc · UN/EDIFACT · Ontotext GraphDB · SPARQL 1.1 · Python (rdflib, pyshacl)
      </p>
      <sub><b>Verified:</b> Automated pytest &amp; SHACL gates</sub>
    </td>
    <td width="50%" valign="top">
      <sub><b>AUTOMOTIVE &amp; PHYSICAL AI</b></sub><br />
      <h4><a href="https://github.com/neurozeljko-kg/automotive-physical-ai-agentic-ontology">automotive-physical-ai-agentic-ontology</a></h4>
      <p>Physical AI fleets, multi-tier supply-chain traceability, EU Battery Passport &amp; UN R155/R156 compliance.</p>
      <p>
        <b>Stack:</b> Modular OWL 2 · BFO 2020 / IOF / DnS · 4D bitemporal BOM · RDF-star · ODRL 2.2 · SHACL-AF · Ontop OBDA · Python
      </p>
      <sub><b>Verified:</b> Automated pytest CI</sub>
    </td>
  </tr>
</table>

---

## Semantic Architecture Map

```mermaid
flowchart TB
    subgraph D["Industrial Domains · 5 Public Repositories"]
        HCLS["HCLS Semantic Mesh\nBFO 2020 · CCO · OWL 2 EL"]
        FIN["Capital Markets Dual KG\nFIBO MIREOT · OWL 2 DL"]
        AGT["Agentic Reasoning\nOWL 2 DL + Punning · DMN 1.3"]
        LOG["Cross-Border Logistics\nSAP IDoc · UN/EDIFACT"]
        AUTO["Automotive Physical AI\nIOF · DnS · ODRL · RDF-star"]
    end

    subgraph S["Shared Semantic & Reasoning Core"]
        ONT["Ontologies & Catalogs\nOWL 2 DL/EL · BFO · FIBO · CCO · PIDs"]
        VOC["Vocabularies & Lineage\nSKOS-XL · DCAT 3 · PROV-O · OpenLineage"]
        VAL["Quality & Policy Gates\nHermiT/ELK · SWRL · SHACL/AF · ShEx"]
    end

    subgraph P["Storage, Contracts & Delivery"]
        STORE["Dual-Store Persistence\nGraphDB · Oxigraph · Neo4j · Delta · DuckDB"]
        REG["Contracts & Semantic Layer\nOpenAPI · AsyncAPI · ODCS/ODPS · MetricFlow"]
        API["Serving & AI Safety\nFastAPI · GraphQL · MCP · GraphRAG · NL2Query"]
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
```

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
        OWL 2 DL / EL · Punning · FIBO (MIREOT) · BFO 2020 · CCO · IOF · DnS · offline <code>catalog-v001.xml</code> · PID registries · OntoOps drift gates · SPARQL <code>.ru</code> migrations<br />
        <sub>Entity-vs-Role &amp; OWA assertion patterns, disjointness proofs, property chains, non-breaking v1→v2 evolution.</sub>
      </td>
    </tr>
    <tr>
      <td valign="top"><b>Taxonomies, Lineage &amp; FAIR</b></td>
      <td valign="top">
        SKOS (@en/@de &amp; 6-language) · SKOS-XL · DCAT 3 · PROV-O · RDF-star · schema.org · gist · Dublin Core · HL7 FHIR R5 · ISO IDMP · MeSH<br />
        <sub>Controlled vocabulary alignment without <code>owl:sameAs</code> collapse, bi-temporal lifecycles, programmatic FAIR scoring (16/16).</sub>
      </td>
    </tr>
    <tr>
      <td valign="top"><b>Reasoning, Validation &amp; Policy</b></td>
      <td valign="top">
        HermiT / ELK · DL-safe SWRL · SHACL Core / SPARQL / AF · ShEx · OMG DMN 1.3 · ODRL 2.2 · ISA-88 / Allotrope / QUDT · 21 CFR Part 11 · EU MDR · HIPAA<br />
        <sub>Pre-write covenant &amp; GxP gates, sanction contagion, quarantine isolation, NLP triage, deontic &amp; privacy policies.</sub>
      </td>
    </tr>
    <tr>
      <td valign="top"><b>Dual-Store &amp; Contracts</b></td>
      <td valign="top">
        SPARQL 1.1 · Cypher · N-Quads · GraphDB 11.5.3 · Oxigraph · Neo4j 5 / Aura · Ontop OBDA · R2RML / YARRRML / SMS2 · Neptune CSV · OpenAPI 3.1 · AsyncAPI 3.0 · JSON Schema · JSON-LD · UML 2.5 XMI · ODCS v3 / ODPS · Metaphacts<br />
        <sub>Zero-leak tenant isolation, exact SPARQL == Cypher parity, ERP-to-RDF integration, single-source contract compilation.</sub>
      </td>
    </tr>
    <tr>
      <td valign="top"><b>Lakehouse, Semantic Layer &amp; GraphRAG</b></td>
      <td valign="top">
        DuckDB / Parquet · Delta Lake · dbt MetricFlow · BigQuery / Snowflake views · OpenLineage · Collibra · OpenMetadata · DataHub MCPs · LEI/BIC + Monge-Elkan ER · Hybrid GraphRAG<br />
        <sub>Cross-engine KPI parity (SQL == SPARQL == MetricFlow, Δ = 0), priority survivorship, URI-grounded multi-hop retrieval.</sub>
      </td>
    </tr>
    <tr>
      <td valign="top"><b>Verification, Security &amp; Delivery</b></td>
      <td valign="top">
        Python (rdflib, pyshacl, PyShEx, pytest, pydantic) · FastAPI · Strawberry GraphQL · MCP · Read-only NL2Query AST/IRI guards · Jena <code>riot</code> · ROBOT / HermiT · Docker Compose · GitHub Actions<br />
        <sub>Negative OWL/SHACL/ShEx suites, drift-injection tests, mutation/SSRF blocking, AI Data Readiness gates.</sub>
      </td>
    </tr>
  </tbody>
</table>

---

## Verified Live-Engine Evidence

### 1. `hcls-bfo-cco-semantic-mesh` — Protégé (ELK), Swagger NL2Query, GraphiQL & OntoOps CI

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
    <td width="50%" valign="top">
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
    <td width="50%" valign="top">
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
