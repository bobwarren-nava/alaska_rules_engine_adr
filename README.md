# Medicaid Rules Engine — System and Software Architecture

| Document attribute | Value |
|---|---|
| Version | 0.5 — Architecture proposal |
| Audience | Software engineers, solution architects, enterprise architects, security engineers, platform engineers, and technical policy owners |
| Status | For technical discussion; not an approved technology selection or production design |
| Current-state reference | IBM Operational Decision Manager (ODM) |
| Proposed direction | Open-standards-first, pluggable Decision Appliance with a stable API, language-specific SDKs, and independently governed policy releases |

## 0. Introduction: the Decision Appliance

Medicaid-related applications need to make consistent, explainable decisions from verified facts and authorized policy. Today that capability is associated with IBM ODM. The proposed architecture separates the business decision capability from the product that executes it.

The **Decision Appliance** is a portable, containerized software service that exposes a small, stable, domain-oriented decision API. Consuming applications use a developer-friendly SDK to submit typed facts and receive an outcome with reasons and an auditable receipt. Inside the appliance, an approved engine adapter executes the selected version of a decision model. The engine, policy artifacts, and consuming application can evolve independently within verified compatibility and security constraints.

The term *Decision Appliance* is a working architectural name, not a physical appliance, a vendor product, or a separate rules language. It identifies the deployable decision capability: API, application service, trusted engine adapters, model lifecycle integration, and decision provenance. Drools, Kogito, ODM, or another suitable evaluator may implement the internal execution behavior.

### 0.1 Architecture at a glance

```mermaid
flowchart LR
    C["Consuming application"]
    SDK["Decision SDK"]
    subgraph A["Decision Appliance"]
        API["Stable Decision API"]
        S["Decision service"]
        PORT["Engine execution port"]
        E["Approved engine adapter"]
        API --> S --> PORT --> E
    end
    POL["Approved, versioned policy artifacts"]
    J["Restricted decision journal"]
    C -->|"Typed request / result"| SDK
    SDK -->|"HTTPS / OpenAPI"| API
    POL -->|"Selected release"| S
    E -->|"Evaluation result"| S
    S --> J
```

Figure 0a. High-level pluggable appliance pattern. The application requests a business decision rather than invoking a product-specific rules engine. The SDK, the appliance's public contract, and the underlying engine adapter have distinct responsibilities. Rule authoring and release governance are shown in later diagrams.

An appliance can expose one or more named decision families. The initial implementation should be one bounded decision-service deployment with approved engines registered at startup. Independently scalable appliances can be introduced when warranted by domain ownership, rule lifecycle or performance; do not equate a DMN file with a required microservice.

### 0.2 Design principles

| Principle | Architectural implication |
|---|---|
| **1. Contract first** | Define business decisions, input/output schemas, reason codes, errors and compatibility in OpenAPI before binding to an engine. The API is the long-lived integration boundary. |
| **2. SDK-first developer experience** | Provide thin, typed Java and TypeScript clients with consistent authentication, timeouts, idempotency and error handling; do not require consumers to learn the engine's native API. |
| **3. Pluggable, not arbitrary** | Use an internal engine port and approved adapters. A client cannot choose an executable, class, model path, engine instance or ad hoc expression. Unsupported semantic profiles fail explicitly. |
| **4. Named decisions, not generic rule execution** | Call a business decision such as `evidence-review` through an operation named `evaluate`. Avoid native terms such as ruleset path, working memory or Kogito route in consumer contracts. |
| **5. Separate application deployment from policy deployment** | SDK/API, evaluator application, policy release and reference data have distinct identities, approval paths and compatibility checks. Deploying new code does not implicitly activate new policy. |
| **6. Explicit time and provenance** | Treat business effective date, recorded/knowledge time, policy release and reference-data version as first-class evaluation context. Pin them for the duration of evaluation and journal the actual execution binding. |
| **7. Deterministic, bounded execution** | Evaluate approved models against validated, immutable facts and explicit context. No ambient clock, uncontrolled I/O, arbitrary script execution, mutable shared facts or unbounded work. |
| **8. Secure by default** | Authenticate and authorize by decision and case scope, minimize sensitive inputs, independently approve/sign artifacts, isolate runtime and governance identities, and deny unapproved access. |
| **9. Explainable and accountable** | Return stable domain outcomes and reason codes; journal the exact policy and runtime provenance. A technical failure, missing evidence or unknown fact must not become a false negative eligibility determination. |
| **10. Portable, operable and incremental** | Use approved cloud/container infrastructure, standard artifacts and observable, testable deployments. Reuse proven components; migrate from ODM by decision family, and evolve only when measured need justifies complexity. |

### 0.3 What an application should see

The SDK exposes the decision as a named, typed operation, not the internal rules machinery.

```typescript
const result = await decisions.evidenceReview.evaluate(
  request,
  { idempotencyKey: operationId }
);
```

```java
var result = decisions.evidenceReview()
    .evaluate(request, requestOptions);
```

Underneath, both clients invoke the same versioned decision contract:

```http
POST /v1/decisions/evidence-review/evaluate
```

The consuming application specifies the decision, typed facts, source provenance, business as-of date and request identity, subject to the decision schema. The appliance determines the eligible approved policy release and evaluator binding, invokes the engine, validates the result and returns an evaluation receipt. The application uses the domain outcome in its own authorized workflow.

The normal SDK has no engine selector, arbitrary ruleset URI, rule-upload operation, direct model diagnostic endpoint, or production policy-management privileges. Historical replay and authorized retroactive reassessment belong to separate restricted APIs. A React frontend uses its authenticated backend/BFF rather than bypassing the decision service or processing authoritative eligibility logic locally. See Section 7 for the detailed API and SDK design. These calls and all rule examples are illustrative, not actual Medicaid eligibility rules.

## 1. Executive technical recommendation

The proposed architecture separates **business decision logic**, **decision execution**, **application integration**, and **rule governance**. It replaces the application-facing dependency on a specific business rules management system (BRMS) with a domain-oriented decision service.

The objective is not simply to replace IBM ODM with a cheaper rules interpreter. It is to preserve the capabilities necessary for administering Medicaid policy while reducing coupling to proprietary runtime APIs, specialized tooling, infrastructure, and licensing.

The recommended starting point is:

