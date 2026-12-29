<!-- feature_id: FD-0062 -->
# High-Level-Scope


> This is a proposed design concept based on current research, analysis, evidence and market... the scope is bound to be redrawn as time goes on. These are high level business requirements before breaking down the scope into lower-level internal & external business requirements and system components.

<details>
<summary><h2>1. Purpose</h2></summary>

The goal is to help organizations easier see and evaluate what infrastructure work is needed, when the work should occur, how it should be performed, and if it's best to be planned independently or in coordination with other organizations. The former being a system of particular focus to start as organizations do individual assessments, although to what scale varies. Coordination does not happen more often due to several factors including 1. the time and effort to plan these efforts on single projects, 2. the risk of it not panning out due to risk, financial, or other factors, 3. opportunities are stacked up at once (often at annual in person meetings) and only a handful are seen as potential candidates without running viable preliminary coordination effort, and 4. missed opportunities from lack of communication between organizations and rapid changing data and requirements. 

Infrastructure changes and has downstream impacts consistently. The more data visible and interpreted into applications at points of acceptable initial plans for maintenance create easier coordination efforts and less rework. By accounting for these changes and downstream impacts (ie. if esri utility networks are in use), future maintenance needs, current and historical projects, physical and temporal relationships, engineering constraints, financial impact, and organizational objectives along with regulations surrounding actions for historical, current, and future projects, coordination validity becomes much easier to predict. 

Dig-Once is a proposed goal not a certain outcome for every case. Some cases may reveal other findings (ie. it may be best for a utilities company to move their infrastructure "out of the way" of certain public infrastructure rather than react to problems).

</details>

<details>
<summary><h2>2. Who? What?</h2></summary>

The system should be applicable to different municipalities, infrastructure managers, transportation agencies, public and private utilities, regional authorities, engineering consultants and authorized contractors.

Infrastructure system networks may include roadways & bridges, wastewater, stormwater sewers, water distribution, electrical, gas, telecommunications, energy, and others may be included. 

The software should differ across organizations based on the domains being used. The data models, predictive methods, and policies dictate the future, not the other way around. 

</details>

<details>
<summary><h2>3. Conceptual Architecture</h2></summary>

Separating independent planning from cross-organizational coordination. For cross-org coordination, exchange contracts ensures information is kept in the desired system under agreed ownership rules. The independent level is owned by the specific org, the coordination layer can be centrally operated on a third party system or jointly operated under each orgs ownership. This is a conceptual, high-level and does not fully take into account existing technologies capabilities. 

