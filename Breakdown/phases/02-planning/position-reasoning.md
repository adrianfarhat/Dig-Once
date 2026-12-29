<!-- feature_id: FD-0061 -->
# Position & Reasoning

> *This is the proposed position based on current research, analysis, and evidence*

<details>
<summary><h2>1. Position</h2></summary>

Infrastructure planning, construction, and maintenance data, when possible and appropriate, should work together to consider physical, financial, operational and pre-planned relationships between infrastructure. Rather than relying on individual assets and organizational responsibilities the plan is a coordination effort between existing single-asset requirements across the considerations. These relationship considerations include:

- Physical
- Financial
- Operational & Temporal
- Safety

The goal is not coordination for coordinations sake across all activities but determining whether coordinated efforts produce the same or better physical outcome, better financial sense, acceptable operational terms, and reliable safety methods rather than two or more single effort projects. See section 5 for "The Plan" on scope as I take this from high-level concept and break it down to low-level requirements and an actionable system.

</details>

<details>
<summary><h2>2. Reasoning</h2></summary>

<details>
<summary><h3>Infrastructure Systems are Physically Related but Independently Managed with "By-Hand" Coordination</h3></summary>

Roadways, water distribution, wastewater, electrical, telecommunications, and other infrastructure often occupy general space accross the same corridor while being managed by different organizations. Some organizations are private and some public. For the context of this document, departments within or between public entities, may also be referred to as organizations. Each of these organizations has their own goals, sometimes conflicting. Each have their own service requirements, information systems, service obligations, budgets, and decision-making autorities. 

Single-Asset decisions across organizations may create costs or operational hurdles for other organizations and can negatively impact not only the infrastructure but the publics ability to use the infrastructure as intended. Today, creating these coordination plans relies heavily on infrequent meetings or broken processes. These multi-asset plans may also take a significant amount of time, effort, and inherently, cost, to plan out and sometimes not work in the end as altering these plans may carry unacceptable risk, premature replacement, additional expenditure in some cases, and other operational issues.

</details>

<details>
<summary><h3>Planning Should Account for Future Requirements as well as Existing Projects when possible</h3></summary>

Construction coordination is often a delay and cost within itself. It can occur after organizational work has been scheduled already and create more work or become impossible due to budgets, contracts, and commitments already in line. 

The position we are investigating anticipates these propositions before they become secured based on future requirements and goals as well as existing projects where cross-organization asset data is available. Cross-organizational asset data is a key and open to internal organizational changes and protects data from crossing boundaries where it is not allowed. 

This approach acts when proper needs and requirements can be identified and exchanged with possible changing internal goals throughout individual organizational planning. This happens using condition assesments from different data sources when available, historical maintenance and cost records, operational monitering, and predictive modeling where possible. 

Predictions change and are not confirmed projects. The underlying project goals remain organizationally separate until a cross-organization scope is selected, defined, and approved from all parties. 



</details>

<details>
<summary><h3>Infrastructure Planning Continuously Updates</h3></summary>

</details>

</details>

<details>
<summary><h2>3. Proposition</h2></summary>

Organizations will retain existing information systems, analytical methods, maintenance policies, decision making authority, and proprietary data. 

Each organization should be able to use their own software and analytical tools at their will to evaluate asset conditions, predict future needs, estimate cost and determine acceptable intervention windows. The proposed step takes the formers authorized outputs and information each party is willing and creates predictive scenarios. Each part is modularized and only minimal reliance on outside modules between existing modules for some to allow for the scenarios to understand each part separately and create probability of success ratings. 

Each org would have a separate environment and shared environments for approved data and coordination and work to be done. There should be inventory of past, anticipated, proposed, approved, and active work in a geographically referenced system. This reference along with different network technologies (ie. esri utility networks) are the base that allow for single location and cross location effects to be managed across organizations. These single-asset to multi-asset relationships would be created to evaluate different spatial relationships and potential downstream temporal relationships, identify conflicts and opportunities, compare independent and coordinated scenarios, and create scenario-based recommendations to authorized personnel. 

Organizations remain separate running domain-specific assessmnets singularly and shared assessments only based on approved modules and data in both separate and shared staging environments that communicate. This creates openness without reliance on disclosure of assett inventory, internal telemetry, or proprietary models with the sole purpose of participation in coordination. Shared data can create better analysis but is not required. Environments are split into organizational and shared but not owned or operated by specific organizations to prevent data access fears. Organizational environments can be configured and shared environments configured into. 

</details>

<details>
<summary><h2>4. High-Level Requirements</h2></summary>

| Requirement | Reasoning |
| --- | --- |
| Independent Decision Authority | Organizations remain accountable for their own infrastructure and commitments. |
| Modular analysis | Predictive models and source systems should be replaceable without redesigning the whole coordination system. |
| Common Semantics | Exchanged information must retain consistent meaning, units, time references and uncertainty. |
| Dynamic Reassessment | New evidence should be able to change predicted needs and affected recommendations. |
| Comparative Evaluation | Independent work is a valid baseline; coordination must demonstrate its value. |
| Personal/Data Safety & Feasibility Prioritization | Mandatory engineering, legal and operational constraints must not be overridden by weighted preferences. |
| Configurable Priorities | Organizations should be able to express different objectives without changing the underlying observations or predictions. |
| Limited, Authorized Disclosure | Share information proportionate to the coordination task; retain sensitive information with its owner where feasible. |
| Traceability | Recommendations should be reproducible from their evidence, assumptions, rules and policy versions. |
| Reusability | Separate general system capabilities from individual city, vendor and domain configurations. |

</details>

<details>
<summary><h2>5. Initial Scope vs. Broad Scope ("The Plan")</h2></summary>


<details>
<summary><h3>Initial Scope</h3></summary>

The initial scope will lie between municipal roadway and wastewater infrastructure as these are more readily available data. I am doing this as there are clear relationships, the data is often public except IoT data, and it's simply more manageable in creating clear outputs requirements. I am easier able to test data integration, independent condition assessment and data normalization, spatial relationships, intervention timing, risk-adjusted scenario comparison and configurable prioritization between what is commonly handled by two city departments only. I will have to build out synthetic IoT data based on realistic data outputs and rates as well as use ai to scan city utility and street networks to create realistic placement and densities for different "devices" a city might actually use in process. See cd cities/Orlando/data for the full data plan. 

<details>
<summary><h4>City Selection</h4></summary>

I will use Orlando as a case study due to it's open GIS data on roadways and wastewater. 

</details>

<details>
<summary><h3>Broad Scope</h3></summary>

The Broad plan would be to use the modularity from the initial scope and develop individual parameters and requirements for different infrastructure asset typs, public and private companies, configurability across, open schema for cities to plug into through api's and/or grow and configure through sdks. 

</details>

</details>

</details>

<details>
<summary><h2>6. Analysis (System &amp; Business) Question</h2></summary>

- Can single organization and cross-org strategies be compared to a level of reliability to create minimal work for each organization when developing deeper compatibility analysis?
- What downstream impact significant changes to one organizations plans may have? Is it possible to realistically track small changes to prevent bloat over time?
- Are coordination efforts even reliable with limited underlying information disclosure? > *This is probably the most significant question as restrictions are rampant for different reasons in both private and public orgs*
- What is the risk this creates less planning efforts for a single project but analysis paralysis across a heap more of opportunities and how are these problems mitigated?
- Possible to use across different municipalities and operators? 

</details>