- **Decision modeling:** [Decision Model and Notation (DMN)](https://www.omg.org/spec/DMN/), an open Object Management Group (OMG) standard, including decision tables, Decision Requirements Diagrams (DRDs), and Friendly Enough Expression Language (FEEL) within an agreed compatibility profile. See [Section 8.1](#81-dmn-first-modeling) for origins, terminology, and references [R5], [R18–R20].
- **Primary candidate:** Apache KIE / Drools DMN, running behind a Java decision service. Evaluate the existing KIE authoring and scenario-testing tools, and compare direct embedding with Kogito service generation. Use native Drools production rules (DRL) only where demonstrated requirements cannot reasonably be expressed with DMN. See [Section 4.4](#44-drools-and-odm-detailed-capability-comparison), [Section 9.3](#93-proposed-rules-management-platform), and [Section 11.3](#113-execution-approach-embedded-drools-versus-kogito).
- **Secondary candidate:** Flowable's open-source DMN engine. Compare it with Drools using representative, migrated ODM rules.
- **Integration:** Versioned HTTP/JSON APIs described by OpenAPI, plus thin Java and TypeScript/JavaScript SDKs.
- **Deployment:** OCI container images on approved infrastructure using Kubernetes or an equivalent container platform; portability does not imply that every cloud or service is approved for federal information. Treat software deployment, policy release and activation as separate concerns, even when a policy is packaged inside an application image (Section 11.4).
- **Governance:** Version-controlled decision models, policy-source traceability, independent review, automated testing, signed immutable releases, and explicit activation. Implement a separate policy delivery pipeline for independently deployable rule artifacts; demonstrate activation without rebuilding or restarting the appliance (Sections 9.4–9.5 and 11.4.6).
- **Migration:** Put an ODM adapter behind the same decision contract first. Replace decision families incrementally using differential tests and shadow execution before production cutover.

A single decision service is the initial unit of deployment. Separate authoring/release components from the runtime trust boundary, but do not begin with a large fleet of microservices. The runtime can be split by domain or scaling needs later.

**Proposed architectural principle:** Rules are governed policy artifacts. The engine is an implementation detail. The decision API is the long-lived application contract.

## 2. Context and problem statement

### 2.1 Current-state baseline

IBM ODM provides a mature combination of decision modeling, rule authoring, governance, testing, deployment, and runtime execution. Its components include Rule Designer, Decision Center, and Rule Execution Server, with deployed RuleApps and rulesets [R1–R3].

The concerns raised for the current implementation are:

- Licensing and overall operating cost.
- Limited availability of team expertise and difficulties onboarding engineers.
- Friction in development and operational workflows.
- Dependence on vendor-specific artifacts, APIs, and tooling.
- Desire to integrate with independently developed applications across multiple languages and cloud environments.

These are reported concerns, not measured findings. The installed ODM version, actual license terms, deployment topology, rule inventory, authoring-user needs, incident history, and annual cost must be collected during discovery. The architecture should not assume that ODM lacks portability, automation, governance, or supported integration capabilities.

### 2.2 Why a business rules service?

Medicaid-related systems make decisions based on program requirements, statutory and regulatory policy, authoritative guidance, verified facts, effective dates, and exceptions. A decision service centralizes the implementation of these decisions without embedding changing business policy in every consumer application.

Illustrative decision families to inventory with domain owners:

| Decision family | Example responsibility (not a policy definition) |
|---|---|
| Eligibility and entitlement | Determine a scoped program eligibility or entitlement outcome from authoritative facts |
| Enrollment requirements | Evaluate required evidence, applicable windows, and program-specific conditions |
| Effective-period determination | Determine applicable dates and policy versions |
| Evidence and data completeness | Identify missing, inconsistent, stale, or unverified facts |
| Requirements and exceptions | Evaluate conditional obligations, exemptions, and exception paths |
| Review referral | Identify cases that require human review or additional information |

Medicaid is not one universal yes/no eligibility decision. Distinct programs, benefit parts, authorities, and business processes may have different decision outputs and ownership. The canonical contract should reflect those differences.

The CMS Medicaid General Information, Eligibility and Entitlement Manual is one source to inventory; the relevant statutes, regulations, manuals, transmittals, authoritative data sources, and program-specific guidance must be determined by qualified program and policy owners [R4]. **No example in this document implements Medicaid law or determines a person's actual eligibility.**

### 2.3 Goals and non-goals

| Goals | Non-goals |
|---|---|
| Reusable, language-neutral decision interfaces | Build a new inference engine from scratch |
| Explicit, deterministic and reproducible decisions | Convert every policy into a single universal rule model |
| Traceable policy provenance and effective-date handling | Automatically interpret statutory or regulatory text |
| Secure, independently reviewed rule changes | Allow unreviewed production rule editing |
| Open source where supportability and risk permit | Select software based on zero license cost alone |
| Cloud/container portability | Require multi-cloud active-active deployment |
| Incremental coexistence with ODM | Big-bang rewrite of all ODM rules |
| Accessible integration for Java and TypeScript teams | Run authoritative eligibility logic in an untrusted browser |
| Evidence for audits, review and correction | Replace case management, eligibility authority, notice generation or appeals workflows |

## 3. Architectural requirements

### 3.1 Functional

- Evaluate a named business decision using a versioned, typed input/output contract.
- Support decision dependencies, tabular decisions and deterministic expression evaluation.
- Represent a business outcome separately from technical success or failure.
- Return reason codes, evidence requirements, relevant policy references and an immutable decision receipt.
- Execute a specific historical rule release when authorized; select the correct effective policy release for ordinary evaluation.
- Validate models and data contracts; detect conflicting, incomplete or ambiguous rules before release where practical.
- Provide automated rule tests, scenario tests, release comparison and simulation against approved datasets.
- Allow policy specialists to review understandable decision models, with a documented approval path.
- Integrate with both existing ODM-backed decisions and new engine-backed decisions during transition.
- Support synchronous individual evaluations. Add controlled asynchronous batch evaluation only when justified by volume or operational requirements.

### 3.2 Quality attributes and proposed verification

Actual thresholds are to be set using production workload data, business criticality and authorization requirements. These are **initial PoC targets**, not service commitments.

| Attribute | Design requirement / initial evaluation target |
|---|---|
| Correctness | 100% of approved normative and regression cases pass before release; every observed ODM disagreement classified and resolved or explicitly approved |
| Determinism | Identical normalized facts, decision contract, pinned rule release, reference data snapshot, and runtime semantics yield equivalent canonical outcomes |
| Performance | Illustrative p95 service-side latency target of 100 ms for a representative warm single decision; separately measure gateway/end-to-end latency, p99, cold start, batch throughput and audit overhead |
| Availability | Establish SLA/SLO and recovery objectives from system criticality; exercise multi-replica failover, dependency loss and disaster recovery |
| Traceability | Every authoritative completed evaluation has a durable receipt linked to its rule and reference-data releases |
| Security | Authenticated and authorized calls, isolated release authority, signed artifacts, tested incident response, no sensitive data in general logs |
| Maintainability | A new engineer can run locally, add a model test and integrate through the SDK without specialist engine training |
| Portability | Build identical runtime artifact, then deploy to a second approved container environment without rewriting decision logic |
| Interoperability | Java and TS SDKs pass shared contract fixtures; candidate DMN engines pass the adopted semantic profile |
| Accessibility | Where a rule authoring or reviewer UI is introduced, validate applicable Section 508/accessibility requirements |

## 4. Technology alternatives

### 4.1 Distinguish the engine from a complete BRMS

A business decision engine evaluates rules. A BRMS commonly adds authoring, change management, testing, deployments, role management and operational tools. IBM ODM covers both. Selecting an open-source engine does not automatically supply an equivalent BRMS governance experience.

| Option | Model and integration | Strengths | Trade-offs / risks | Relative fit |
|---|---|---|---|---|
| **IBM ODM (baseline)** | Proprietary rule tooling, decision tables, RuleApps/rulesets, service and Java integration | Integrated Decision Center, deployment model, established enterprise support, existing investment and rule assets | Reported cost and onboarding friction; vendor-specific artifacts and expertise; existing contract must be examined | Retain during migration; benchmark fairly |
| **Apache KIE / Drools** | DMN/FEEL, native DRL, Java; package as a service | Open-source Apache 2.0 core; mature inference engine; expressive decisions; DMN promotes standards-based artifacts | DRL creates engine-specific coupling; JVM/dependency footprint; governance and secure authoring need integration; Apache KIE incubation and release/support posture require evaluation | **Lead candidate** |
| **Flowable OSS DMN** | Java-based DMN; also BPMN and CMMN engines | Apache 2.0 core; embedded or service deployment; useful path if case/workflow orchestration is needed | Validate FEEL features, hit policies, DRDs, conformance and semantic parity against the chosen profile; enterprise tooling costs may differ; workflow can overcomplicate standalone decisions | **Second candidate** |
| **Open Policy Agent (OPA)** | Declarative Rego over structured data, HTTP API, policy bundles | Apache 2.0; compact policy service; strong policy-as-code distribution and decision logging concepts | Rego is another specialist language; no equivalent analyst-oriented DMN model by default; translating business decision tables adds complexity | Good for authorization/platform policy; evaluate business logic only if code-first ownership fits |
| **Camunda 8** | DMN plus BPMN orchestration; managed or self-managed | Mature decision/workflow ecosystem, modeling and operational capabilities | Licensing is component- and version-dependent; key compiled self-managed components have proprietary production terms; wider platform than needed for pure decisions | Commercial benchmark if orchestration and tooling justify it |
| **Custom rules-as-code / lightweight evaluator** | Ordinary Java/TypeScript or a narrow schema-driven decision table interpreter | Familiar code, excellent local unit testing, low initial setup for a small bounded problem | High long-term risk of rebuilding semantics, schema validation, authoring, explainability, conflict detection, versioning, testing and support; custom DSL becomes another form of lock-in | Useful for simple deterministic helpers; avoid as the general BRMS replacement |

Sources for product capabilities, licenses and project status: [R1–R3], [R5–R12]. The license labels describe core projects or components, not every editor, distribution, extension, dependency, or support offering. Verify a pinned version's complete license and support terms before procurement or production approval.

### 4.2 Weighted decision framework

Do not assign numerical vendor scores until the team has tested actual rule artifacts. Rate each candidate on a 0–5 scale after evidence collection; use the weights below as a proposed starting point.

| Criterion | Weight | Evidence |
|---|---:|---|
| Correctness, expressive power and ODM semantic parity | 25% | Golden cases, conflicts, inference, effective periods, edge conditions |
| Rule governance, authoring, traceability and accessibility | 20% | End-to-end rule change demo by engineer and policy reviewer |
| Security, maintenance, licensing and supportability | 20% | SBOM, vulnerabilities, support lifecycle, CVE response, dependency/license inventory |
| Developer experience and integration | 15% | Java/TS SDK integration, local test, documentation, upgrade exercise |
| Cost and operating complexity | 10% | Actual infrastructure, subscriptions, migration, authoring and support labor |
| Performance, scale and portability | 10% | Representative load, failure tests, second deployment |
| **Total** | **100%** | |

Mandatory gates override the score: approved security posture, approved licensing, acceptable correctness, reliable provenance and audit, and an operational support owner. A low-cost engine that cannot faithfully evaluate policy is not viable.

### 4.3 Recommendation and caveats

Use DMN first. It is an OMG standard for modeling decisions and business rules, including tabular logic [R5]. DMN is especially promising for eligibility-related decision tables, decision dependencies and deterministic outcomes. Pin a compatible DMN/FEEL profile based on the PoC; do not assume universal portability between engines or versions.

Drools is the lead candidate because a Java runtime supports DMN and native production rules, allowing evaluation of more complicated ODM rule families. Apache KIE is identified as incubating in its documentation; incubation is a governance maturity consideration and is not a claim that Drools is immature [R6–R8]. Evaluate sustainable release, patching, support and upgrade arrangements.

Some ODM ruleflows or inference behaviors may need a native rule engine rather than a DMN model. If the discovery phase finds highly interconnected mutable facts, implicit chaining, agenda ordering or side effects, migrate those separately. Avoid forcing them into decision tables at the expense of correctness.

### 4.4 Drools and ODM: detailed capability comparison

ODM is an integrated enterprise BRMS; Drools is a rules and decision engine within the broader Apache KIE ecosystem. Comparing ODM with the Drools runtime alone unfairly understates the available open-source modeling and development tools while overstating what the runtime provides by itself. Evaluate the whole lifecycle, from policy authoring through release approval, runtime invocation, audit, remediation and support.

| Capability | IBM ODM | Apache KIE / Drools approach |
|---|---|---|
| Business rule vocabulary | Business Object Model (BOM), mapped to the Execution Object Model (XOM), with business-readable terms | Typed DMN input/output models, FEEL and domain vocabulary; DRL authored against typed Java facts or rule data |
| Rule authoring | BAL action rules and decision tables in Rule Designer / Decision Center | DMN decision tables and expressions; DRL source; Excel-based DRL decision tables |
| Developer tooling | Rule Designer, an Eclipse-based IDE | KIE extensions for VS Code; ordinary Maven-based projects and Java testing |
| Browser authoring | Decision Center business console | KIE Sandbox and standalone embeddable editors; organization-specific workflow integration |
| Testing and model analysis | Scenario tests, validation and integrated simulation | KIE Test Scenario Editor, JUnit/engine tests, DMN static analysis for certain gaps and overlaps; implement release gates and domain simulation |
| Execution | Rule Execution Server manages deployed RuleApps, rulesets, versions, sessions and administration | Embeddable Java DMN/DRL runtime; optional Kogito-generated services; own lifecycle and release resolution policies |
| Service interface | Hosted decision services and client APIs | Direct Java invocation or Kogito-generated HTTP endpoints; expose through canonical decision service and SDK |
| Rule change lifecycle | Decision Center branching, release/change/validation activities, review roles | Integrate enterprise Git, CI/CD, approvals, policy metadata, immutable artifacts and activation |
| Execution traces | Configurable Decision Warehouse / execution monitoring | Engine-level diagnostic/results and listeners as applicable; implement restricted, durable domain decision journal and replay |
| Deployment | ODM release configuration and runtime administration | OCI image deployment and/or independently verified rule releases, subject to chosen runtime capabilities |
| Support | Commercial product support under applicable agreement | OSS engineering ownership, optional supported distribution or maintenance contract |

Sources: [R1–R3], [R6–R8], [R12], [R21–R28]. Actual equivalence depends on the installed ODM configuration, selected KIE version, deployment and user workflows. No comparative throughput, authoring lead time, maintenance cost or license savings have been measured.

#### 4.4.1 Authoring: vocabulary, domain types and rule representation

ODM action rules are authored using Business Action Language (BAL) against a business vocabulary. The BOM exposes concepts understandable to rule authors; the XOM represents executable application data and objects. BOM-to-XOM mappings link the business-facing model to runtime objects. This can be valuable for policy specialists, but the mapping, verbalization and runtime semantics become migration dependencies. [R21]

Do not mechanically convert each BOM class or BAL phrase into a Drools class or method. Identify the canonical decision inputs, authoritative data provenance, domain terms, outputs and rule semantics. Preserve source policy mapping and the business meaning, rather than proprietary model structure.

Drools supports three relevant representations:

| Representation | Appropriate use | Trade-offs |
|---|---|---|
| **DMN with FEEL** | Deterministic decisions, decision tables, explicit dependencies, reviewable conditions and outcomes | Standardized model provides portability opportunities; verify version/profile, null semantics and actual editor/runtime compatibility |
| **Drools Rule Language (DRL)** | Production rules, fact matching, inference, chained rules and requirements not naturally represented in DMN | Expressive but engine-specific; requires Java/Drools skills and code-level security review; rule action ordering and fact mutation must be tested |
| **XLS/XLSX Drools decision tables** | Existing spreadsheet-oriented rules or controlled structured rule entry | Compiled to DRL; not equivalent to DMN tables; format, generated semantics and workbook review need explicit controls |

For the fictional evidence-review family in Section 8, a conditional BAL-like action rule might conceptually read: if the evidence is unknown and records are consistent, set the outcome to NEEDS_INFORMATION. Equivalent *isolated rule intent* can be illustrated in DRL as follows:

```java
// Illustrative DRL fragment, not actual Medicaid policy.
// Domain types and package/import configuration omitted.
rule "ER-002 - Unverified evidence"
when
    Evidence(
        status == "UNKNOWN",
        recordConsistency == "CONSISTENT"
    )
then
    insert(new ReviewResult(
        "NEEDS_INFORMATION",
        "EVIDENCE_UNVERIFIED"
    ));
end
```

This demonstrates a production rule that inserts a result fact, not a complete decision family or equivalent migration. An implemented adapter must validate the result cardinality, map it into the canonical decision response, and test interactions with all other rules. The DMN alternative in Section 8 explicitly defines a UNIQUE hit policy and covers the illustrated enumeration set; DRL does not acquire those table semantics automatically.

Prefer DMN for directly computable decisions. Keep DRL where inference and fact relationships genuinely require it. DRL should be treated as executable application code, not untrusted policy text: prohibit unrestricted Java calls, I/O, ambient clock/randomness, dynamic class loading and externally controlled scripts; review the exact executable surface and enforce defense in depth. Restrict rule authoring and execution to approved artifacts and isolated runtime permissions. Do not assume a rule engine is a sandbox. [R22]

#### 4.4.2 Execution: ODM managed rulesets versus a Java engine

ODM supplies a managed execution environment and tools to deploy and operate rulesets. Drools can instead execute within the decision service's Java process, reducing the need for a separate engine-server network hop. [R3], [R23]

| Drools execution mode | Description | Proposed use |
|---|---|---|
| DMN runtime | Evaluates a selected decision model and its dependencies against provided input data | Default for deterministic Medicaid-related decision families |
| Stateless KIE session | Single-shot invocation using fresh per-execution working memory; rules may still interact within that execution | Approved DRL families that can be evaluated independently |
| Stateful KIE session | Retains working memory across invocations to support incremental inference/event use cases | Exception only when a defined requirement justifies persistent session state |
| Phreak-based rule execution | Matches facts and evaluates scheduled rule activations; rule updates may affect subsequent activations | Appropriate for DRL inference, with explicit agenda and fact-mutation semantics |

Stateless session scope is not equivalent to deterministic behavior by itself: rules may still access mutable globals, side-effecting methods, clock state or order-dependent conditions. Use isolated request state, immutable inputs where practical, bounded execution and an approved extension surface. Pin model, runtime semantics, reference data and effective policy version per evaluation.

The internal adapter (Section 7.6) owns preparation, execution, diagnostic mapping and lifecycle. Cache immutable prepared models by digest; use fresh scoped evaluation contexts. Explicitly verify thread-safety, resource limits, session disposal, and behavior of rule chaining in the candidate release. Never retain beneficiary facts in a shared stateful session between independent cases.

For DMN static analysis, Apache KIE documents gap/overlap analysis for decision tables; use this in release validation, alongside normative and property tests. Such analysis cannot establish that real-world statutory policy has been correctly interpreted. [R6], [R12]

#### 4.4.3 Cloud-native service option: Kogito

[Apache KIE Kogito](https://kie.apache.org/kogito/) is a cloud-native automation project that integrates decisions and rules with Java service frameworks. Its documented service generation can produce HTTP endpoints for DMN models, including model-level and defined decision-service evaluations. [R24]

Kogito is not a competing rules algorithm: it is a candidate **application framework and deployment approach** around the underlying Drools decision and rules engines. It is not needed to embed Drools. Kogito's advantages are generated service integration, Java framework conventions, local development support and optional add-ons, not an assumed improvement in equivalent DMN/DRL evaluation speed.

For a DMN model, Kogito documents generated model-level and named decision-service endpoints, including business-domain responses and richer DMN result diagnostics:

| Generated endpoint pattern | Purpose |
|---|---|
| `POST /{modelName}` | Evaluate a DMN model |
| `POST /{modelName}/{decisionServiceName}` | Evaluate a defined decision service |
| `POST /{modelName}/dmnresult` | Evaluate with detailed model diagnostics |
| `POST /{modelName}/{decisionServiceName}/dmnresult` | Evaluate a named decision service with diagnostics |
| `GET /{modelName}` | Model introspection |

Source: [R24]. Actual generated paths, marshaling and return values depend on the model and selected framework/version. These endpoints are useful for local development and internal service integration, **not** the external Decision Appliance contract. Do not generate the application SDK directly from a mutable model-generated endpoint. Generate client bindings from the appliance's owned OpenAPI contract, with ergonomic typed facades on top.

For comparison, direct embedding uses the engine's Java API (e.g., KIE container, DMN runtime, model selection and context creation) and explicit result mapping [R29]. A Kogito-based service can handle parts of this integration through its build and framework conventions. Both require canonical authorization, release resolution, outcome normalization and durable audit. Refer to Sections 11.3–11.4 for the packaging and activation decision.

A direct-embedding adapter might invoke the engine roughly as follows (illustrative; omit initialization and error-handling details here):

```java
DMNRuntime runtime =
    KieRuntimeFactory.of(container.getKieBase())
        .get(DMNRuntime.class);

DMNModel model = runtime.getModel(namespace, "EvidenceReview");
DMNContext context = runtime.newContext();
context.set("EvidenceStatus", "UNKNOWN");
context.set("RecordConsistency", "CONSISTENT");

DMNResult nativeResult = runtime.evaluateAll(model, context);
```

A private Kogito-generated endpoint for a corresponding model might instead receive:

```http
POST /EvidenceReview
Content-Type: application/json
```

```json
{
  "EvidenceStatus": "UNKNOWN",
  "RecordConsistency": "CONSISTENT"
}
```

These examples illustrate the invocation difference, not a complete implementation. In both cases, the appliance validates and maps the native outcome, diagnostics and policy provenance into its own typed response; clients continue calling `POST /v1/decisions/evidence-review/evaluate`. Neither example implements actual Medicaid policy.

#### 4.4.4 Supported distribution option: IBM BAMOE

IBM also offers [Business Automation Manager Open Editions (BAMOE)](https://www.ibm.com/docs/en/ibamoe/9.4.x?topic=architecture-product-overview), a commercial business automation platform based on open technologies and formats including DMN, DRL, BPMN and spreadsheets. IBM's browser-based BAMOE Canvas is based on Apache KIE Sandbox and supports collaborative Git-backed model authoring. [R28]

BAMOE is not equivalent to ODM and should not be assumed to replace all Decision Center features. It is a useful commercial comparison **within the same general open-model architecture**: it may reduce the engineering and commercial-support burden without tying consumer applications to a vendor runtime API.

Compare:

- Apache KIE components directly, with named internal maintenance ownership or contracted support.
- BAMOE or another verified supported distribution, with its actual runtime and authoring feature set, licensing, supported versions, technical support and vulnerability-remediation commitments.
- Retaining ODM where its existing integrated governance or complex inference capabilities remain economically or operationally preferable.

Request contract-specific costs and support commitments; verify the precise release/package license, dependencies, deployment options, security evidence, functional compatibility and exit/export provisions. Do not presume that a supported distribution is free or that its rule tooling has feature parity with ODM.

## 5. Architectural patterns and trade-offs

| Pattern | Pros | Cons | Proposed use |
|---|---|---|---|
| Engine embedded in every consumer | No network round trip; simple for one Java service | Per-language integration, duplicated rule distribution, inconsistent versions, more security and audit burden | Not default; only approved specialized/offline use |
| Central decision service with SDKs | One contract, independent release, consistent auditing, language-neutral clients | Network/dependency availability, service operations, latency | **Default** |
| Sidecar/locally colocated evaluator | Low latency, potentially resilient network topology | Replica/version consistency, bundle distribution, audit delivery, operational overhead | Later if measurements justify |
| Independently deployable rule-family services | Separate ownership and scaling, smaller blast radius | More deployment units, cross-domain contracts, distributed dependency risks | Evolution path when clear domain boundaries emerge |
| Fully managed commercial decision platform | Vendor-managed operations and support, established authoring tools | Subscription and procurement, dependency and authorization constraints | Compare on total cost and approved capability |

The service pattern does not preclude embedding the chosen Java rules engine **inside the decision service**. This is the recommended initial implementation: a small Java HTTP service hosting a local engine adapter, with external governance and audit persistence. It does not require a network hop to a second rules runtime.

## 6. Logical system architecture

### 6.1 Context and trust boundaries

```mermaid
flowchart LR
    subgraph Consumer["Consumer application boundary"]
        UI["Web UI / caseworker"]
        BFF["Application backend / BFF"]
        J["Java services"]
        N["Node / TypeScript services"]
        UI --> BFF
    end
    AUTH["Agency identity / workload identity"]
    subgraph Runtime["Decision runtime boundary"]
        API["Decision API / gateway"]
        SVC["Decision service"]
        CAT["Approved release catalog"]
        AD["Engine adapter"]
        DMN["DMN / Drools runtime"]
        LEG["ODM adapter (transition)"]
        AUD["Restricted decision journal"]
        API --> SVC
        SVC --> CAT
        SVC --> AD
        SVC --> AUD
        AD --> DMN
        AD --> LEG
    end
    subgraph Governance["Rule governance / release boundary"]
        EDIT["Rule authors and policy reviewers"]
        GIT["Versioned models + tests"]
        PIPE["Validation / approval / signing"]
        REG["Immutable artifact registry"]
        EDIT --> GIT --> PIPE --> REG
    end
    SRC["Authorized source systems / evidence"]
    ODM["Existing ODM runtime"]
    SIEM["Authorized security monitoring"]
    BFF -->|"SDK / HTTPS"| API
    J -->|"Java SDK / HTTPS"| API
    N -->|"TS SDK / HTTPS"| API
    AUTH --> API
    SRC -->|"Verified facts"| BFF
    SRC -->|"Verified facts"| J
    SRC -->|"Verified facts"| N
    REG -->|"Verified immutable release"| CAT
    REG -->|"Read-only retrieval"| SVC
    LEG --> ODM
    AUD -->|"Redacted security events"| SIEM
```

Figure 1. Logical architecture. Client applications retrieve verified evidence through approved integrations; the decision service evaluates normalized facts. Release governance and runtime execution occupy separate trust boundaries. A Node backend can use the same contract as a Java service.

**Boundary decisions**

- The browser never receives the authoritative rules runtime or unrestricted decision endpoint credentials. It talks to its authenticated backend/BFF, which enforces the user's entitlement to submit or view a particular case.
- The consumer owns authorized data retrieval, identity linkage, case workflow and applicant-facing interaction. The rules service owns normalization validation, rule selection, deterministic evaluation and decision provenance.
- Runtime components can only read approved rule releases. They cannot edit rules, promote releases, or obtain broad authoring credentials.
- The engine receives validated facts and approved model artifacts. No network calls, changing system clock, random values or mutable external side effects inside rule evaluation.
- Use separate domains and authorization scopes for business eligibility rules versus platform/security policy (OPA may be independently useful).
- The decision is a technical recommendation or authoritative outcome only within its defined program/decision scope. The responsible application or human process handles notices, corrections, appeals and downstream actions.

### 6.2 Decision service component design

```mermaid
flowchart TB
    H["HTTP resource / authentication context"]
    APP["Decision application service"]
    VAL["Contract validator + normalizer"]
    RES["Release resolver"]
    M["Model cache / compiler"]
    SPI["DecisionEngine SPI"]
    D["Drools DMN adapter"]
    F["Flowable DMN adapter (PoC)"]
    O["ODM adapter (migration)"]
    R["Canonical result / reason mapper"]
    AUD["Decision journal + outbox"]
    E["Audit / replay access service (restricted)"]
    H --> APP
    APP --> VAL
    APP --> RES
    RES --> M
    APP --> SPI
    M --> SPI
    SPI --> D
    SPI -. alternative .-> F
    SPI -. legacy .-> O
    APP --> R
    APP --> AUD
    E --> AUD
```

Figure 2. Software-level ports and adapters. Only a configured adapter handles a given authoritative evaluation; comparison mode is an explicit migration capability, not a default multi-engine chain.

| Component | Responsibility |
|---|---|
| HTTP resource | Authentication/authorization, request limits, OpenAPI contract, correlation, safe errors |
| Decision application service | Coordinates validation, release resolution, evaluation, canonical result and durable receipt |
| Fact validator | JSON schema validation, types, requiredness, provenance and consistency checks |
| Release resolver | Deterministic approved version selection by decision family, effective/as-of date and release knowledge context |
| Model loader/cache | Signature/digest validation, type/model validation, pre-compilation and immutable cache keyed by release digest |
| Engine SPI | Small internal port for loading and evaluating approved decision artifacts |
| Engine adapters | Translate domain facts to the specific engine and translate native diagnostic/output values back |
| Result mapper | Stable domain outcome, reasons, evidence requirements and traceable policy/rule references |
| Decision journal/outbox | Idempotency, authorized replay record, durable receipt and asynchronous redacted event publishing |
| Restricted replay/administration API | Access-controlled retrieval, comparison and historical re-evaluation; no public arbitrary model operations |

**Do not build a universal engine API.** Expose named domain decisions, not generic working memory, script evaluation, arbitrary expression execution, or native rule objects. Internally, adapters have an explicit capability matrix; an engine that cannot execute a particular semantic profile cannot transparently substitute for another.

A pragmatic Java package/module layout:

```text
decision-platform/
  contracts/                  # OpenAPI, JSON Schema, reason-code registry
  decision-domain/            # IDs, facts, results, release metadata
  decision-application/       # orchestration, ports, validation
  decision-engine-spi/        # capability + evaluate interface
  engine-drools-dmn/
  engine-flowable-dmn/        # optional PoC
  engine-odm/                 # transitional
  decision-api/               # HTTP adapter, auth, limits, error mapping
  decision-persistence/       # journal, release catalog, outbox
  rule-bundles/
    evidence-review/          # illustrative decision family
      models/
      tests/
      release-manifest.yaml
  sdk-java/
  sdk-typescript/
  deployment/                 # OCI build, Helm/manifests, environment config
```

The SDKs are small client libraries, not rule runtimes. The service can use Spring Boot or Quarkus, selected according to organizational standards and validated JDK/dependency compatibility. Use a supported JDK LTS version rather than choosing the newest version by default.

## 7. Canonical decision contract and SDKs

### 7.1 API design

Use an OpenAPI-first contract with JSON Schema, semantic versioning and generated lower-level clients wrapped by a hand-designed SDK facade. Version interfaces outside engine artifacts; a policy change does not require an SDK release if input/output contracts remain compatible.

| Operation | Scope and behavior |
|---|---|
| `POST /v1/decisions/{decisionId}/evaluate` | Synchronous, authorized, named evaluation; server resolves release; idempotency supported |
| `GET /v1/decisions/{decisionId}/metadata` | Safe contract and decision metadata for authorized consumers; no private rule internals |
| `GET /v1/evaluations/{evaluationId}` | Restricted receipt/review access with object-level authorization |
| `POST /v1/replays` | Separate privileged endpoint for historical reconstruction or controlled comparison; explicit pinning |
| `POST /v1/batches` | Optional later; bounded asynchronous processing, status and authorized result retrieval |
| `GET /health/live`, `GET /health/ready` | Platform-only health probes; readiness checks approved release availability |

The API uses distinct outcome types for each decision family. It preserves the difference between successful ineligibility, inconclusive evidence and service failure. HTTP 200 means evaluation completed, not that a person is eligible. Use stable machine-readable error codes and RFC 9457 Problem Details for transport/validation failures.

### 7.2 Example request

The example uses a **fictional evidence-review decision**, not a Medicaid eligibility rule. Dates, reason codes, facts, outcomes, policy IDs and digests throughout the example are illustrative.

```http
POST /v1/decisions/evidence-review/evaluate
Content-Type: application/json
Authorization: Bearer <authorized-workload-token>
Idempotency-Key: 4d88c2e1-421b-4a17-a573-9cc74ab82b27
```

```json
{
  "schemaVersion": "1.0",
  "caseReference": "case-token-8103",
  "asOfDate": "2026-12-15",
  "facts": {
    "evidenceStatus": "UNKNOWN",
    "recordConsistency": "CONSISTENT"
  },
  "factProvenance": {
    "source": "approved-evidence-service",
    "snapshotId": "snapshot-51",
    "observedAt": "2026-12-15T18:45:00Z"
  }
}
```

Production schemas use a separate typed `facts` definition per decision; control provenance at field level when sources differ. A client assertion that data is authoritative is not sufficient; authenticate the source and validate caller scope and data provenance. Use opaque identifiers rather than raw beneficiary identifiers where possible.

### 7.3 Example completed response

```json
{
  "evaluationId": "eval-9a32c",
  "decisionId": "evidence-review",
  "schemaVersion": "1.0",
  "status": "COMPLETED",
  "outcome": "NEEDS_INFORMATION",
  "asOfDate": "2026-12-15",
  "evaluatedAt": "2026-12-15T18:45:03Z",
  "release": {
    "version": "2.3.1",
    "artifactId": "evidence-review-2.3.1",
    "effectiveFrom": "2026-12-01",
    "referenceDataVersion": "2026-12-01.1"
  },
  "reasons": [
    {
      "code": "EVIDENCE_UNVERIFIED",
      "ruleId": "ER-002",
      "policyReference": "ILLUSTRATIVE-POLICY-001"
    }
  ],
  "requiredEvidence": ["VERIFICATION_STATUS"]
}
```

The restricted journal additionally records artifact and runtime image digests, normalized input provenance, relevant model/node or rule identifiers, activation history and trace metadata. Public/application responses intentionally omit unrestricted internal traces and raw beneficiary data.

| Situation | Outcome or error | Handling |
|---|---|---|
| Evaluation yields a confirmed domain result | `COMPLETED` + family-specific result | Consumer applies authorized business workflow |
| Required business evidence is unknown | `COMPLETED` + `NEEDS_INFORMATION` or `REVIEW_REQUIRED` | Follow approved evidence/review path; not denial |
| Malformed request or wrong contract type | HTTP 400 or 422 | Correct request; do not retry automatically |
| Unauthorized request | HTTP 401/403 | Authenticate/authorize; avoid leaking case existence |
| Same idempotency key, different payload | HTTP 409 | Correct request or issue a new key |
| Missing approved release, engine unavailable or durable journal unavailable | HTTP 503 (or suitable typed technical error) | Bounded retry with same key; route to operational review if unresolved |
| Evaluation exceeded configured bound | HTTP 504 or documented equivalent | Alert / controlled retry; never invent a business outcome |

Define exact error mapping and timeout behavior in the contract. Never treat a missing fact, engine exception, unavailable authoritative data source, or timeout as a negative eligibility result.

### 7.4 Java SDK (illustrative interface)

```java
// Application code, independent of Drools, Flowable and ODM.
// Credential is supplied by the application's approved workload identity.
DecisionClient client = DecisionClient.builder()
    .baseUri(URI.create(config.decisionServiceUrl()))
    .credentialProvider(workloadIdentity)
    .requestTimeout(Duration.ofSeconds(3))
    .build();

var request = new EvidenceReviewRequest(
    "case-token-8103",
    LocalDate.parse("2026-12-15"),
    new EvidenceReviewFacts(
        EvidenceStatus.UNKNOWN,
        RecordConsistency.CONSISTENT
    ),
    provenance
);

DecisionResult<EvidenceReviewOutcome> result =
    client.evidenceReview().evaluate(request, requestOptions);

switch (result.outcome()) {
    case NEEDS_INFORMATION -> requestEvidence(result.requiredEvidence());
    case REVIEW_REQUIRED -> routeForReview(result.evaluationId());
    case READY_FOR_REVIEW -> continueWorkflow(result.evaluationId());
}
```

The SDK provides a typed decision facade, validation, correlation, bounded timeouts, authentication-provider hooks, stable errors and retry policy. It does not decide which policy version is legally applicable. Methods for overrides/replay belong to a separate restricted client.

### 7.5 TypeScript SDK (server-side example)

```typescript
// Node service / BFF, not an authoritative browser-side evaluator.
import { createDecisionClient } from "@agency/decision-sdk";

const client = createDecisionClient({
  baseUrl: config.decisionServiceUrl,
  tokenProvider: workloadIdentity.getAccessToken,
  timeoutMs: 3000,
});

const result = await client.evidenceReview.evaluate(
  {
    caseReference: "case-token-8103",
    asOfDate: "2026-12-15",
    facts: {
      evidenceStatus: "UNKNOWN",
      recordConsistency: "CONSISTENT",
    },
    factProvenance: provenance,
  },
  { idempotencyKey: requestId }
);

if (result.outcome === "NEEDS_INFORMATION") {
  await requestEvidence(result.requiredEvidence, result.evaluationId);
}
```

A React application displays approved outcomes and human-readable explanations returned by its server. It must not duplicate eligibility policy in form code, make privileged calls directly, or store protected decision history in local storage.

### 7.6 Internal engine adapter contract

```java
public interface DecisionEngine {
    EngineCapabilities capabilities();

    // Prepare/verify an approved immutable artifact or deployed binding;
    // preparation alone does not activate policy.
    PreparedModel prepare(VerifiedRuleArtifact artifact);

    // No implicit clock, network access or mutable shared facts.
    EngineResult evaluate(
        PreparedModel model,
        DecisionId decision,
        NormalizedFacts facts,
        EvaluationContext context
    );
}
```

Adapters are registered at service initialization from approved application code, not dynamically installed by clients. `PreparedModel` is an internal prepared execution handle: for embedded Drools it may hold an immutable compiled model; for an image-packaged Kogito service it may hold a verified binding to the approved deployed model and runtime target. It does not imply every engine can dynamically load an artifact. The application service resolves and authorizes the release before calling the adapter; the adapter must verify that the evaluated model/runtime match the pinned execution binding. Define thread-safety and lifecycle requirements explicitly; per-request state must not leak across concurrent evaluations. Engine-specific runtime objects and result traces are translated to domain types.

The same contract supports `DroolsDecisionEngine`, `KogitoDecisionEngine` (if selected) and `OdmDecisionEngine` (during migration), with engine-specific capability declarations and preparation logic. A same-process Kogito integration may use its supported in-process mechanisms; an independently deployed Kogito adapter can invoke a restricted private generated service endpoint. Neither path changes the SDK or lets consumers bypass approval, authorization or journaling.

Compatibility rules: new optional response fields may be added; changes to decision meaning, required fields, or value semantics need explicit contract review. Never reuse a reason code for a materially different meaning. Publish SDK artifacts to the organization's approved Maven and npm repositories, with release notes and a compatibility matrix.

## 8. Business rule modeling and data semantics

### 8.1 DMN-first modeling

#### 8.1.1 Origin, scope and terminology

**Decision Model and Notation (DMN)** is an open modeling standard published by the **Object Management Group (OMG)**, the standards organization also responsible for Unified Modeling Language (UML) and Business Process Model and Notation (BPMN). OMG announced the adoption of the DMN submission in January 2014; the first formal specification, DMN 1.0, was published in September 2015. The initiative drew on established decision-modeling and business-rules practices across industry, including participation from IBM and FICO. Decision tables and decision dependency modeling predate DMN; its contribution is a common notation and formal execution semantics. [R18–R19]

For engineers familiar with UML, the following distinction helps establish the scope of the standard:

| Standard | Primary purpose |
|---|---|
| UML — Unified Modeling Language | Model the structure and behavior of software and systems |
| BPMN — Business Process Model and Notation | Model activities, sequencing, events and business process orchestration |
| CMMN — Case Management Model and Notation | Model adaptive, case-oriented work |
| DMN — Decision Model and Notation | Model business decisions, their dependencies, and the logic used to determine outcomes |

DMN complements BPMN and CMMN but does not require either. For the proposed architecture, DMN models can be evaluated independently by the decision service; introducing a workflow engine is not a prerequisite. Calling an eligibility decision is distinct from orchestrating an enrollment workflow.

DMN defines several related concepts:

| Concept | Meaning |
|---|---|
| **Decision Requirements Graph (DRG)** | The graph of decisions, input data, reusable business knowledge and knowledge sources, including their dependencies |
| **Decision Requirements Diagram (DRD)** | A graphical view of all or part of the DRG, used to understand and document decision dependencies |
| **Decision table** | Tabular decision logic; rules specify input conditions and output values. An explicit hit policy defines behavior when multiple rules match |
| **FEEL — Friendly Enough Expression Language** | A standardized domain-specific expression language for calculations, conditions, dates, lists, contexts and decision logic |
| **DMN XML** | A standards-based, machine-readable representation of a DMN model, enabling interchange and version control across compatible tools |

The DRD defines **which decisions and dependencies exist**; decision tables and FEEL define **how outputs are derived from inputs**. A DMN engine implements the model semantics. A complete BRMS additionally provides lifecycle, governance, authoring and operational capabilities. These layers are distinct.

The following FEEL examples illustrate the notation without implementing Medicaid policy:

| Expression | Meaning |
|---|---|
| `if evidenceStatus = "VERIFIED" then "READY_FOR_REVIEW" else "NEEDS_INFORMATION"` | Conditional result |
| `applicationDate >= effectiveDate` | Compare two date values |
| `[100..500]` | Inclusive numerical interval |
| `every item in documents satisfies item.verified = true` | Test a condition across a collection |

The proposed **DMN/FEEL compatibility profile** is an architectural constraint, not a separate OMG standard. Select a common DMN version, FEEL capabilities, hit policies, type semantics and allowed extension functions; validate these against each candidate engine. Do not equate this profile with S-FEEL, the simplified expression subset in the DMN specification. OMG notes that complete decision models commonly require capabilities beyond S-FEEL. A constrained profile may therefore use full FEEL features where justified, while avoiding engine-specific extensions and unsafe or non-deterministic behavior. [R20]

Standardized artifacts improve the opportunity for portability but do not guarantee identical behavior between engines. Conformance testing, domain-specific fixtures and explicit capability constraints remain necessary. Drools also supports native production rules (DRL), which may be useful for inference-based ODM rule families that cannot naturally be represented by DMN. [R6], [R12]

**Standards and implementation references**

- [OMG: DMN overview](https://www.omg.org/dmn/) — introductory material and purpose.
- [OMG: DMN specification and versions](https://www.omg.org/spec/DMN/) — normative specifications and machine-readable artifacts.
- [OMG: DMN 1.0 (2015)](https://www.omg.org/spec/DMN/1.0) — historical first formal release.
- [OMG: DMN 1.5 specification, clauses 6–10](https://www.omg.org/spec/DMN/1.5/PDF) — DRG/DRD, decision logic, decision tables, S-FEEL and FEEL; cited for conceptual background, not as the mandated deployment version.
- [Apache KIE: Drools DMN implementation and conformance](https://kie.apache.org/components/drools/drools_dmn/) — example engine implementation and conformance testing.

#### 8.1.2 Applying the model to a decision family

Use a decision requirements diagram to model dependencies, then explicit decision tables or FEEL expressions for each decision. Prefer small, named decisions with well-defined inputs and typed outputs.

```mermaid
flowchart BT
    IN1["Input: verified evidence status"]
    IN2["Input: record consistency"]
    D1["Evidence assessment"]
    D2["Record assessment"]
    P["Approved policy parameters"]
    D3["Evidence review outcome"]
    IN1 --> D1
    IN2 --> D2
    D1 --> D3
    D2 --> D3
    P --> D3
```

Figure 3. Illustrative decision dependency graph, not an actual eligibility policy.

Example review decision table with hit policy **UNIQUE**. Its rows are mutually exclusive and collectively cover the illustrated enumerations. A dash means any allowed value.

| Rule ID | Record consistency | Evidence status | Outcome | Reason code |
|---|---|---|---|---|
| ER-001 | INCONSISTENT | — | REVIEW_REQUIRED | RECORD_CONFLICT |
| ER-002 | CONSISTENT | UNKNOWN | NEEDS_INFORMATION | EVIDENCE_UNVERIFIED |
| ER-003 | CONSISTENT | VERIFIED | READY_FOR_REVIEW | EVIDENCE_CONFIRMED |

Input types: record consistency must be CONSISTENT or INCONSISTENT; evidence status must be UNKNOWN or VERIFIED. If new values are introduced, the table and tests must be updated deliberately. This example deliberately says nothing about an actual Medicaid eligibility threshold or outcome.

For real rules:

- Specify hit policy (e.g., UNIQUE, COLLECT) explicitly. Reject unexpected overlapping matches or missing matches unless policy defines an intentional outcome.
- Use explicit enumerations and three-valued semantics where appropriate; distinguish missing, unknown, false, not applicable and conflicting evidence.
- Avoid spreadsheet-cell position dependencies, implicit priority, side effects, or ambient runtime time.
- Use fixed decimal arithmetic, defined rounding, canonical units and date semantics where required. Define timezone and boundary semantics for timestamps; use date-only fields where policy is based on calendar dates.
- Constrain FEEL features to an adopted, testable profile. Verify candidate engines against actual models and conformance fixtures.
- Use shared tested business knowledge models when they express genuine reusable policy. Avoid a general-purpose framework that hides the policy from reviewers.
- Permit native DRL only for justified inference patterns; isolate it in its own release profile, review it as executable code, and record portability limitations.

### 8.2 Versioning and effective time

Maintain independent identifiers for:

| Identifier | Purpose |
|---|---|
| Decision ID | Stable name and accountable domain owner |
| Contract version | Input/output shape and semantics exposed to clients |
| Rule release version and digest | Immutable model, dependencies and decision semantics |
| Effective interval | When the policy applies to the decision's subject date |
| Approved/recorded time | When the organization learned, reviewed and approved the version |
| Activation history | When a release was actually available/selected in a runtime environment |
| Reference data version and digest | Immutable supporting tables, parameters and approved data snapshots |
| Engine/runtime version and image digest | Exact evaluator implementation |
| Activated execution binding | Approved association of decision, contract, policy release, reference data, runtime/image and target; independently records activation and supersession history |

The distinction between effective time and recorded/activation time is critical. A policy correction may be published after its effective date. There's a difference between **reproducing what the system decided previously** and **re-evaluating a historical case using newly authorized corrections**.

Define ordinary selection using the requested business as-of date and the server's captured evaluation/knowledge time. Select exactly one approved, activated binding for the decision, contract and temporal interval under the agreed precedence/supersession model. A historical reconstruction instead pins the recorded release, reference data, input snapshot (where permitted), runtime semantics and original knowledge time. Retroactive reassessment is a distinct authorized operation with a new receipt and explicitly approved policy selection; it must not overwrite history.

If release selection is ambiguous or unavailable, return a technical/review error and alert an owner. Do not silently use the latest rules or fall back to a different effective period. Section 11.4 explains the independent application and policy delivery paths and their reconciliation through this catalog.

### 8.3 Rule release manifest

Illustrative manifest:

```yaml
apiVersion: decision-platform/v1
decisionId: evidence-review
contractVersion: "1.0"
releaseVersion: "2.3.1"
model:
  format: dmn
  semanticProfile: agency-dmn-v1
  entryDecision: EvidenceReview
  path: models/evidence-review.dmn
effectiveInterval:
  from: "2026-12-01"
  toExclusive: null
policyReferences:
  - id: ILLUSTRATIVE-POLICY-001
    revision: demo-1
    section: example-only
referenceDataVersion: "2026-12-01.1"
tests:
  suite: tests/evidence-review-cases.json
  normativeCaseSet: examples-only
owner: evidence-review-policy-team
```

The release pipeline assigns content digest, build provenance, dependency/engine compatibility metadata, signed approval record and immutable registry identity. The manifest cannot self-authorize; the catalog records approvals and activation separately. Validate release intervals, dependency closure, output codes and source references prior to promotion. Deploy the same verified artifact across environments.

## 9. Rule lifecycle and governance

```mermaid
flowchart LR
    P["Policy change + source citation"] --> W["Draft model / decision table"]
    W --> V["Validate model and contract"]
    V --> T["Normative, conflict and regression tests"]
    T --> C["Compare against previous release and ODM"]
    C --> A["Independent policy + engineering review"]
    A --> S["Sign immutable release"]
    S --> ST["Stage / attest compatibility"]
    ST --> AC["Authorized effective-date activation"]
    AC --> M["Monitor and audit"]
    M --> N["New corrective release / controlled rollback"]
    N --> W
    T -->|fail| W
    C -->|unexplained difference| W
```

Figure 4. Controlled model delivery. Activation is an explicit governance event; a merged source change alone does not modify production decisions.

### 9.1 Authoring approaches

| Approach | Benefits | Considerations |
|---|---|---|
| Git and IDE/model editor | Familiar engineering workflow, diff/review, CI, no custom platform | Policy specialists may need accessible visualization and training; XML diffs can be noisy |
| Approved self-hosted visual DMN editor | Closer to analyst experience; human-readable decisions and dependency graphs | Verify actual editor/version compatibility, license, accessibility, secure hosting, publish/review integration |
| Thin domain-specific authoring/review UI over standard models | Can guide safe changes to bounded parameters, tables and policy references | Product engineering and independent validation overhead; do not create a parallel proprietary rule language |
| Commercial BRMS authoring tooling | Mature collaborative governance and access controls may reduce build effort | Procurement, integration, licensing and lock-in assessment |

Initial delivery should use Git-backed standard models with rendered decision tables, meaningful semantic diffs, test scenarios and a policy-review approval path. Conduct an authoring usability session with real rule authors before decommissioning Decision Center. If a self-hosted editor is needed, prefer integrating available tooling over building an entire BRMS UI. Do not send controlled policy models or sensitive examples to unapproved external modeling services.

All authoring flows converge on the same validation, test, approval and signing pipeline. No direct production edits.

### 9.2 Responsibilities / separation of duties

| Role | Responsibility |
|---|---|
| Policy/program owner | Interpret and approve authoritative policy, effective periods, required evidence and outcome wording |
| Rule author / analyst | Model decisions, link source provisions, write scenarios |
| Engineer | Contracts, adapters, semantic correctness, code review, automated tests |
| Independent validator / QA | Normative examples, boundary cases, regression and differential testing |
| Release approver | Authorize activation based on policy and technical evidence; ensure change record |
| Platform/security team | Runtime hardening, vulnerability remediation, monitoring, incident response and compliance evidence |
| Case operations owner | Correct handling of outcomes, exceptions, review and correction processes |

Identity, access and workflow should prevent one individual from silently authoring and self-promoting a material policy change. Emergency changes still require authorized controls, defined review, traceable evidence and post-change verification.

### 9.3 Proposed rules management platform

The preferred replacement of Decision Center is a **composable management plane**, not a new proprietary BRMS. Apache KIE provides important capabilities that can be reused:

| Existing KIE capability | Integration path |
|---|---|
| [KIE DMN Editor](https://kie.apache.org/tools/) | Visual modeling of decision requirements and decision logic, including tables and FEEL |
| [VS Code extensions](https://kie.apache.org/tools/vscode/) | Engineering authoring and review of repository-based DMN and scenario files |
| KIE Sandbox | Browser-based model authoring; evaluate approved self-hosted deployment and Git collaboration |
| [Standalone editors](https://kie.apache.org/tools/editors/) | Embeddable modelers, including the modern DMN package `@kie-tools/dmn-editor-standalone` in supported versions; evaluate npm package license and version compatibility |
| Test Scenario Editor | Spreadsheet-like scenario authoring; keep scenarios alongside rule models and run validated test harnesses in CI |
| DMN validator and runtime | Schema/model validation, executable semantics, selected static analysis and diagnostics |

These tools are not a substitute for a secure production governance workflow. The KIE project documents React/TypeScript-based modern editors and standalone integrations [R25–R26]. Validate the exact component release, supported features, licensing and security configuration in the PoC, including any editor/runtime semantic differences, accessibility, and external-service dependencies. Use synthetic artifacts in public demos only; deployment for controlled policy materials requires approved hosting, dependencies, authentication, and explicit egress rules.

#### 9.3.1 Browser-based policy authoring and review

```mermaid
flowchart TB
    U["Policy authors / engineering reviewers"]
    ID["Agency identity and authorization"]
    subgraph P["Rules management plane"]
        UI["React / TypeScript portal"]
        ED["Embedded KIE DMN editor"]
        SC["Scenario and simulation views"]
        PD["Policy references / semantic diffs"]
        GOV["Change review / approval"]
        UI --> ED
        UI --> SC
        UI --> PD
        UI --> GOV
    end
    G["Protected Git repository"]
    CI["CI: validate, test, compare, attest"]
    AP["Independent policy and release approval"]
    AR["Signed immutable artifact registry"]
    CAT["Authorized activation catalog"]
    R["Decision runtime (read only)"]
    U --> UI
    ID --> UI
    ED --> G
    SC --> G
    PD --> G
    GOV --> G
    G --> CI --> AP --> AR
    AP --> CAT
    AR --> R
    CAT --> R
```

Figure 4a. Proposed management plane. Reuse existing modeling components and enterprise services. The portal initiates authoring and review; the independently authorized pipeline and activation service enforce production release decisions. Neither the portal nor user-authored draft data crosses the authoritative runtime boundary directly.

A thin portal could provide a reviewable business experience without exposing analysts to Maven, raw DMN XML, or Git internals. Candidate views include a decision catalog, rule editor, source-policy linkage, semantic model diff, test scenarios, simulation summary, approval status and restricted release history. Build these only when the workflow study demonstrates a need; initially, existing authoring tools and enterprise pull-request infrastructure may suffice.

- Store the canonical DMN artifacts, test cases and policy-source metadata in Git; avoid a separate proprietary data model or editor serialization unless justified.
- Generate readable semantic diffs in addition to XML text diffs. A policy reviewer must understand which conditions, outputs, dependencies and effective periods changed.
- Server-side authorization and change validation are authoritative. Enforce separation of duties, protected branches and release signing independently of UI controls.
- Keep interactive simulation isolated from authoritative evaluation; use synthetic cases by default, with authorized real-data analysis only in controlled environments.
- Evaluate usability for actual policy authors and reviewers, including accessibility and ability to safely change rules without Java or deployment knowledge.

#### 9.3.2 Reuse, integrate, or build: engineering ownership

| Capability | Implementation choice | Relative additional effort / ownership |
|---|---|---|
| Rule and decision execution | Reuse Drools engine | Low integration for a bounded model; platform team owns lifecycle and hardening |
| Graphical DMN authoring | Reuse KIE editor; embed only if required | Low–medium; authoring/product engineering owns usability and compatibility |
| Scenario authoring and execution | Reuse KIE tools and JUnit/CI | Medium; QA and policy owners own normative cases and release evidence |
| Static model checks | Reuse KIE validation; add organizational semantic/profile checks | Medium; engineering owns model quality gates |
| Version-controlled artifacts | Reuse approved Git service | Low configuration; engineering/platform own repository protections |
| Decision REST API and SDKs | Build thin domain-oriented service and typed clients (Section 7) | Medium; platform/API owner |
| Approval, policy provenance and release evidence | Integrate enterprise Git, work management, identity and CI/CD; build missing policy-review capabilities | Medium–high; policy governance and platform ownership |
| Release catalog and activation | Build effective/knowledge-time metadata, compatibility and authorized routing | Medium–high; decision-platform ownership |
| Decision journal and replay | Build restricted structured receipt, retained evidence/pointers, and durable transaction semantics | Medium–high; decision platform, privacy and operations |
| Simulation, impact analysis and comparison | Integrate engine tests; build domain-specific aggregate reports and adjudication | High for complex rulesets; QA, policy and engineering |
| Administrative / management UI | Integrate KIE and existing tooling; add missing catalog and reviewer views | Medium–high if required; product engineering |
| Security and runtime operations | Reuse approved infrastructure; configure controls and create evidence specific to decision service | Medium–high depending on agency authorization and operational baseline |

Effort descriptions are relative qualitative planning hypotheses, not estimates, staffing commitments or product feature scores. Existing platform capabilities and ODM usage inventory may significantly change the effort.

#### 9.3.3 Mapping ODM governance to standard engineering practices

ODM Decision Center provides repository and governance capabilities such as release/change/validation activities, reviews, approvals and role allocation. [R27] The following mapping is proposed, not automatic equivalence:

| ODM capability | Proposed implementation |
|---|---|
| Decision Center repository | Protected enterprise Git repository and immutable signed artifact storage |
| Change activity | Work item, controlled branch, author and documented policy requirement |
| Validation activity | Normative scenario review, CI tests, simulation/differential findings and QA evidence |
| Release approval | Distinct policy and engineering approval roles plus authorized activation |
| Deployment configuration | Declarative deployment configuration, compatibility metadata and release catalog |
| Decision Warehouse | Restricted decision journal, normalized result/trace mapping, retention and replay policy |
| Business-console simulation | Isolated preview of a proposed release, approved dataset, redacted impact comparison and documented adjudication |

Do not equate Git merge approval with production authorization, or CI green status with policy approval. Prove that the integrated workflow supplies the same *required* policy governance and audit outcomes before retiring Decision Center. Identify essential workflows that cannot be acceptably supported by the proposed integration; consider a supported platform or retained ODM if they dominate the total cost.

### 9.4 Reference policy management and delivery workflow

This section describes a concrete vertical slice for the independently deployable artifact approach (Section 11.4.2). The management plane authors and releases policy, while the runtime plane evaluates only approved, activated immutable policy artifacts. A new policy release must not require an application rebuild or container restart when the model and contract remain compatible with the supported appliance runtime.

#### 9.4.1 Separate source repositories and delivery pipelines

Begin with two distinct source repositories and corresponding pipelines, or equivalently isolated repository boundaries if dictated by an existing enterprise Git strategy. Establish independent ownership, permissions, versioning and release approval.

```text
decision-appliance/
  contracts/
  decision-api/
  decision-application/
  decision-engine-spi/
  engine-drools-dmn/
  engine-odm/
  sdk-java/
  sdk-typescript/
  deployment/
  Dockerfile
  software-pipeline/
```

```text
Medicaid-policies/
  evidence-review/
    models/
      EvidenceReview.dmn
    tests/
      EvidenceReview.scesim
      normative-cases.json
    policy-manifest.yaml
    pom.xml
  entitlement/
  enrollment/
  requirements/
  shared-models/
  policy-pipeline/
```

The directory names are illustrative, not a prescribed Medicaid policy taxonomy. The policy repository contains independently releasable decision families, explicit shared model dependencies, scenarios and versioned policy provenance. The POM and artifact build configuration should be standardized and protected by engineering; an ordinary rule author does not obtain permission to change executable plugin/dependency configuration or arbitrary Java code.

The software pipeline builds and releases the appliance runtime and SDKs. The policy pipeline produces a policy artifact with its own version/digest, test and review evidence. The same artifact is promoted across authorized environments, not rebuilt differently for each environment.

```mermaid
flowchart TB
    AUTHOR["Policy author"] --> ED["Approved KIE editor / portal"]
    ED --> GIT["Protected policy Git repository"]
    subgraph CI["Policy delivery pipeline"]
        V["Validate model, contract and profile"]
        T["Run normative and boundary scenarios"]
        C["Compare prior release / ODM"]
        B["Build candidate, verify packaged execution, record digest"]
        AP["Independent policy and engineering approvals"]
        SIG["Sign release and attest evidence"]
        V --> T --> C --> B --> AP --> SIG
    end
    GIT --> V
    SIG --> REG["Approved artifact registry"]
    REG --> STAGE["Stage and verify target runtime"]
    STAGE --> ACT["Authorized activation"]
    ACT --> CAT["Release catalog"]
    subgraph RUN["Existing running Decision Appliance"]
        API["Canonical Decision API"] --> RES["Policy resolver"]
        RES --> CACHE["Prepared model/version cache"]
        CACHE --> ENG["Drools engine"]
    end
    CAT --> RES
    REG --> CACHE
    ENG --> J["Restricted decision journal"]
```

Figure 4b. Reference independently deployable policy pipeline. No appliance software build or image rollout is required for a compatible policy-only update. Model preparation and activation remain explicit controlled steps.

#### 9.4.2 Authoring and semantic review example

Use an approved KIE DMN modeler and Test Scenario Editor initially; an optional thin portal can present the same artifacts in a policy-friendly experience. See Section 9.3 and [R25–R26].

The author creates a change request referencing the authoritative policy source, rationale, intended effective period and scenarios. The editor updates the version-controlled DMN file. Reviewers should see a semantic diff describing which conditions, outcomes and dependencies changed, not just a diff of the serialized XML.

For the fictional evidence-review example (Section 8), suppose an approved policy revision changes the workflow referral for unknown evidence from `NEEDS_INFORMATION` to `REVIEW_REQUIRED`. Existing valid fact types and outcome vocabulary are unchanged.

| Record consistency | Evidence status | Release 2.3.1 | Proposed release 2.4.0 |
|---|---|---|---|
| INCONSISTENT | Any | REVIEW_REQUIRED | REVIEW_REQUIRED |
| CONSISTENT | UNKNOWN | NEEDS_INFORMATION | **REVIEW_REQUIRED** |
| CONSISTENT | VERIFIED | READY_FOR_REVIEW | READY_FOR_REVIEW |

This deliberately fictional change demonstrates a compatible rule-only update, not an actual Medicaid requirement. A change in the expected outcome is not inherently a public contract break when it uses already supported business outcome semantics; consumers must nevertheless be verified to handle the revised behavior. If the proposed revision requires a new required input, changes outcome meanings, or introduces unsupported capabilities, it must follow a coordinated contract/runtime change process instead of the policy-only path.

The portal should let a qualified reviewer compare decision rows, reason codes, policy references, effective intervals and normative test outcomes. Store the underlying models, change history and scenarios in Git. Avoid a second proprietary rules data model. Do not distribute protected policy or beneficiary data to unapproved editor or simulation services.

#### 9.4.3 Required automated gates and scenario evidence

| Gate | Evidence / expected behavior |
|---|---|
| Source and provenance validation | Stable decision and rule IDs; approved source references; owner and effective interval present; dependency closure |
| Structural and static DMN validation | Schema and model semantics, standard/version compatibility, valid types, hit policies, overlap/gap analysis where supported |
| Organizational semantic profile | Allowed FEEL expressions and extensions, domain schema and reason codes, no unapproved I/O, executable classes or external resources |
| Normative scenario tests | Independently reviewed policy-derived cases with expected outcomes, reasons and evidence; boundary, null/unknown and exception cases |
| Differential tests | Compare candidate with previous release and ODM where applicable, record every observed difference, approve intentional changes and adjudicate unexplained differences |
| Runtime compatibility | Evaluate same artifact with exact supported engine/profile and appliance version(s); verify reference-data compatibility and deterministic results |
| Security and packaging | Controlled build/dependency resolution, artifact-content inspection, integrity, provenance, signing prerequisites and resource limits |
| Target environment readiness | Verify signature, artifact digest, binding, runtime and data compatibility, approved smoke tests, preparation/warm-up and ready serving capacity before activation |

Drools' Maven integration documents configurable schema validation, semantic model validation and static decision-table analysis [R32]. Reuse those facilities; they complement but do not replace policy interpretation, domain-specific validation, normative testing or security controls.

Illustrative normative/differential expectations for the proposed revision:

| Scenario | Previous outcome | Proposed outcome | Expected change |
|---|---|---|---|
| Consistent record; unknown evidence | NEEDS_INFORMATION | REVIEW_REQUIRED | Yes, policy-owner-approved |
| Consistent record; verified evidence | READY_FOR_REVIEW | READY_FOR_REVIEW | No |
| Conflicting record | REVIEW_REQUIRED | REVIEW_REQUIRED | No |
| Invalid input/contract | Typed validation error | Typed validation error | No |

Test reason codes and required-evidence behavior as well as outcomes. Use a synthetic approved fixture suite in ordinary CI. Any representative operational dataset is handled only in its authorized controlled environment with privacy-preserving aggregate review where possible; never log raw case input in CI jobs, test reports or general telemetry.

The version resolver also requires its own independent tests. For an illustrative version 2.4.0 effective February 1, 2027 (and with authorized activation available at the evaluation/knowledge time):

| Request business as-of date | Expected release |
|---|---|
| 2027-01-31 | 2.3.1 |
| 2027-02-01 | 2.4.0 |
| 2027-02-02 | 2.4.0 |

Test the corresponding before-activation, late/retroactive authorization and historical reconstruction cases using the recorded knowledge time and pinned receipt. The resolver tests must not depend on the system clock or a mutable latest-version tag.

#### 9.4.4 Approval and release state

Policy change authoring, content approval, publication, staging and activation have separate meanings. Release approvals are bound to the immutable candidate content digest and validation evidence. Any change to the approved model, manifest, dependencies or tests affecting authorization invalidates the relevant approval and requires revalidation.

```mermaid
flowchart LR
    D["Draft"] --> V["In review"]
    V -->|"Changes requested"| D
    V -->|"Approved content and evidence"| A["Approved"]
    A --> P["Published signed release"]
    P --> S["Staged in environment"]
    S -->|"Preparation fails"| F["Rejected staging attempt"]
    F -->|"Authorized retry"| S
    S -->|"Release authorization"| B["Authorized binding"]
    B --> SCH["Scheduled / effective as applicable"]
    SCH --> H["Superseded for specified interval"]
```

Figure 4c. Policy revision and environment activation lifecycle (simplified). Approval/publication are artifact-level states; staging, scheduling, activation and supersession are per environment and effective/knowledge-time binding. A prior version may remain applicable to an earlier time interval and available for authorized replay; it is not globally erased by a new release. A rejected staging attempt does not change production authority.

| Responsibility | Gate / authority |
|---|---|
| Author | Propose and document policy change and scenarios |
| Program policy owner | Approve interpretation, source, intended effective interval and outcome behavior |
| Engineering reviewer | Approve model implementation, compatibility/security implications and contract impact |
| Independent validation / QA | Review expected cases, execution evidence and differential findings |
| Trusted build/signing identity | Publish immutable artifact and attest the exact validated/approved candidate |
| Release approver | Authorize the environment binding after verified staging and compatibility |
| Runtime workload identity | Fetch and verify approved artifacts; read authorized bindings; cannot sign or activate |

A Git merge, successful CI run, signed artifact, or successful stage operation does not by itself authorize production execution. Enforce these boundaries in server-side authorization, protected repository/pipeline configuration, release catalog transactions and independent identities; do not rely solely on UI permissions. Use approved emergency-change and post-change review procedures without bypassing policy authority.

### 9.5 Policy artifact packaging, integrity and storage

#### 9.5.1 Independently distributable artifact

For embedded Drools, the lead PoC should evaluate a separately packaged KIE knowledge artifact (KJAR) containing approved models and required resources, using pinned engine and build-tool versions and explicit dependency identities [R29–R30]. The policy build does not rebuild the Decision Appliance or its SDKs.

An illustrative release distribution:

```text
evidence-review-2.4.0/
  evidence-review-2.4.0.jar
  release-manifest.yaml
  validation-report.json
  normative-test-results.xml
  differential-summary.json
  build-provenance.json
  signed-release-descriptor.json
  signature
```

This example is a logical package, not a mandated archive format. The manifest, artifact and evidence can be separate immutable objects or packaged with a signed descriptor referring to their exact digests. Define the signature scope explicitly and avoid circular/self-referential content digests.

A compatible revision of the manifest in Section 8.3:

```yaml
apiVersion: decision-platform/v1
decisionId: evidence-review
contractVersion: "1.0"
releaseVersion: "2.4.0"
model:
  format: dmn
  semanticProfile: agency-dmn-v1
  entryDecision: EvidenceReview
  path: models/EvidenceReview.dmn
effectiveInterval:
  from: "2027-02-01"
  toExclusive: null
policyReferences:
  - id: ILLUSTRATIVE-POLICY-001
    revision: demo-2
    section: example-only
referenceDataVersion: "2026-12-01.1"
compatibility:
  runtimeProfile: decision-appliance-v1
tests:
  suite: tests/normative-cases.json
  normativeCaseSet: examples-only
owner: evidence-review-policy-team
```

All model IDs, dates and versions above are illustrative. Compatibility declarations and effective dates supplied in source metadata are not self-authorizing. Trusted validation establishes the compatible exact runtime, reference data and dependency set. The independently authorized catalog binding establishes applicability and supersession.

Build the immutable candidate, rerun required packaged-artifact execution/compatibility tests against its exact digest, obtain independent approval of that candidate and evidence, and sign the descriptor only after all required gates. Bind policy digest, artifact/dependency content, source commit, build identity, manifest, tests, review evidence and compatibility to the published release. Promote the same content digest across environments; record activation separately. Use an approved internal artifact registry (e.g., a versioned Maven repository for KJAR, or immutable object storage plus a signed release descriptor).

KJAR is an executable knowledge-package surface, not automatically safe data. Restrict the policy-only profile to approved models/resources and vetted dependencies. Reject unexpected executable classes, scripts, nested archives or unapproved Java extensions; treat native DRL or any executable extension beyond the allowed profile as a code-level change requiring engineering/security approval and a suitable execution boundary. Enforce size, expansion/resource limits and secure parser settings before preparation. Use sealed dependency resolution with approved repositories in the build, and avoid arbitrary production network/dependency downloads.

Use agency-approved signing and key-management infrastructure. A tool such as Cosign can sign and verify software artifacts/blobs [R34], but the exact mechanism, cryptographic modules, signer identities, trust roots, revocation and service access must be approved for the authorization boundary. Do not send controlled artifacts or sensitive metadata to unapproved external services. Verification at runtime includes signer authorization, signature, digest, manifest/descriptor equivalence, allowed media/content type, dependency closure and compatibility with the activated binding; signing alone does not make a model authorized or safe.

#### 9.5.2 Storage responsibility and catalog design

| Store | Contents | Writer / read authority |
|---|---|---|
| Policy Git repository | Models, scenario fixtures, policy source linkage, human-reviewed changes and protected build configuration | Authorized authors/reviewers; CI reads |
| Artifact registry | Immutable candidate and release artifacts, signed descriptors and required validation/provenance evidence | Trusted build/release identities; stage/runtime read approved releases |
| Release catalog | Artifact identities, approved effective and knowledge intervals, environment binding, runtime/data compatibility, approval and activation events | Authorized governance/deployment service; runtime read-only |
| Prepared model cache | Bounded immutable execution handles for verified release digests | Runtime preparation subsystem; not authoritative policy storage |
| Decision journal | Durable decision receipt including actual binding, policy/runtime/data identities and permitted evidence or references | Decision-runtime journal writer; restricted review/replay access |

An approved relational store is a reasonable starting point for the catalog (Section 11.1). Use transactional changes with uniqueness/overlap invariants, explicit history and monotonic catalog revisions or a comparable coordination mechanism. Example logical entities:

- `policy_release`: decision ID, contract version, release ID, content digest, signed descriptor, provenance and compatibility metadata.
- `activation_binding`: environment, release identity, effective interval, recorded/knowledge time, runtime and reference-data identities, supersession relationship and authorization record.
- `staging_status`: target/pool and replica readiness, verified release/runtime identities, preparation result, readiness observation/expiry and stage request identity.
- `approval_event`: actor/role, artifact identity, scope, decision, timestamp and evidence references, preserved as auditable history.

These are conceptual schema entities, not a finalized physical database design. Choose transaction isolation and consistency constraints with the database/platform team; the catalog, not the cache or registry's latest tag, defines valid execution authority.

A hypothetical catalog at an evaluation time after approved activation of release 2.4.0 may contain:

| Decision | Release | Applicable effective period* | Stage / authorization |
|---|---|---|---|
| evidence-review | 2.3.1 | 2026-12-01 through 2027-01-31 | Retained for earlier applicable decisions / replay |
| evidence-review | 2.4.0 | From 2027-02-01 | Authorized active binding for its applicable period |
| evidence-review | 2.5.0 | Proposed from 2027-04-01 | Staged only; not authorized for evaluation |

*Illustrative intervals under a simplified supersession scenario; actual selection must use recorded knowledge time, activation history and approved policy precedence. A catalog entry can supersede the effective scope of a prior binding without mutating its signed manifest or deleting past authorization history.

## 10. Runtime execution flow

```mermaid
sequenceDiagram
    participant C as Application via SDK
    participant A as Decision API
    participant R as Release resolver
    participant E as Engine adapter
    participant J as Journal / outbox
    C->>A: Evaluate decision with scoped facts and idempotency key
    A->>A: Authenticate, authorize, validate, normalize
    A->>J: Resolve/reserve idempotency record
    alt Completed matching request
        J-->>A: Existing authorized receipt
        A-->>C: Original completed result
    else New authorized request
        A->>R: Resolve approved binding for as-of context
        R-->>A: Immutable artifact and reference data IDs
        A->>E: Evaluate pinned model and normalized facts
        E-->>A: Native result + rule references
        A->>A: Validate and map domain result
        A->>J: Atomically commit receipt and outbox event
        J-->>A: Durable commit
        A-->>C: Completed result and evaluation ID
    end
```

Figure 5. Normal execution and duplicate request handling. Validation or dependency failure produces a typed error, never an invented domain outcome.

- Scope an idempotency key by authenticated caller, decision, and request digest. Persist the pinned selection in the reservation. Concurrent duplicates join or receive a documented retry response. Expiration and recovery of abandoned reservations must be defined; retention must cover the supported retry period.
- Pin a release for the life of each evaluation or batch. Replicas use the same approved activation catalog; preload and validate new versions before coordinated activation.
- Compute is stateless with respect to callers; durable state lives in external managed storage. No per-case sticky sessions or mutable shared engine facts.
- Journal the completed authoritative receipt before acknowledging success. A transactional outbox allows operational/audit event delivery to be retried without converting an already committed decision into a new evaluation. For simulation mode, use a distinct, explicitly non-authoritative receipt category.
- Do not rely on downstream consumers to reconstruct provenance from application logs. Keep structured, authorized decision records.
- Technical fallback: retry within the defined deadline and send unresolved cases to a safe operational pathway. ODM fallback is only allowed as an explicitly authorized routing policy for a specific decision/version, not an automatic fail-open behavior.

## 11. Deployment and infrastructure

```mermaid
flowchart TB
    CI["Approved CI/CD"]
    IM["Signed OCI image registry"]
    ART["Signed rule artifact registry"]
    ID["Agency IdP / workload identity"]
    GW["Private ingress / API gateway"]
    subgraph ENV["Approved cloud or on-premises container environment"]
        subgraph K["Runtime namespace / equivalent"]
            P1["Decision service replica"]
            P2["Decision service replica"]
        end
        DB["Protected catalog + journal database"]
        VA["Restricted evidence / audit storage"]
        Q["Outbox publisher"]
        OBS["Metrics / redacted traces"]
        P1 --> DB
        P2 --> DB
        DB --> Q --> VA
        P1 --> OBS
        P2 --> OBS
    end
    CI --> IM
    CI --> ART
    IM --> P1
    IM --> P2
    ART --> P1
    ART --> P2
    ID --> GW
    GW --> P1
    GW --> P2
```

Figure 6. Example deployment topology. Network, identities and managed services are implemented with approved environment-specific infrastructure.

### 11.1 Portable substrate

- Build one hardened OCI runtime image with pinned JDK, dependencies and engine version. Separate rule artifacts from image lifecycles, subject to compatibility checks. If the deployment instead packages a model into an image, retain independent model identity and signed provenance.
- Standardize service configuration, secrets injection, health/ready probes, resource limits, non-root execution, and graceful shutdown.
- Use declarative IaC and Kubernetes manifests/Helm where the hosting program supports them. Allow a simpler container platform if it satisfies the same operational requirements.
- Start with an approved transactional relational store (e.g., PostgreSQL-compatible) for catalog, idempotency, receipt and outbox requirements; use encrypted object/artifact storage for immutable release blobs and permitted archive records.
- Wrap provider-specific IAM, KMS, registry, backup, and monitoring configuration in deployment modules. Do not abstract every cloud feature into a new platform framework.
- Scale replicas from observed CPU, latency, throughput and memory pressure. Load-test compiled-model cache, eviction, startup and simultaneous releases. Separate batch capacity or queues if batch traffic could starve online decisions.
- Deploy runtime and authoring/CI identities in separately scoped namespaces/accounts or equivalent trust controls. Use private ingress and explicit egress controls.
- Example targets: approved environments on AWS, Azure, GCP or agency on-premises. Each landing zone, cloud service, region, data classification and authorization boundary must be validated independently.

### 11.2 Resilience and operations

- Use bounded retries with jitter for transport failures, idempotency keys, circuit breakers and request budgets. Never retry successful business outcomes solely because they are unfavorable.
- Configure per-decision input sizes, collection sizes, execution timeout, memory and CPU bounds; disallow unbounded loops and unsafe extension functions. Validate model schemas during release rather than compiling arbitrary submitted rules in production.
- Use deployment readiness checks tied to approved artifact availability and compatibility, gradual rollout for runtime code, and coordinated policy activation. Do not randomly distribute users across different authoritative rule versions.
- Monitor latency, errors, resource saturation, release IDs, outcome distribution drift, shadow mismatches and audit commit failures. Alert on release resolution failure and unexpected outcome shifts without exposing beneficiary data.
- Test backup/restore of catalog, journal, model artifacts and signing/trust metadata. Set RPO/RTO and continuity plans with the owning program. Restore historical release availability and reproducibility as well as service uptime.
- Roll back runtime images independently when compatible. Roll back policy only if the version is still an authorized interpretation for the relevant effective period; otherwise activate an approved corrective release. Preserve history and identify potentially affected cases.

### 11.3 Execution approach: embedded Drools versus Kogito

The choice is not primarily one rule algorithm versus another. Drools performs the decision evaluation; Kogito offers a convention- and generation-based way to turn business models into Java services. Both approaches must preserve the same Decision Appliance contract, temporal release semantics, security boundary and canonical audit receipt.

```mermaid
flowchart TB
    C["Applications via Java / TypeScript SDK"]
    API["Canonical Decision Appliance API"]
    A["Authorization, validation, release selection, receipt"]
    C --> API --> A
    subgraph D["Option A — Embedded Drools"]
        D1["Direct engine adapter"]
        D2["Drools DMN / DRL runtime"]
        D3["Approved model release"]
        D1 --> D2
        D3 --> D2
    end
    subgraph K["Option B — Kogito"]
        K1["Kogito integration adapter"]
        K2["Generated service integration"]
        K3["Drools decision runtime"]
        K4["Approved packaged model"]
        K1 --> K2 --> K3
        K4 --> K3
    end
    A -->|"Alternative execution path"| D1
    A -->|"Alternative execution path"| K1
```

Figure 6a. Alternative internal implementations behind one external contract. Kogito and direct embedding are evaluated independently, not a mandatory dual-engine deployment.

| Capability | A — Embed Drools directly | B — Use Kogito |
|---|---|---|
| Core evaluation | Java DMN/DRL runtime | Underlying Java DMN/DRL runtime |
| Model-to-service integration | Explicit Java API integration and lifecycle | Framework/service code generation and conventions |
| REST endpoints and serialization | Own controller and mapping | Generated model-derived endpoints and framework marshaling; canonical API still owned |
| OpenAPI and SDK | Owned contract | Model-derived API may aid development; external SDK still generated against owned contract |
| Local development | Organization's Java tooling | Kogito and Java framework development tooling, including documented development/reload workflows |
| Model preparation | Explicit loading, validation, cache and lifecycle | Conventional resource/build integration; validate dynamic and historical model capabilities |
| Policy activation | Explicit catalog can bind prepared artifacts to a stable runtime | Catalog can bind releases to verified, version-specific runtime deployments |
| Runtime customization | Direct engine/lifecycle control | Framework-supported extension points, configuration and conventions |
| Monitoring, tracing and simulation | Integrate engine diagnostics and approved telemetry | Optional add-ons; verify maintenance, data handling and security |
| Workflow capabilities | Introduce separately if required | Integration with other KIE automation components available when justified |
| Operational ownership | Our service implementation and artifact lifecycle | Our service plus Kogito framework and generated-code/dependency lifecycle |
| Performance | Measure representative workload | Measure same workload; no assumed engine speed advantage |

The direct-embedding variant is implemented in a supported Java service framework such as Spring Boot or Quarkus, using a local engine adapter. Kogito can be integrated into a Java appliance implementation, or generate a private, independently deployed decision-family service behind the appliance API. The first Kogito PoC should avoid an unnecessary extra network hop if the selected framework's integration supports the required controls; a separate evaluator is justified by deployment/version isolation, scaling, or ownership.

For a separate Kogito deployment, only the authenticated appliance can access approved model endpoints through controlled networking and service identity. In a co-located deployment, restrict or disable generated routes that bypass the appliance's authorization, precise version selection, contract or journal. Verify that these controls are enforceable in the exact candidate version. Never expose raw DMN result, introspection or debugging endpoints to ordinary clients. [R24], [R29–R31]

#### 11.3.1 What Kogito might reduce

Kogito may reduce boilerplate for model initialization, endpoint generation, Java framework integration, development workflow and telemetry. It does not provide the domain-specific policy catalog, temporal activation rules, signed governance process, authoritative outcome/reason taxonomy, case-level authorization or required reproducibility guarantees automatically. Integration effort must be measured against these features, not simply a sample model endpoint.

Kogito also documents Prometheus monitoring add-ons and an Audit Investigation Console for DMN executions. Its documented tracing architecture involves optional Trusty, explainability and decision-tracing components, Kafka messaging and Infinispan persistence. [R24] This is a candidate complement to ODM Decision Warehouse replacement, not an automatic substitute for the appliance's authoritative decision journal. Verify availability, active support, exact-version compatibility, deployment/security obligations, retention, trace contents, and ability to avoid sending beneficiary data to general telemetry. Introduce these dependencies only if their value exceeds their operational and authorization burden; prefer existing approved monitoring/storage infrastructure initially.

### 11.4 Application deployment versus policy deployment

**This distinction is a first-class architectural requirement, not an implementation detail.** Medicaid policy can change for reasons unrelated to a software release. Conversely, a security patch or runtime upgrade must not silently change which business policy determines an outcome.

#### 11.4.1 Distinct release identities and approval paths

| Release or change | What changes | Required effects |
|---|---|---|
| Consumer / SDK contract | Public schema, SDK behavior or application integration | Compatibility review, contract test and versioned client release where necessary |
| Appliance application runtime | Service code, JVM, engine/framework, adapter, image or infrastructure | Software release, dependency/security checks, model-compatibility and normative regression tests |
| Policy release | Approved rule model, decision table, controlled policy parameter, or policy-source revision | Policy-specific review, normative scenarios, effective-date metadata, signed artifact and activation approval |
| Reference data release | Immutable supporting data snapshot or lookup table | Domain owner approval, provenance, digest/version and compatibility verification |
| Activation / routing | Authorized binding of policy release, runtime target and reference data in an environment | Explicit activation event; effective-date and supersession validation; no silent latest-version selection |

**Logical independence does not require physical independence.** A policy release may be a separately delivered immutable artifact loaded by a long-running runtime, or be bundled into a distinct signed application image. In either case, policy and runtime identities, governance, temporal semantics and recorded approval remain separate. A policy-only release can trigger a runtime image rebuild without requiring client or SDK changes if the contract remains compatible. Conversely, an application redeployment must not grant authority to an unapproved model merely because it is present in that image.

```mermaid
flowchart TB
    subgraph SW["Application delivery path"]
        CODE["Service code / engine / dependencies"]
        STEST["Software, security and compatibility tests"]
        SREL["Signed OCI runtime release"]
        CODE --> STEST --> SREL
    end
    subgraph POL["Policy delivery path"]
        SRC["Authoritative policy change"]
        MODEL["DMN / DRL + provenance + scenarios"]
        PTEST["Policy validation and independent approval"]
        PREL["Signed immutable policy release"]
        SRC --> MODEL --> PTEST --> PREL
    end
    SREL --> COMP["Verify runtime / policy / data compatibility"]
    PREL --> COMP
    REF["Approved reference-data release"] --> COMP
    COMP --> STAGE["Stage verified executable binding"]
    STAGE --> ACT["Explicit authorized activation"]
    ACT --> CAT["Effective-time and knowledge-time catalog"]
    CAT --> RUN["Decision Appliance selects pinned binding"]
    RUN --> J["Durable decision receipt"]
```

Figure 6b. Separate software and policy pipelines meet at a verified activation binding. The runtime does not select a policy solely by deployment time, application version, or the newest artifact in a registry.

The software pipeline and policy pipeline may share CI infrastructure, tests and artifact storage, but must enforce the distinct approvals. A runtime upgrade requires compatibility verification against all supported policy releases and reference data, not only the currently active model. An unchanged policy release does not need to be reauthored merely because the runtime has been patched; material semantic differences require policy-owner revalidation before activation.

#### 11.4.2 Option A — Independently load immutable policy artifacts

Direct embedding can support a reusable application runtime with separately versioned knowledge assets, using KIE's documented module, repository and programmatic build/load mechanisms where compatible. [R29–R30]

```mermaid
flowchart LR
    CI["Policy release pipeline"] --> R["Signed artifact registry"]
    R --> A["Verify and stage policy versions"]
    CAT["Activation catalog"] --> RES
    subgraph S["Long-running runtime"]
        RES["Decision service / resolver"] --> L["Prepared model cache"]
        V1["Policy 2.1.0"]
        V2["Policy 2.2.0"]
        L --> V1
        L --> V2
    end
    A --> L
    RES --> J["Decision journal"]
```

Figure 6c. Dynamic or independently prepared policy artifacts. A stable runtime may host multiple immutable prepared versions; the approved catalog controls selection.

Proposed sequence for an approved policy-only update:

1. Author and validate the model and supporting tests in controlled CI; produce a signed policy release and record the approved effective period, source references, dependencies, engine compatibility and reference-data requirements.
2. Stage the immutable artifact in the approved registry. Load and prepare it in an isolated or bounded preparation path, check signature/digest, compatibility and model validation, test warm-up and verify replica readiness.
3. Register the verified binding in the catalog. Authorize activation under the agreed temporal/supersession policy. An existing in-flight evaluation continues using its pinned binding.
4. Select the active approved artifact based on the request's business as-of date and server-captured knowledge time. Keep earlier versions available for authorized historical replay or retrieval according to retention policy.
5. Record exactly which artifact, runtime/image and reference data executed, and remove cached versions only when no in-flight/retention obligations require them.

Do not use mutable Maven versions such as LATEST or SNAPSHOT, automatic scanner-triggered upgrades, direct model uploads by callers, or unconstrained runtime compilation as the production activation mechanism. Explicitly validate safe resource/module loading, dependency closure, trust controls, concurrency, cache eviction, memory isolation, release readiness and failure handling for the selected engine release.

**Benefit:** policy-only changes can be staged and activated without repackaging the evaluator application. **Cost:** the appliance owns safe model lifecycle and concurrency, readiness coordination, catalog compatibility and historical artifacts. This is the lead PoC when independent policy releases and multiple simultaneously executable versions are important.

##### Reference runtime model manager

Keep artifact preparation and acquisition separate from decision resolution. An illustrative internal port for the independently loaded artifact path:

```java
public interface PolicyManager {
    PreparedPolicy prepare(VerifiedPolicyArtifact artifact);
    PolicyLease acquire(AuthorizedExecutionBinding binding);
    void retire(PolicyReleaseId releaseId);
}
```

The types are proposed domain/platform abstractions, not native Drools classes. A policy lease pins the immutable prepared model and applicable runtime/data binding for an in-flight evaluation; release it after evaluation and journal completion. Retirement removes idle prepared resources only when no execution leases or applicable serving requirements remain; it does not destroy required registry artifacts or journal history.

After verifying the artifact and dependency closure, the direct-embedding adapter can investigate loading a KIE knowledge module from a local read-only prepared artifact as follows:

```java
KieServices services = KieServices.Factory.get();
KieModule module = services.getRepository()
    .addKieModule(
        services.getResources()
            .newFileSystemResource(verifiedArtifact)
    );

KieContainer container = services.newKieContainer(
    module.getReleaseId()
);
```

Illustrative invocation based on the documented KIE module-loading API [R30]; not a complete, compiled or validated implementation. The release ID in the verified module must match the approved content-bound identity. Use immutable, unique coordinates; reject a coordinate/digest mismatch or attempted overwrite. Test classloader and dependency behavior for the selected release; do not assume that module compatibility or runtime isolation automatically follows from the module API. Model initialization/preparation may still occur at runtime, but it does not rebuild the appliance application binary. Verify and prepare in a dedicated bounded staging path rather than compiling on arbitrary evaluation requests.

A prepared-model cache can retain multiple immutable versions indexed by authorized release and verified digest, with bounded memory/resources, per-model preparation deduplication, reference-counted leases (or equivalent concurrency design), safe disposal and rehydration. A newly prepared model is not authority to evaluate it. Every independent request receives a fresh engine context and an approved pinned binding; never mutate an existing model/container in place to introduce a new policy. Do not enable the KIE Scanner to activate new artifacts automatically; its documented snapshot-update behavior is unsuitable for governed production activation [R33].

#### 11.4.3 Option B — Build and deploy immutable model-packaged services

The conventional Kogito workflow places decision resources in the application project and generates service integration during the build. [R24], [R31] A policy change may therefore lead to a new application/container build even when the Java service code and external contract are unchanged. Verify exact-version dynamic-loading support rather than assuming it. An image-based approach is also possible with directly embedded Drools.

```mermaid
flowchart LR
    M["Approved policy release"] --> CI["Kogito build / generation"]
    C["Pinned application source and dependencies"] --> CI
    CI --> I["Signed OCI image with policy digest"]
    I --> D["Stage versioned evaluator"]
    CAT["Authorized activation catalog"] --> API["Decision Appliance API"]
    API -->|"Pinned target"| D
    API -->|"Authorized historical binding"| OLD["Prior verified evaluator or retained image"]
    API --> J["Decision journal"]
```

Figure 6d. Immutable model-packaged service. Policy release and application image remain independently identified, even though the two are physically deployed together. Prior runtime artifacts can be retained and rehydrated for authorized replay rather than keeping every older evaluator running.

Proposed sequence for an approved policy update:

1. Validate and sign the policy artifact as in Option A, independently of application source control and software approval.
2. Build a reproducible, signed image binding the exact policy digest, runtime source and locked dependencies. Include compatibility and normative test evidence; record build provenance and SBOM.
3. Stage the new evaluator deployment with a unique identity; verify endpoint/model behavior, signatures, readiness, request isolation and version metadata. The new image is not authoritative merely because it has been deployed.
4. Register a binding to the immutable target and authorize activation for the appropriate decision and time interval. If a historical version is required, route to a verified existing target or provision a permitted retained image; do not silently route to a newer policy.
5. Journal the policy digest, actual runtime/image identity, reference-data release and resulting evaluation. Decommission obsolete running versions according to availability and retention needs while preserving authorized reproducibility artifacts.

**Benefit:** immutable executable release, familiar container deployment/rollback, reduced need for custom runtime model loading and potentially simpler release isolation. **Cost:** model-only changes may require a build and deployment; concurrent or historical versions can introduce more images, routing targets, deployment resources and security-patch/retention obligations. A co-located Kogito service can remain a single deployment; independent versioned targets are introduced only when required by the lifecycle.

#### 11.4.4 Catalog and activation invariants

For both options, a catalog binding must identify at minimum:

| Binding field | Purpose |
|---|---|
| Decision ID and contract version | Stable application-facing authority and compatible I/O |
| Policy release ID, digest and effective interval | Exact approved model/rules and business applicability |
| Recorded / knowledge time and activation history | What was authorized and known at the time of evaluation |
| Runtime version, image digest and target / mode | Exact compatible execution environment or approved prepared model handle |
| Reference-data release and digest | Reproducible supporting facts, parameters and tables |
| Approval and compatibility evidence | Signed provenance, normative and regression results, release authorizers |

The resolver determines a single authorized binding before execution. The runtime must verify that its actual execution matches the binding and capture it in the receipt. If an authorized binding cannot be reached or prepared, return a typed failure and use the approved operational review/retry path; never substitute another effective policy automatically. Activation must provide a consistent authoritative catalog view and prevent a rolling deployment from randomly assigning different policies to equivalent requests. In-flight evaluations complete using their original binding.

Runtime rollback and policy correction are separate actions. An application rollback is permissible only if the prior runtime supports the still-authorized policy/data binding. An earlier policy may be reactivated only when qualified policy owners authorize its applicability. Preserve original receipts and use a separately authorized assessment for retroactive corrections.

#### 11.4.5 Decision criteria and PoC recommendation

| Criterion | Independently loaded artifacts | Immutable model-packaged services |
|---|---|---|
| Policy-change lead time | Potentially shorter after the controlled preparation pipeline | Includes build and staging of a new executable release |
| Runtime loading complexity | Higher; explicit signed artifact lifecycle and cache | Lower for build-time model packaging; more deployment/routing work |
| Historical model availability | Retain immutable artifacts and compatible runtimes; prepare on demand | Retain approved images and their artifacts; route or provision retained versions |
| Concurrent versions | Multiple prepared models with resource controls | Version-specific runtime bindings, potentially multiple deployments |
| Security maintenance | Patch runtime independently but verify all supported policy models | Rebuild affected images, preserve historical evidence and verify semantics |
| Reproducibility | Requires artifact, dependencies, data and exact runtime identity | Image digest captures much of executable environment; still requires policy and data provenance |
| Developer experience | More explicit Java engine integration | Generated service workflow may reduce boilerplate |

Prototype both **direct embedded Drools with separately staged policy artifacts** and **Kogito with immutable model-packaged service releases**, using the same synthetic DMN model, normative fixtures, OpenAPI contract and SDKs. Demonstrate an approved policy-only change, a runtime-only patch, simultaneous effective versions, historical reconstruction, a failed activation, and a rollback/correction. Measure time to author, validate, build, stage and activate; p95/p99 runtime evaluation latency; cold/warm resource usage; artifact storage; operational workflows; and security/support burden. Compare semantics and actual behavior, not just generated code volume.

Recommendation remains provisional: direct embedding is the lead candidate if frequent policy-only updates and independent multi-version loading dominate; Kogito is an attractive alternative if immutable image delivery, generated integration and its supported tooling satisfy the policy lifecycle at lower overall cost. Neither must be mandated before the PoC establishes evidence.

#### 11.4.6 Coordinated activation across appliance replicas

For the direct-embedding proof of concept, demonstrate an independently delivered policy release while the same appliance image and processes remain running. Do not allow workers to watch a registry and locally choose whichever new version becomes available first.

```mermaid
sequenceDiagram
    participant P as Policy delivery pipeline
    participant R as Artifact registry
    participant D as Deployment controller
    participant W as Appliance replica pool
    participant C as Activation catalog
    participant E as Evaluation service

    P->>R: Publish signed immutable release 2.4.0
    D->>R: Resolve approved release by digest
    D->>W: Stage verified release and intended runtime binding
    W->>W: Verify signature, compatibility, prepare and warm model
    W-->>D: Report verified readiness and release/runtime identity
    D->>C: Register staging evidence
    Note over D,C: Independent release authorization and effective period are required
    D->>C: Commit authorized binding with expected catalog revision
    C-->>D: Committed activation revision
    E->>C: Resolve decision and as-of/knowledge context
    C-->>E: Pinned authorized binding
    E->>W: Evaluate exact bound release
    W-->>E: Result and actual evaluation identity
```

Figure 6e. Coordinated staging and authorized activation. The evaluator may be co-located with the worker and invoke its prepared model directly; the arrows depict logical responsibilities, not required network hops. In-flight work retains its original binding.

| Phase | Replica A | Replica B | Replica C | Catalog behavior |
|---|---|---|---|---|
| Before staging | 2.3.1 ready | 2.3.1 ready | 2.3.1 ready | Existing authorized binding only |
| Stage | 2.3.1 + 2.4.0 prepared | 2.3.1 + 2.4.0 prepared | 2.3.1 + 2.4.0 prepared | 2.4.0 not yet authorized |
| Authorized activation | Both retained as required | Both retained as required | Both retained as required | New applicable binding selected from approved effective/knowledge-time context |

Operational invariants:

- Stage to a defined serving pool, inspect readiness (specific artifact digest, image/runtime identity, compatibility and readiness expiry), and ensure required capacity before activation. If a replica is unavailable, exclude it from the relevant ready pool or delay activation based on the approved availability requirement.
- Use a single authoritative activation transaction or equivalent consistency mechanism, with expected catalog revision, effective-period constraints, approvals, idempotent stage/activation operations and durable audit events. The release approver separately authorizes the binding; the deployment controller cannot invent policy authority.
- New requests resolve and pin the binding against a consistent catalog view, recording the captured context and revision; in-progress work retains its original lease. Do not allow stale cache/catalog state to choose an alternate release.
- A replica joining after activation prepares the bound release before serving corresponding evaluations. A replica that cannot prepare or execute the authorized release is excluded from its ready routing pool, or the request receives a typed technical failure. Never silently execute 2.3.1 in place of applicable 2.4.0, nor classify an applicant as ineligible due to technical failure.
- A failed stage or rejected activation does not alter existing authority. If a published policy has already become applicable, fallback to an older release requires explicit authority and a new recorded binding for the relevant effective period; otherwise route affected cases through the approved operational review pathway.
- The decision receipt records the actual policy, artifact digest, reference-data release, runtime image, activation/catalog revision and retained facts or authorized provenance pointers. A policy release may remain historically executable even after its prepared cache entries are retired.

This pattern can be realized with one small policy deployment controller and an authoritative catalog, rather than requiring an additional orchestration platform. The PoC should verify behavior under concurrent evaluation, activation, cold restart or replica replacement, partial staging failure, stale catalog data, and an unavailable required release.

## 12. Security, privacy and federal system assurance

This section proposes engineering controls, not an ATO, legal determination, or assertion of compliance. The program's security categorization, information types, system boundary, contract, applicable privacy authorities, and control allocation must be established with the agency's security and privacy officials.

For a CMS system or contractor in scope, assess against the applicable CMS Acceptable Risk Safeguards (ARS). CMS identifies ARS 5.2 as current at the time of writing [R13]. Use the appropriate NIST SP 800-53 Rev. 5 control baseline and overlays, NIST SSDF for development practices, and the applicable federal risk-management and cloud authorization requirements [R14–R17]. A certified/authorized cloud offering does not itself authorize the federal information system using it.

### 12.1 High-level controls

| Concern | Proposed controls | Illustrative control-family mapping* |
|---|---|---|
| Unauthorized evaluation or case access | Workload identity; validate token issuer, audience, expiration and scopes; object-level authorization; least privilege; deny by default | AC, IA |
| Unauthorized rule changes | Separate author, review, approval and runtime identities; protected branches, signed releases and catalog activation authority | AC, CM, AU |
| Sensitive information leakage | Minimum necessary fields; encrypted transport and at-rest storage; managed keys; redaction, restricted audit access and access-event tracking | SC, AC, AU, PT |
| Model/extension execution abuse | Signed allowlisted artifacts; no uploaded scripts or remote model URLs; secure XML/parser settings (no unsafe external entities); bounded evaluation; restricted extensions and egress | SI, SC, CM |
| Supply-chain compromise | Pin versions/digests; approved dependencies; SBOM per image and SDK; SCA/SAST, image scanning, provenance attestations and signing; trusted build system | SA, SR, SI |
| Audit tampering | Restricted append-oriented journal, integrity verification, access monitoring, justified retention and tested restore | AU, CP, SI |
| Denial of service | Rate quotas, input limits, isolation, resource budgets, resilient replicas and overload handling | SC, SI, CP |
| Vulnerability and incident response | Named remediation owners, release/pipeline checks, continuous monitoring, tested patch/rollback and escalation processes | RA, SI, IR, CA |
| Runtime misconfiguration | Hardened images, non-root, read-only root filesystem where feasible, minimal capabilities, network segmentation, reviewed IaC | CM, SC |
| Third-party/cloud risk | Approved services, inherited control evidence, contractual responsibilities, agency authorization and documented residual risks | SA, SR, CA |

*Indicative control-family references are not a complete or validated compliance crosswalk. Establish control IDs, enhancements, parameters, applicable overlays, control owners, evidence and inherited/shared responsibilities in the system security plan (SSP).

Use cryptographic modules validated to the required FIPS standard where applicable, agency-approved identities and key-management mechanisms, and applicable data residency, privacy and records rules. Assess applicability of HIPAA, Privacy Act requirements, FTI overlays, and other program-specific obligations based on actual information types and agreements; do not assume that every Medicaid workflow carries identical obligations.

### 12.2 Logging, explainability and replay

Separate three kinds of records:

| Record | Purpose | Data handling |
|---|---|---|
| Operational telemetry | Health, performance, troubleshooting | No raw PII/PHI; correlation IDs, aggregate outcome metrics and release versions |
| Decision receipt/journal | Provenance, accountability, quality and authorized case review | Restricted structured identifiers, releases/digests, outcomes, reasons, timestamps and source pointers; policy-approved retention |
| Reproducibility evidence | Reconstruct the normalized facts and policy context of a past decision | Encrypted, tightly authorized minimal input snapshot or versioned pointer to a retained authoritative source; access auditable; retention/deletion policy |

An input digest alone cannot reconstruct historic facts. If raw snapshots cannot lawfully or appropriately be retained, rely on an approved versioned authoritative source and explicitly document replay limitations. Do not promise perfect reproducibility if original evidence or runtime artifacts are unavailable.

Hashing a beneficiary identifier does not necessarily make it anonymous. Use appropriately scoped opaque identifiers, key-protected integrity digests and minimization. No raw input payloads in generic request logs, tracing, exception messages, crash dumps, analytics or third-party tooling. Filter telemetry labels to avoid high-cardinality identifiers and accidental sensitive disclosure.

Authoritative reasons must be mapped to approved source references and stable business reason codes. Engine debugging traces remain restricted; they are not applicant-facing explanations or legal notices. Use authorized review processes to correct errors, issue notices, and handle disputes or appeals where applicable. Never infer that an engine result is exempt from due process or program obligations.

### 12.3 Open-source maintenance

Open source provides inspectability and licensing flexibility; it is not a guarantee of security or low effort. Assign a named engineering owner and backup for:

- Dependency inventory, version selection, patch windows and CVE triage.
- Monitoring project releases, governance, supported JDKs, dependency changes and licensing changes.
- Independent source and dependency review, maintenance agreements or paid support if necessary.
- Regression and engine-conformance tests on every engine or expression-language upgrade.
- Artifact signing key rotation/revocation, build attestation verification and compromise response.
- Continuity planning if a project is abandoned, incompatible or changes license. Maintain source/model exports and a tested exit plan rather than assuming a fork would be inexpensive.

## 13. Verification strategy

### 13.1 Test layers

| Layer | Verification |
|---|---|
| Schema and static model | Valid identifiers, types, allowed FEEL/profile, dependencies, invalid or incomplete tables, duplicate rule IDs |
| Normative decision tests | Policy-owner-approved cases derived from authoritative requirements, including exceptions and non-obvious paths |
| Boundary / property tests | Effective-period edges, null/unknown, precision, invalid values, conflicting facts, timezone/calendar semantics |
| Semantic conformance | Candidate DMN engines against adopted standard profile and fixtures; compare hit policies, output types and numeric/date behavior |
| Regression and differential tests | Compare previous release and ODM using approved synthetic or restricted representative cases; reason and trace equivalence, not only top-level outcome |
| API/SDK contract | Shared fixture tests for Java and TS, authorization, schema changes, errors, timeout and idempotency |
| Security and privacy | Access isolation, parser abuse, malicious artifact, resource exhaustion, scan/policy gates, log redaction |
| Integration and recovery | Missing artifact, activation synchronization, concurrent duplicate requests, durable journal failure, backup/restore, replay, rollout and rollback |
| Load and usability | Representative warm/cold throughput, p95/p99, memory, batch contention; engineers and policy reviewers complete change workflow |

Testing against ODM is essential but not the definition of correctness. A legacy rule may itself be wrong, superseded or affected by data differences. Adjudicate disagreements using authoritative policy and approved normative cases. Never simply alter the new engine output to match an unexplained legacy result.

### 13.2 Example policy test fixture (synthetic)

```json
[
  {
    "name": "Unknown evidence requires more information",
    "asOfDate": "2026-12-15",
    "facts": {
      "evidenceStatus": "UNKNOWN",
      "recordConsistency": "CONSISTENT"
    },
    "expected": {
      "outcome": "NEEDS_INFORMATION",
      "reasonCodes": ["EVIDENCE_UNVERIFIED"],
      "ruleIds": ["ER-002"]
    }
  },
  {
    "name": "Conflicting records require review",
    "asOfDate": "2026-12-15",
    "facts": {
      "evidenceStatus": "VERIFIED",
      "recordConsistency": "INCONSISTENT"
    },
    "expected": {
      "outcome": "REVIEW_REQUIRED",
      "reasonCodes": ["RECORD_CONFLICT"],
      "ruleIds": ["ER-001"]
    }
  }
]
```

The release gate also tests before/on/after effective dates and superseding or retroactive policy releases. Keep approved policy tests together with models and source references. Use synthetic data in local developer and general CI environments; use restricted datasets only under explicit authorization in controlled environments.

## 14. ODM transition and compatibility strategy

### 14.1 Inventory and discovery

Export or inventory approved ODM rule projects, RuleApps/rulesets, rule flows, business/execution object models (BOM/XOM), vocabulary, decision tables, native rules, version dependencies, test scenarios, effective-date logic, deployment configurations and calling systems. Identify authoring users and actual governance practices.

Classify rule families:

| Migration class | Typical characteristics | Strategy |
|---|---|---|
| A — Direct decision | Deterministic table/expression and typed facts | Model in DMN, construct normative and parity tests |
| B — Composite decisions | Reusable decisions, explicit dependencies or scoped orchestration | DMN DRD and explicit composition; validate evaluation order and data semantics |
| C — Complex inference | Mutable facts, chained rule activations or implicit priority | Analyze DRL feasibility or retain ODM pending redesign; rigorous inference/parity tests |
| D — External side effects/workflow | Rules depend on service calls, state mutation or workflow progression | Move side effects/coordination into application or dedicated workflow layer; review transaction semantics |
| E — Obsolete or duplicated logic | Unused or superseded decisions | Retire only with policy owner and consumer approval |

Avoid assuming a one-click ODM-to-DMN translation. Translating rule syntax does not establish equivalent semantics. Preserve rule-to-source mappings and legacy identifiers for historical records.

### 14.2 Incremental replacement

```mermaid
flowchart LR
    C["Existing and new consumers"] --> A["Stable decision API / SDK"]
    A --> R["Authorized decision routing"]
    R -->|"Current authority"| O["ODM adapter"]
    R -->|"Shadow only during comparison"| N["Candidate engine adapter"]
    O --> J["Authoritative decision journal"]
    N --> X["Restricted differential results"]
    O --> X
    X --> V["Policy / engineering adjudication"]
    V --> G["Approved cutover by decision family"]
    G --> R
```

Figure 7. Strangler migration. After approved cutover, the new engine becomes authoritative for the selected decision family; the former authority can be retained for controlled rollback where policy permits.

1. **Baseline:** Establish the actual ODM license/support and infrastructure baseline, representative decision inventory, integration and change lead time.
2. **Encapsulation:** Introduce the common decision API and SDKs; initially route selected decisions to ODM. Measure and improve consumer ergonomics independent of new rule modeling.
3. **Proof of concept:** Migrate a representative bounded table and a complex rule family requiring dependencies/effective dates. Test Drools DMN and Flowable where compatible; test DRL only for a demonstrated inference gap.
4. **Shadow:** Execute the candidate against approved, equivalent normalized facts and pinned versions. Evaluate the workload and privacy/storage implications; never let shadow calls trigger operational actions, notices or benefit outcomes.
5. **Adjudication:** Categorize semantic, data-mapping, version-selection and legacy defects. Document policy-approved intentional changes. Close unexplained mismatches.
6. **Controlled cutover:** Route a decision family to the new service behind an approved routing and activation configuration. Monitor performance, outcome distribution and operational incidents; use deterministic routing by decision family and policy release.
7. **Repeat:** Migrate remaining families according to dependency graph, ownership and risk.
8. **Retire:** Retain required ODM artifacts and audit history, remove obsolete connectors and credentials, verify downstream dependencies, assess contract termination and records obligations, and decommission under approved change controls.

For a rule family, cutover requires a signed policy and engineering approval, complete normative cases, resolved parity findings, operational readiness, incident/rollback procedures, adequate support and the applicable security authorization. Never assume percentage parity alone is sufficient for eligibility decisions.

## 15. Economics and operational trade-offs

Assess multi-year total cost of ownership (TCO), not an unverified estimate of license savings.

| Cost category | ODM baseline inputs | Candidate target inputs |
|---|---|---|
| License/subscription | Actual license metric, contract term, add-ons and support | Core OSS licensing plus paid editor, support, distribution or enterprise offering where needed |
| Cloud/infrastructure | Current runtime, repositories, database, monitoring, non-prod | Container compute, storage, registries, CI/CD, security/monitoring and backup |
| Development/change | Current engineering and analyst time per change, training | Contract/SDK platform maintenance, model development and reviewer tooling |
| Migration | Existing asset/export and knowledge costs | Inventory, translation, parallel runtime, parity tests, adjudication and retraining |
| Support/security | Existing vendor SLA, patching and staffing | Named OSS support ownership, patching, CVEs, upgrades, optional maintenance support |
| Compliance | Current authorization and evidence processes | Updated boundary, control assessment, assurance and continuous monitoring |

Suggested model: compare three- and five-year scenarios with one-time migration costs, annual recurring costs, staffing sensitivity, parallel-run duration, and contract renewal constraints. Measure rule-change lead time and escaped policy defects as well as financial cost. No vendor prices, annual savings or ROI are assumed in this draft.

## 16. Delivery roadmap and PoC acceptance

### Milestone A — Establish the baseline

- Inventory decision families, data sources, policy owners, SDK consumers and rule dependencies.
- Confirm operational pain points, licenses and team skills through interviews and evidence.
- Identify security categorization, approved landing zone, privacy constraints and rule/data disclosure limitations.
- Define target SLOs, reason taxonomy, authorization, and normative cases.

### Milestone B — Architecture proof

- Build a minimal Java service with OpenAPI, typed canonical request/response, signed test release, temporal resolver and minimal durable receipt.
- Implement ODM and Drools DMN adapters; run a Flowable comparison on the agreed DMN profile. Evaluate direct embedding versus Kogito on the same fixtures, including packaging, model versioning and generated-service boundary.
- Build Java and TypeScript SDKs and demonstrate integration with a test application.
- Migrate representative synthetic and authorized ODM-derived models; demonstrate authoring, review, source linkage, change, activation and historical replay. Test KIE IDE/browser authoring and a minimal embedded editor integration with representative policy reviewers; exercise scenario authoring, semantic diff and approval integration. Demonstrate a DRL family only if discovery establishes an inference requirement.
- Package and run as an OCI container on two approved test deployment substrates where available.
- Capture runtime behavior, resource utilization, security scans, license/support inventory, semantic discrepancies and developer/reviewer usability. Compare the complete remaining management-plane build/integration work with the ODM baseline and explore BAMOE/support terms if contractual support is required.

### Milestone C — Production readiness

- Finalize technology ADR, semantic profile, control mappings, security/privacy plan and authorization strategy.
- Establish release governance, operational ownership, observability, incident response, backup/recovery and supply-chain evidence.
- Complete controlled shadow, cutover and rollback procedures for the first bounded rule family.

### Milestone D — Progressive migration

- Expand by rule family, prioritizing correctness, policy ownership, value and dependency order.
- Reassess need for advanced inference, separate deployment units, batch, and visual authoring.
- Measure change lead time, cost, service SLOs, parity and user outcomes; retire ODM only when dependencies and records requirements are resolved.

PoC exit evidence:

- All approved normative cases pass; all differential discrepancies are documented and adjudicated.
- Java and TypeScript applications call the same typed contract without native engine types.
- Rule-only change does not require a consumer or SDK rebuild when contract compatibility is preserved. Demonstrate separately approved policy activation, including an artifact-only change in direct embedding and a model-packaged image release in Kogito.
- For the direct-embedding reference vertical slice, deploy policy 2.3.1, evaluate via both SDKs, author/test/approve/sign and stage 2.4.0 from the separate policy repository, activate it, and evaluate the intended changed and unchanged outcomes. Capture evidence that the appliance OCI image digest and runtime process/container instance identities remained unchanged throughout the compatible policy-only update; confirm no appliance build, rollout, restart or SDK rebuild was required.
- Exercise partial/failed staging and unauthorized or invalid-signature artifacts, concurrent in-flight old-version evaluations, correct as-of/knowledge-time selection and routing, replica replacement, and authorized historical reconstruction. Verify that failed preparation or activation leaves existing authorized bindings intact and no fallback policy is silently substituted.
- A runtime-only patch does not change the selected policy release; the candidate proves compatibility and normative behavior across supported versions.
- Both deployment paths demonstrate concurrent/as-of release selection, coordinated activation, one pinned binding per evaluation, auditable actual runtime identity, and a failed-activation/rollback exercise.
- Historical reproduction succeeds under agreed data retention constraints; retrospective reassessment is distinct.
- No unsigned or unapproved model executes as authoritative policy.
- The modeled rule review workflow is usable by intended policy reviewers.
- Representative latency, resource use, concurrency and recovery results meet agreed PoC thresholds.
- Security, licensing, support and operating cost gates are verified for exact candidate versions.

## 17. Proposed architecture decisions (ADRs)

| ID | Proposed decision | Rationale / consequences | Status |
|---|---|---|---|
| ADR-001 | DMN-first, constrained FEEL profile | Standard artifacts and reviewable tables; exceptions require explicit justification | Proposed |
| ADR-002 | Lead with Drools DMN; compare Flowable | Java alignment, useful expressive range; verify maintenance and authoring needs | Proposed / PoC |
| ADR-003 | Common decision service API and thin SDKs | Decouples applications and engine; introduces service availability dependency | Proposed |
| ADR-004 | Engine adapters internal, no universal rule API | Preserve domain semantics and prevent vendor objects leaking into clients | Proposed |
| ADR-005 | OCI runtime and signed immutable releases | Portable deployment and auditability; requires artifact governance | Proposed |
| ADR-006 | Policy effective-time/knowledge-time and version pinning | Correct historical reconstruction and authorized retroactive changes; greater catalog complexity | Proposed |
| ADR-007 | Durable authoritative receipts, restricted evidence | Trustworthy audits without sensitive payloads in telemetry; storage/retention cost | Proposed |
| ADR-008 | ODM coexistence and rule-family migration | Reduces cutover risk; temporary dual operations and mapping complexity | Proposed |
| ADR-009 | Separate business decisions from workflow and access-control policies | Clear responsibilities and safer integrations; consumer workflow must handle outcomes | Proposed |
| ADR-010 | Git-backed initial governance; validate visual tooling with reviewers | Avoid rebuilding a full BRMS prematurely; analyst experience must be proven | Proposed |
| ADR-011 | Reuse KIE authoring and scenario tools; integrate only needed management views | Reduce custom editor engineering while preserving standard models; secure hosting, accessibility and compatibility need validation | Proposed / PoC |
| ADR-012 | Evaluate direct embedding versus Kogito behind the canonical API | Reuse service generation where beneficial without leaking engine interfaces; verify release lifecycle, replay and operational costs | Proposed / PoC |
| ADR-013 | Define a Decision Appliance with a stable named-decision SDK and engine execution port | Small language-neutral contract, pluggable implementation, no engine selection or native types exposed to consumers | Proposed |
| ADR-014 | Application/runtime releases and policy releases have distinct approval and activation paths | Permit separately loaded artifacts or immutable model-packaged runtime images; catalog binds exact compatible identities; no implicit policy activation | Proposed / PoC |
| ADR-015 | Git-backed policy pipeline publishes signed immutable releases independent of appliance software pipeline | Reuse KIE validation and CI; separate content review, stage evidence and activation; no direct production edit, mutable latest tag or automatic scanner activation | Proposed / PoC |
| ADR-016 | Coordinate policy activation through authoritative catalog and pinned execution bindings | Prepare compatible versions before activation; support safe concurrent evaluation and historical replay without per-replica independent switching | Proposed / PoC |

## 18. Risks and open questions

| Risk or question | Action |
|---|---|
| What installed ODM version, rules, licensing entitlements and support commitments exist? | Obtain contract/inventory and architecture baseline |
| How many decision families use inference, side effects or ruleflow-specific ordering? | Classify and test actual rule patterns before selecting engine |
| Who authors and approves changes today, and how frequently? | Observe analyst/technical workflows; validate editor usability |
| Are decisions used for authoritative eligibility, preliminary screening, or case review? | Define domain decision authority and approved downstream processing |
| Which information types are present (PII/PHI, FTI, other regulated data)? | Categorize system; establish approved data sources, retention and privacy controls |
| How are retroactive corrections handled, and which date defines applicable policy? | Obtain program-specific policy definitions and design bitemporal catalog tests |
| Are historical input snapshots available and retainable? | Define evidence storage or authoritative replay pointers and limitations |
| What throughput, latency, peak/batch volume, availability, RPO/RTO and staffing are required? | Measure existing workload and agree target service objectives |
| Does the organization already operate an approved container, CI/CD, identity or database platform? | Reuse approved services and controls; avoid introducing unnecessary infrastructure |
| Will open-source maintainers/support meet federal program continuity expectations? | Review exact releases, vendor/third-party support options, SBOM and upgrade path |
| Could a shared service become a bottleneck or excessive cross-domain coupling? | Use bounded decision contracts; split deployment by measured load and ownership |
| Does model portability hold across candidate engines? | Adopt conformance profile and run fixtures; retain explicit capability limitations |

## 19. Conclusion

The strategic shift is from **an ODM-dependent application ecosystem** to **an engine-independent decision service with governed policy releases**. It does not require rewriting the rules engine or replicating every ODM enterprise tool immediately.

A pluggable Decision Appliance with an open-source DMN engine inside a modest Java service offers a promising technical starting point. Distinguishing application releases from policy releases is essential: rule ownership, activation, and historical reproducibility must not depend on whether an engine uses dynamic policy artifacts or immutable model-packaged containers. KIE already supplies visual modeling, scenario authoring and native engine capabilities, so the proposed design reuses those tools rather than custom-building a complete BRMS. A stable API and ergonomic Java/TypeScript SDKs make the service usable regardless of the consumer technology stack. A robust, secure model lifecycle and temporal decision journal are as important as the evaluator itself, particularly for Medicaid-related decisions.

Use the PoC to establish correctness, maintainability, auditability and analyst usability before choosing a permanent engine. Keep ODM behind the abstraction until each replacement decision is validated, authorized and operationally ready.

## References

Primary sources used for the initial technical comparison and framework context (reviewed December 28, 2026). Validate exact product versions, standards, project status, licensing, deployment options and security requirements at procurement/design approval.

- **R1.** IBM — [ODM Decision Server overview](https://www.ibm.com/docs/en/odm/9.5.0?topic=rules-overview-decision-server).
- **R2.** IBM — [ODM Decision management and governance](https://www.ibm.com/docs/en/odm/9.5.0?topic=manager-decision-management-governance).
- **R3.** IBM — [ODM Decision Server integration, testing and deployment](https://www.ibm.com/docs/en/odmoc?topic=components-decision-server). Cloud documentation is used as component context, not as evidence of the installed environment.
- **R4.** CMS — [Medicaid General Information, Eligibility and Entitlement Manual, Pub. 100-01](https://www.cms.gov/regulations-and-guidance/guidance/manuals/internet-only-manuals-ioms-items/cms050111).
- **R5.** OMG — [Decision Model and Notation specification](https://www.omg.org/spec/DMN/) and [DMN overview](https://www.omg.org/dmn/).
- **R6.** Apache KIE — [Drools](https://kie.incubator.apache.org/drools/) and [DMN engine / conformance](https://kie.apache.org/components/drools/drools_dmn/).
- **R7.** Apache KIE — [Source project and license information](https://github.com/apache/incubator-kie).
- **R8.** Apache Incubator — [KIE project status](https://incubator.apache.org/projects/kie.html).
- **R9.** Flowable — [Open-source engines and licensing](https://www.flowable.com/open-source) and [source code](https://github.com/flowable/flowable-engine).
- **R10.** Open Policy Agent — [Policy language](https://www.openpolicyagent.org/docs/policy-language), [management architecture](https://www.openpolicyagent.org/docs/management-introduction) and [source/license](https://github.com/open-policy-agent/opa).
- **R11.** Camunda — [Camunda 8 licensing](https://docs.camunda.io/docs/reference/licenses/).
- **R12.** Apache KIE/Drools — [DMN documentation (10.1.x)](https://kie.apache.org/docs/10.1.x/drools/drools/DMN/index.html) (decision tables, hit policies and model features; evaluate the selected maintained release).
- **R13.** CMS — [Acceptable Risk Safeguards (ARS)](https://security.cms.gov/policy-guidance/cms-acceptable-risk-safeguards-ars).
- **R14.** NIST — [SP 800-53 Rev. 5: Security and Privacy Controls for Information Systems and Organizations](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final).
- **R15.** NIST — [SP 800-218: Secure Software Development Framework (SSDF), v1.1](https://csrc.nist.gov/Pubs/sp/800/218/Final).
- **R16.** FedRAMP — [Agency responsibilities](https://www.fedramp.gov/2026/responsibilities/agencies/) and [scope](https://www.fedramp.gov/2026/authority/m-24-15/scope/).
- **R17.** FedRAMP — [Using a FedRAMP certified cloud service](https://www.fedramp.gov/2026/agencies/use/).
- **R18.** OMG — [Board of Directors vote to adopt the DMN submission (January 2014)](https://www.omg.org/news/releases/pr2014/01-16-14.htm) (origins, industry participation, and relationship to BPMN).
- **R19.** OMG — [Decision Model and Notation 1.0 (September 2015)](https://www.omg.org/spec/DMN/1.0) (first formal specification, normative and machine-readable artifacts).
- **R20.** OMG — [Decision Model and Notation 1.5, normative specification](https://www.omg.org/spec/DMN/1.5/PDF) (clauses 5–10: DMN context, decision requirements, decision logic, decision tables, S-FEEL and FEEL). Reference edition for background; the runtime compatibility profile remains a PoC decision.

- **R21.** IBM — [Introducing the business object model (BOM)](https://www.ibm.com/docs/en/odmoc?topic=bom-introducing-business-object-model), [BOM and XOM overview](https://www.ibm.com/docs/en/odmoc?topic=models-overview-bom-execution-object-model-xom), and [business action language](https://www.ibm.com/docs/en/odm/9.0.0?topic=languages-business-action-language-bal) (vocabulary and executable model).
- **R22.** Apache KIE/Drools — [DRL language reference (10.0.x)](https://kie.apache.org/docs/10.0.x/drools/drools/language-reference/index.html) (production rules and spreadsheet decision tables).
- **R23.** Apache KIE/Drools — [Rule engine (10.2.x)](https://kie.apache.org/docs/10.2.x/drools/drools/rule-engine/index.html) and [Build, deploy, utilize and run (10.2.x)](https://kie.apache.org/docs/10.2.x/drools/drools/KIE/index.html) (Phreak, KIE sessions and execution modes).
- **R24.** Apache KIE — [Kogito](https://kie.apache.org/kogito/) and [Kogito documentation (10.2.x)](https://kie.apache.org/docs/10.2.x/kogito/) (cloud-native service integration and model-derived decision endpoints).
- **R25.** Apache KIE — [Tools](https://kie.apache.org/tools/), [getting started](https://kie.apache.org/tools/get-started/) and [VS Code extensions](https://kie.apache.org/tools/vscode/) (visual editing, Sandbox, scenario editor and developer workflow).
- **R26.** Apache KIE — [Standalone editors](https://kie.apache.org/tools/editors/) (embeddable npm packages and version-dependent availability).
- **R27.** IBM — [Using decision governance](https://www.ibm.com/docs/en/dbaoc?topic=services-using-governance-decision), [testing and simulation](https://www.ibm.com/docs/en/odmoc?topic=services-testing-simulation-in-decision-center), and [Decision Warehouse monitoring](https://www.ibm.com/docs/en/odm/9.5.0?topic=execution-setting-decision-warehouse-ruleset-monitoring-options) (as applicable; see also version-specific monitoring documentation). 
- **R28.** IBM — [BAMOE product overview](https://www.ibm.com/docs/en/ibamoe/9.4.x?topic=architecture-product-overview) and [BAMOE Canvas](https://www.ibm.com/docs/en/ibamoe/9.4.x?topic=environment-bamoe-canvas) (supported distribution option and Git-oriented visual authoring).

- **R29.** Apache KIE/Drools — [DMN documentation: direct Java model execution (10.1.x)](https://kie.apache.org/docs/10.1.x/drools/drools/DMN/index.html) (DMN runtime, model resolution and context; evaluate chosen maintained release).
- **R30.** Apache KIE/Drools — [Build, deploy, utilize and run (10.2.x)](https://kie.apache.org/docs/10.2.x/drools/drools/KIE/index.html) (KIE modules, artifact identities and programmatic builds).
- **R31.** Apache KIE/Drools — [Migration guide: Kogito microservices (10.2.x)](https://kie.apache.org/docs/10.2.x/drools/drools/migration-guide/index.html) (resource packaging, generated model-derived services and migration considerations).

- **R32.** Apache KIE/Drools — [DMN documentation: configurable model and decision-table validation (10.0.x)](https://kie.apache.org/docs/10.0.x/drools/drools/DMN/index.html) (schema, semantic model and decision-table analysis; confirm exact selected release behavior).
- **R33.** Apache KIE/Drools — [Build, deploy, utilize and run (10.1.x)](https://kie.apache.org/docs/10.1.x/drools/drools/KIE/index.html) (KIE Scanner behavior and production snapshot-version caution).
- **R34.** Sigstore — [Cosign quickstart](https://docs.sigstore.dev/quickstart/quickstart-cosign/) and [signing blobs](https://docs.sigstore.dev/cosign/signing/signing_with_blobs/) (example artifact-signing capabilities; use an agency-approved trust model and tooling).

---

*Draft assumptions:* The current platform is ODM, not a specifically identified edition/deployment. The organization is evaluating alternatives for Medicaid-related business decisions, likely with Java backend services and TypeScript/JavaScript web applications. No installed architecture, proprietary rules, source code, actual costs, SLOs, data-classification findings or approved deployment environments have been supplied. The technology recommendation, illustrative thresholds, rule examples, weights and topology are design proposals for validation rather than established requirements.