<!-- notes:start above -->
**[Conceptual\_Architecture](https://github.com/adrianfarhat/Dig-Once/raw/0ff983efcc9fa2061bff75c3193c75e170f5f217/Breakdown/phases/02-planning/diagrams/high-end-scope_conceptual-architecture.svg)** · !#`FD-0062-D1`
<!-- notes:end -->

<!-- diagram:start FD-0062-D1 sha256:95d67a2a8053a3a0 nocaption -->
```mermaid
flowchart TB
  accTitle: Conceptual_Architecture
  D@{ img: "https://github.com/adrianfarhat/Dig-Once/raw/0ff983efcc9fa2061bff75c3193c75e170f5f217/Breakdown/phases/02-planning/diagrams/high-end-scope_conceptual-architecture.svg", label: "", pos: "b", w: 827, h: 1232, constraint: "on" }
  style D fill:none,stroke:none
```
<!-- diagram:end -->

</details>

<details>
<summary><h2>4. Independent Analysis</h2></summary>

Independent Domain Assesments are modular and replaceable through existinf softwares or differentiating needs for assesment. Calculations all remain under control of the organization and are not required to be pushed into the coordination environments. Coordination may include:

| Capability | Purpose |
| --- | --- |
| Asset Inventory | Identify Physical Assets |
| Condition Assessment | Interpret Inspections, Surveys, Monitering, and Other Evidence. |
| Deterioration Forecasting | Estimate rate of decay. |
| Failure Risk | Likelihood and consequences of potential failures. |
| Mainenance Methods | Possible interventions |
| Cost Estimates | Quantities, Historical Costs, Current Rates, and constraints to determine cost estimation. |
| Network & Cross-System Impact Assessment | Dependency Evaluation, Connectivity, Operational Consequences, and system-to-system possibilities. |
| Maintenance-Window Assessment | Necessary deadlines, "ok's", unceartainty. |

Different types of models and methods of calculation for different types of infrastructure. The amount and quality of information given, the easier and better the base analysis for versioned maintenance queing. 



</details>

<details>
<summary><h2>5. Interoperability, Semantics, and Physical Relationships</h2></summary>

The system should allow easy connections to independent GIS, enterprise asset management, CMMS, ERP, Financial, Project Management, SCADA, IoT, Engineering, and Investment-Planning Systems. Connections can be established through various methods from APIs to manual entry.

#### Shared Data Model

The shared minimum model should be split into the minimum viable property features allowing for growth against real world discrepancies. From organizations, assets, geographic models, networks, observations, assesments, restrictions, risks, etc, scenarios should be much easier compiled for recurring patterns across differing systems. 

Relationships are defined in coordination of property feature through definition of physical connectivity, proximity, cooridor occupancy, service dependencies, provenance, ownership, authority, schedule compatibility, construction conflict, and other scenarios. 

Utility Networks can show downstream inner-system dependencies and can and should be used to understand engineering impacts. Spatial proximity does not necessarily show connectivity, dig-once potential, or other potential cross-asset or cross-org solutions. Existing network systems can supply reliant system-level outputs instead of requiring full reconstruction. 

Simple ontologies that can grow on a per-case basis and be connected with open relationships can establish the meanings and relationships applicable for coordination. These relationships can be used as the system grows and defined solely per implementation. The Muddi model below begins a framework foundation for underground information. Standards can be reused but must be evaluated per organization and organizational assets before building connections for cross-org evaluation if necessary. Once relationships are set, and data is ensured in quality, scenarios are easier to rebuild in future scenario evaluation.


<img src="https://github.com/adrianfarhat/Dig-Once/raw/0ff983efcc9fa2061bff75c3193c75e170f5f217/Breakdown/phases/02-planning/images/high-end-scope-20261228-124736.png" alt="" width="803">

<img src="https://github.com/adrianfarhat/Dig-Once/raw/0ff983efcc9fa2061bff75c3193c75e170f5f217/Breakdown/phases/02-planning/images/high-end-scope-20261228-124828.png" alt="" width="803">

</details>

<details>
<summary><h2>6. Standardized Maintenance Need Exchange Formatting</h2></summary>

The Authorized Maintenance-Need Exchange is the set of rules set up by an organization for what they would like to share in their open multi-org environment. What they share is not raw data unless accepted and is set up to avoid exposing all underlying data and records and opposed records. These can be set up as coordination opportunity submissions and can be published, updated, or withdrawn. Missing information is not 0, it is nulled and allowable to Automatic Scenario Optimization with built rules and policies as priority for by-hand coordination. 

| Information Group Example | Example Underlying Records |
| --- | --- |
| Location | Coordinate Reference, Spatial Precision, Corridor Reference |
| Time | Preferred Dates, Earliest/Latest Permissible Dates, Duration, Dependencies, Unavailable Timeframes |
| Maintenance Needs | Work Type, Extent, Alternatives, Excavation Requirements, etc. |
|   |   |

</details>

<details>
<summary><h2>7. Planning Que</h2></summary>

</details>

<details>
<summary><h2>8. Coordination</h2></summary>

</details>

<details>
<summary><h2>9. Scenario Analysis</h2></summary>

</details>

<details>
<summary><h2>Evaluation</h2></summary>

</details>

<details>
<summary><h2>Constraint Optimization</h2></summary>

</details>

<details>
<summary><h2>Data Protection &amp; Security</h2></summary>

</details>

<details>
<summary><h2>Shared Workspace Environments</h2></summary>

</details>

<details>
<summary><h2>Reusability Across Cities &amp; Private Organizations</h2></summary>

</details>

<details>
<summary><h2>Initial Application vs. Long-Term Scope</h2></summary>

</details>

---

