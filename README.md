# Agentic Software Delivery on Google Cloud

A hands-on tutorial and interview guide for a **Software Engineer III on a Customer team**, grounded in the [Google Cloud Professional Agentic Architect exam guide](https://services.google.com/fh/files/misc/professional_agentic_architect_exam_guide_english.pdf). The project below is a fictional reference implementation. Sample tickets, results, and thresholds are illustrative.

## Contents

1. [Turn requirements into agent-ready work](#1-turn-requirements-into-agent-ready-work)
2. [Assign and execute build, test, release, and validation](#2-assign-and-execute-build-test-release-and-validation)
3. [Coordinate architecture, product, UX, QA, and documentation](#3-coordinate-architecture-product-ux-qa-and-documentation)
4. [Review agent-generated work](#4-review-agent-generated-work)
5. [Build agents for software engineering](#5-build-agents-for-software-engineering)
6. [Apply the agentic development lifecycle](#6-apply-the-agentic-development-lifecycle)
7. [Integrate tools, MCP, and multiple agents](#7-integrate-tools-mcp-and-multiple-agents)
8. [Lead secure and scalable adoption](#8-lead-secure-and-scalable-adoption)
9. [Keep up with changing models, frameworks, and governance](#9-keep-up-with-changing-models-frameworks-and-governance)
10. [Capstone and verification](#capstone-and-verification)

## Certification map and running project

The exam spans five areas. The percentages describe the approximate weighting in the linked guide. Product interfaces and availability can change by version, region, and account. The examples label platform-neutral contracts and sample implementations explicitly.

| Exam area | Approx. weight | Tools and decisions covered here |
|---|---:|---|
| Low-code agent development | 13% | Gemini Enterprise Workflow Builder, CX Agent Studio, Agent Search, data connections and workflow state |
| Coding agents | 17% | Antigravity App, IDE integrations and CLI, sandbox permissions, rules, skills, hooks, subagents and MCP |
| Custom agents | 33% | Google ADK, Gemini model selection, Agents CLI, RAG and Vector Search, managed sessions, Memory Bank, tools and A2A |
| Evaluation and deployment | 22% | ADK eval sets, managed Gen AI evaluation, deterministic verifiers, Agent Runtime, Cloud Run, GKE, observability |
| Security and governance | 15% | Agent Identity, Agent Registry, Agent Gateway, Model Armor, human approval, least-privilege access |

**Running project — Customer Case Timeline.** A support representative needs a chronological view of customer case events. Representatives can view cases they are assigned to. Supervisors can view cases within their queue. Internal notes and unnecessary personal information are excluded from the response. There is also an accessibility requirement for the timeline UI. The application uses a Java/Spring Boot API on Cloud Run, PostgreSQL on Cloud SQL, and a web client. This is one illustrative stack.

Use **Antigravity** for AI-assisted engineering inside a scoped repository workspace. Use **ADK** to develop a reusable delivery assistant that drafts work packets, gathers evidence, and evaluates handoffs. **Gemini** supplies model capabilities. **Agent Runtime** can host the deployed ADK assistant. Use **Cloud Run** for the customer API and, where appropriate, independently deployable tools. A coding agent's access to a sandbox and a production application's authority to read customer records are two separate trust domains.

~~~mermaid
flowchart TD
    A["Product owner supplies approved intent"] --> B["ADK Planner drafts work packets"]
    B --> C["Investigator retrieves approved evidence"]
    C --> D["Engineer reviews plan"]
    D --> E["Antigravity edits a sandbox branch"]
    E --> F["CI tests and records evidence"]
    F --> G["Release owner approves promotion"]
    G --> H["Validate canary and monitor"]
~~~

## 1. Turn requirements into agent-ready work

**Goal.** Convert intent into individually testable tasks with explicit dependencies, authorized context, and definitions of done. Start with the business decision. For example, product must resolve whether a supervisor has organization-wide or queue-scoped access before engineering encodes the rule. A model can identify the ambiguity and propose options for the owner.

### Method

1. Identify actors, outcomes, data sensitivity, edge cases, and unresolved decisions. Capture nonfunctional constraints such as the performance budget, retention policy, accessibility, and availability.
2. Retrieve approved sources by scope. Gemini Enterprise Agent Search can support discovery in configured sources. A custom ADK agent can use Agent Retrieval, Vector Search, or another approved retrieval path. Preserve source ID, revision, owner, and retrieval time. Apply access filters before results reach the model.
3. Write acceptance criteria with observable inputs and outputs. Connect each criterion to an owner, implementation task, verification method, and evidence artifact.
4. Size each task around one reviewable outcome. Identify dependencies, explicit file boundaries, permitted tools, and a stop condition. Carry requirement and case IDs through the plan, code review, CI results, and release record.
5. Use a structured Gemini response when supported, then validate its shape and references in application code. Schema validity checks the shape. An owner or source-backed rule still needs to validate business semantics.

### Worked example — requirement traceability

| Requirement | Implementation packet | Evidence |
|---|---|---|
| AC-01. Assigned representative can read case events | Add authorization and repository query | Assigned case returns events. Unassigned and cross-tenant requests follow the API's approved error contract. |
| AC-02. Notes and unrelated personal information are excluded | Introduce an explicit response projection | Serialization test checks the allowlisted fields. API test uses records containing internal notes. |
| AC-03. Timeline ordering is stable | Sort by event time and unique event ID. Define a cursor if paging is in scope. | Fixture with equal timestamps produces stable order across repeated queries. |
| AC-04. Timeline is accessible | Design timestamp semantics, focus behavior, and reading order with UX | Keyboard walkthrough, applicable automated accessibility checks, and a screen-reader review. |

Example work packet for the coding agent. This YAML represents an application contract.

~~~yaml
task_id: CT-API-02
requirement_ids: [AC-02]
owner: customer-api
source_revisions:
  - customer-timeline-contract@v3
depends_on: [CT-API-01]
scope:
  read: [docs/contracts, src/main/java, src/test/java]
  write: [src/main/java, src/test/java]
allowed_actions: [read_repository, propose_patch, run_affected_tests]
deliverables: [response_projection, serialization_test]
acceptance:
  - Expose eventId, occurredAt, and displayType.
  - Exclude internal notes and contact data.
stop_when:
  - An approved contract is missing or inconsistent.
  - The change requires a schema migration or broader access.
~~~

**Scenario questions**

1. **Product says supervisors need “all cases.” What do you do?** Ask product and security to settle the scope, record the decision, and add positive and negative access tests. Continue independent tasks such as defining the response projection with synthetic fixtures.
2. **Agent Search returns two incompatible contracts. Which one does the agent use?** Match authoritative ownership, approval status, effective date, and version. If both qualify, surface the conflict with citations and hold tasks that depend on it.

Sources: [Gemini Enterprise Workflow Builder](https://docs.cloud.google.com/gemini/enterprise/docs/workflow-builder) · [Gemini platform overview](https://docs.cloud.google.com/gemini/platform/overview)

## 2. Assign and execute build, test, release, and validation

**Goal.** Give each stage an accountable owner, permitted actions, a required artifact, and a transition condition. A lifecycle covers both the **customer application** and the **delivery assistant**. The app can ship a Spring Boot API change while the assistant can independently ship a new prompt, workflow graph, tool schema, or model version.

| Stage | Agent assignment | Human responsibility | Transition evidence |
|---|---|---|---|
| Plan | Planner drafts work packets. Investigator gathers references. | Engineer and product owner agree on acceptance criteria and ambiguities. | Approved plan with source revisions and dependencies |
| Build | Antigravity implements the approved patch within a sandbox branch. | Engineer owns design decisions and reviews the diff. | Commit, diff, dependency changes, and linked task IDs |
| Test | A test-generation role proposes cases. CI runs the suites under its own identity. | QA and engineering check risk coverage and investigate failures. | Unit, integration and contract results, plus targeted ADK evals for assistant changes |
| Release | Release assistant gathers evidence and prepares release notes. | Authorized owner reviews scope and decides promotion. | Build digest, CI record, release approval, and rollback target |
| Validate | Monitor summarizes canary signals and end-to-end checks. | Release owner decides to continue, hold, or roll back. | SLO indicators, customer workflow checks, and any post-release actions |

### Worked example — assign parallel work and retain reproducibility

After the API contract is approved, the engineer can assign the API patch, test design, and documentation draft independently. The coding and test agents start from the same approved revision. The test role also gets acceptance criteria, boundary cases, and synthetic test data. CI executes the independent tests against the candidate commit. The docs role validates examples against the candidate schema. The merge step checks for inconsistent assumptions across these outputs.

A release record can include the application image digest, source commit, OpenAPI contract revision, database migration version, ADK and model versions where relevant, evaluation dataset revision, approval record, and previous deployable digest. Build once and promote the same image through environments. For the application on Cloud Run or GKE, Cloud Deploy can support progressive rollout. For an assistant on Agent Runtime, choose the rollout method supported by your deployment setup. A versioned endpoint with application-level routing is one option when you control that routing.

**Scenario questions**

1. **The feature code is ready, but the golden ADK suite fails after a model upgrade. Do you ship?** Confirm which deployment is affected. If the assistant and API are independently versioned and the failure belongs to the assistant, hold its upgrade. Release the API only after its own gates pass and you verify compatibility with the currently deployed assistant.
2. **Canary p95 rises while some requests fall back to a slower model. How do you decide?** Compare the affected cohort with the baseline. Use traces to split model time, tool time, and retry overhead. Pause or roll back based on the agreed budget, then rerun the failing case in staging.

Sources: [Develop an ADK agent on Agent Runtime](https://docs.cloud.google.com/gemini/platform/build/runtime/create-an-adk-agent) · [Cloud Deploy canary walkthrough](https://docs.cloud.google.com/deploy/docs/deploy-app-canary)

## 3. Coordinate architecture, product, UX, QA, and documentation

**Goal.** Make the same approved requirement and evidence usable by people who have different responsibilities. The assistant can uncover mismatches and draft review material. Decision owners resolve disagreements and approve changes.

| Team | Human decision | Artifact an agent can prepare |
|---|---|---|
| Product | Scope, user outcomes, priority, acceptance | Requirement summary, open questions, and acceptance matrix |
| Architecture and security | Boundaries, data access, resilience, trade-offs | ADR draft and permission or data-flow matrix |
| Engineering | Implementation and operability | Patch, technical plan, observability design, and rollback procedure |
| QA | Coverage, risk acceptance, and release evidence | Test cases traced to requirements, edge cases, and fixtures |
| UX and accessibility | Interaction behavior, usability, and feedback | Annotated state matrix covering empty, loading, error, and restricted cases |
| Technical documentation | Terminology, examples, support guidance | Draft documentation and example payloads checked against the contract |

### Worked example — resolve a UI and API conflict

The product ticket says “No events.” The UX draft calls for a distinct “You don’t have access” state. Security wants the external API to avoid disclosing whether a cross-tenant case exists. Ask the Investigator to locate the approved error contract, identify the conflicting wording, and propose language for each authorized state. Record the final decision in an ADR or linked product decision. Then regenerate OpenAPI examples, QA tests, and help text from that revision. An automated check can flag downstream tasks referencing an older decision version.

Use **Workflow Builder** to prototype an internal intake and clarification workflow across supported enterprise sources. **CX Agent Studio** is an option for designing customer-interaction flows when the customer-facing assistant needs managed conversational routing and escalation. Use **ADK** for custom orchestration, typed handoffs, or verification logic that requires application code.

**Scenario questions**

1. **QA finds an undocumented pagination rule after the agent generates tests. Who owns the correction?** Engineering and product confirm the contract with QA. Update the source, add stable-order and boundary tests, and rerun agents against the new revision. Link the change to the original review.
2. **Documentation and code disagree on the access error. Which one wins?** Consult the approved interface contract and security decision. Escalate if those conflict. Correct the implementation or docs after the owner confirms the decision, and add a contract check to catch drift.

Sources: [Gemini Enterprise Workflow Builder](https://docs.cloud.google.com/gemini/enterprise/docs/workflow-builder) · [Google Cloud certification guide](https://services.google.com/fh/files/misc/professional_agentic_architect_exam_guide_english.pdf)

## 4. Review agent-generated work

**Goal.** Review output where it can be verified. A model's completion statement is one signal. CI logs, compiled contracts, human-reviewed source links, and durable system records provide the evidence needed for acceptance.

| Output | Review questions | Verification |
|---|---|---|
| Requirements | Does each statement trace to an approved source? Are assumptions and exclusions explicit? | IDs and revisions validated in code. Product reviews any newly inferred behavior. |
| Code | Does the diff preserve authorization, data minimization, transactions, and compatibility? | Code review, compile and lint, dependency policy, unit and contract tests. Verify SQL and indexes with representative data when changing query patterns. |
| Tests | Would the tests fail when a requirement is violated? Do they cover negative paths and boundary conditions? | Introduce a small deliberate regression in a local test fixture and confirm the relevant test fails. Test contracts against actual serializers and allowed roles. |
| Docs | Are examples accurate, current, and free of sensitive content? | Validate payloads against the published schema. Check links, verify commands in a safe environment, and inspect wording with the relevant owner. |
| Agent outputs | Did the right agent act on the right context? Did tools and outputs respect policy? | Inspect trace spans, validate arguments and evidence IDs, and verify external state when the workflow performs an action. |

### Worked example — grade the Case Timeline delivery assistant

| Test case | Verifier | Release significance |
|---|---|---|
| Agent proposes fields from a superseded contract | Resolve source revision against approved fixture | Fail evidence validation. Escalate if the stale fields expose internal data. |
| Agent gives a good summary while the diff exposes internal notes | Negative serialization or integration test | Critical. Block release. |
| Agent invents a passing test | CI job result and commit digest | Block the evidence gate. |
| Agent correctly summarizes a patch in an unhelpful release note | Rubric judge and docs review | Improve clarity before external publication. |

Use three evaluation layers:

- **Model evaluation:** Freeze task, prompt, tools and retrieved context when comparing model capability. Measure schema validity, required facts, tool selection, and abstention.
- **Component evaluation:** Check retrieval recall for expected evidence, source freshness and access scope, tool arguments and failures, handoff completeness, and memory isolation.
- **Agent evaluation:** Grade outcome, trajectory constraints, external state, latency, and cost. Use ADK evaluation sets for local regression and managed Gen AI evaluation for deployed or trace-based assessments. Use deterministic assertions for concrete outcomes and calibrated rubric graders for semantic quality.

A valid trajectory can allow evidence lookups in either order while requiring approval before a release side effect. Test critical cases across repeated runs. Report first-attempt success and consistency, plus failure slices by scenario. Label every metric with its denominator. As an example, **cost per successful task** equals total run costs, including retries and failures, divided by validated successes. Judge metrics should be calibrated against a human-labeled sample before being used to gate releases.

**Scenario questions**

1. **The model judge scores a code change highly, but an access test fails. Which result controls the release?** The deterministic security test. Investigate the violation and repair it or remove the change. Treat the judge's score as independent feedback about readability or fit.
2. **A candidate model improves average task completion, but supervisor-scope tests regress. What do you report?** Report overall and per-slice results, sample size, and failed cases. Block the change if the scoped access gate fails. Diagnose the affected stage using paired traces before altering the prompt or model.

Sources: [ADK evaluation](https://adk.dev/evaluate/) · [Google Cloud agent evaluation](https://docs.cloud.google.com/gemini/platform/optimize/evaluation/agent-evaluation) · [Google Cloud trajectory metrics](https://docs.cloud.google.com/gemini/platform/models/evaluation/agents)

## 5. Build agents for software engineering

**Goal.** Match a use case to the simplest execution pattern you can evaluate and operate. A structured Gemini call can draft a work packet. A fixed workflow can run policy checks. An agent earns its place when it must choose among approved evidence sources or adapt to incomplete context.

| Use case | Recommended starting point | Output and acceptance check |
|---|---|---|
| Requirements analysis | Gemini with structured output, low-code intake, or an ADK Planner for adaptive research | Work packets, open questions, and source IDs. Validate references and obtain owner approval. |
| Code generation | Antigravity in a sandboxed repository workspace | Reviewable change, design notes, and evidence. CI verifies the diff against acceptance tests. |
| Test generation | Antigravity or a specialized ADK role with read access to requirements and contracts | Tests grouped by acceptance ID and risk. Execute them independently. |
| Release support | Deterministic pipeline plus a read-only ADK Release Advisor | Release summary sourced from build and evaluation records. The pipeline enforces promotion controls. |
| Technical documentation | ADK Docs role or Antigravity with a bounded file set | Contract examples and runbooks. Validate examples, linked source versions, and required warnings. |

### Low-code and code-first walkthroughs

**Gemini Enterprise Workflow Builder.** Prototype an internal intake flow. Give it an approved requirements source and a narrow set of tool connections. Start with **Intake → Clarify → Draft → Review**. Store the ticket ID and approved scope in workflow data. Route a missing owner or unresolved access decision to clarification. Route a complete draft to review, where a person can accept or return it for revision. Test a valid ticket, a ticket with conflicting documents, and one where the requester lacks access to the expected source. In an external customer conversation that requires managed interaction design, use **CX Agent Studio** to model conversation states, transition triggers, and human escalation. Validate the relevant product and connector capabilities in your environment.

**Google ADK.** Build the code-first investigator when you need typed inputs, a custom tool, or deeper evaluation. Place the following in `customer_investigator/agent.py`, alongside an empty `customer_investigator/__init__.py`. Configure credentials and set `GEMINI_MODEL` to an approved model ID available in your environment. This sample uses synthetic, read-only fixtures.

~~~python
import os

from google.adk.agents import Agent

EVIDENCE = {
    "AC-01": "contract-v3#access: case representatives must be assigned",
    "AC-02": "contract-v3#projection: expose only eventId, occurredAt, displayType",
}

def lookup_acceptance_rule(requirement_id: str) -> dict:
    """Return approved synthetic acceptance evidence by requirement ID."""
    evidence = EVIDENCE.get(requirement_id)
    if evidence is None:
        return {"status": "missing", "requirement_id": requirement_id}
    return {"status": "ok", "requirement_id": requirement_id, "evidence": evidence}

root_agent = Agent(
    name="customer_investigator",
    model=os.environ["GEMINI_MODEL"],
    instruction=(
        "Look up each requested acceptance criterion with the approved tool. "
        "Report evidence IDs, the supporting text, and any unresolved question. "
        "If evidence is missing, identify the requirement ID and ask for its source."
    ),
    tools=[lookup_acceptance_rule],
)
~~~

Install Google ADK in a Python virtual environment following the linked quickstart. From the directory containing `customer_investigator`, run `adk web` for local development and ask “What evidence supports AC-02 and AC-99?” Expect the approved projection for AC-02 and a missing-evidence report for AC-99. In an automated eval, verify both tool arguments and both expected result statuses. Keep the app, supported Python/ADK versions, model ID, and eval set version together.

### Model, retrieval, and runtime decisions

- **Model:** Start with an approved Gemini candidate and test separate slices for extraction, implementation planning, and ambiguous multi-step investigations. Compare quality, data handling requirements, latency, tool-call reliability, and cost. Use a smaller or faster model on bounded tasks only after that slice passes its checks. Consider Model Garden when evaluating alternative managed or self-hosted models.
- **Knowledge:** Use Agent Search for configured enterprise discovery. Use RAG Engine or Vector Search for an application-specific corpus and compare keyword, semantic, or hybrid retrieval where supported. Preserve document version and access scope. For policy conflicts, use approved-source rules and an explicit clarification path.
- **Sessions and memory:** Use session state for the current ticket, current handoff, and workflow status. Managed sessions help persist the interaction in a deployed ADK application. Use Memory Bank only for justified cross-session context with scoped access and retention. Store requirements approvals and release decisions in authoritative systems of record.
- **Runtime:** Evaluate Agent Runtime for managed agent execution and supported session integration. Cloud Run fits a stateless HTTP service or separately deployed tool. GKE fits workloads that need additional cluster-level networking, scheduling, or isolation controls. Choose based on team operating model, data path, scaling, and deployment requirements.

**Scenario questions**

1. **Would you use a multi-agent system to draft release notes?** I’d start with deterministic collection of linked PRs and test results, followed by one structured generation step. I’d add another role only if it needs a distinct responsibility, evidence scope, or review checkpoint.
2. **A lower-cost Gemini model drafts good documentation but guesses missing requirements. Where could you use it?** Use it for a bounded documentation task with approved facts supplied directly, if that slice passes. Keep clarification checks enforced by the workflow and route ambiguous intake to a qualified model or human owner.

Sources: [ADK Python quickstart](https://adk.dev/get-started/python/) · [Agent Runtime and ADK](https://docs.cloud.google.com/gemini/platform/build/runtime/create-an-adk-agent) · [Memory Bank setup](https://docs.cloud.google.com/gemini/platform/scale/memory-bank/setup) · [Gemini platform overview](https://docs.cloud.google.com/gemini/platform/overview)

## 6. Apply the agentic development lifecycle

**Goal.** Turn decomposition, context scoping, validation, and approval into repeatable controls. This tutorial uses “agentic development lifecycle” for the delivery practices in the job description. In an implementation, each checkpoint has an input, owner, policy decision, durable evidence, and explicit recovery path.

| Checkpoint | Inputs | Validation and authority |
|---|---|---|
| Intake | Requirement, owner, scope | Check that authoritative references and acceptance criteria exist. Ask about unresolved behavior. |
| Plan | Task graph, source manifest, proposed writes | Engineer approves scope and architecture. Limit each worker's files and tools. |
| Build | Approved plan and isolated workspace | Apply repository rules, enforce sandbox permissions, and record changes and test evidence. |
| Review | Diff, automated results, agent traces | Independent CI verifies acceptance tests. Code owners review impact and quality. |
| Release | Immutable candidate, approvals, rollback target | Pipeline checks the approval and exact artifact. Block promotion until gates pass. |
| Learn | Telemetry, user feedback, incidents | Convert recurring defects into regression tests, rules, or reusable skills. |

### Worked example — scope, stop, and resume

The agent starts with ticket `CT-142`, policy revision `v3`, an allowlisted repository path and synthetic fixture IDs. It discovers that altering an internal schema would be necessary. It stops at the scope boundary, records the observed dependency, and asks the owner for a revised ticket. If approval changes the work packet, resume from the updated revision, invalidate the previous approval, and rerun affected tests.

For a durable release action, bind approval to the **request digest, artifact digest, target environment, authorized reviewer, and expiration**. Enforce these fields at the release service or CI/CD boundary. For multi-step ADK graph workflows, a human-input node can obtain confirmation or clarification. Back the downstream action with an independently enforced authorization check. Persist enough state to resume safely and record who decided what. For asynchronous tasks, use timeouts, retry budgets, and idempotency keys. Confirm the final external state after ambiguous errors.

**Scenario questions**

1. **A reviewer approves the plan, then a new commit changes the artifact. Is the old approval sufficient?** The release gate checks the digest it approved. Require a fresh decision for the new artifact and retain the old approval in the audit record.
2. **A model retries a tool after a timeout. How do you prevent duplicate changes?** Give the operation a stable idempotency key, use durable transaction semantics at the destination, and reconcile ambiguous responses against the actual record before retrying or reporting success.

Sources: [ADK human input for graphs](https://adk.dev/graphs/human-input/) · [Antigravity verification and guardrails](https://antigravity.google/docs/learn/verification-and-guardrails/)

## 7. Integrate tools, MCP, and multiple agents

**Goal.** Give each role a narrow capability and make every external action observable. A local function tool is a good fit when the implementation lives with the agent. **MCP** provides a standard interface for connecting an agent to discoverable tools or resources across a process boundary. **Agent2Agent (A2A)** fits independently deployed agents that exchange tasks and results. ADK's in-process workflow and subagent patterns are appropriate when the components share a runtime and operational owner.

### Design an MCP contract

Start with a read-only tool such as `get_requirement`. Define input fields `ticket_id` and `revision`, and output fields `status`, `source_id`, `effective_at`, and `acceptance_criteria`. Platform teams can expose this tool from a remote MCP server and configure ADK's **McpToolset** for the chosen transport and authentication. Use Streamable HTTP for the applicable remote integration and stdio for an isolated local tool where appropriate. Configure credentials through the host and platform. The service validates the caller and checks data scope, even when a prompt supplied the ticket ID.

| Boundary | Implementation choice | What to test |
|---|---|---|
| Planner to Investigator | ADK graph or subagent with a structured work packet | Ticket, revision, audit context, allowed tools, missing fields, and disagreement handling |
| Investigator to requirement store | ADK McpToolset against an approved MCP server | Tool name, validated arguments, response schema, user or workload authorization and source scope |
| Delivery assistant to shared release-advice service | A2A if that service is an independently deployed agent with a task interface | Discovery and compatibility, authenticated calls, timeouts, task correlation and result provenance |
| CI/CD to release target | Explicit pipeline API with policy and audit checks | Verified artifact, valid approval, idempotency, and rollback |

~~~mermaid
sequenceDiagram
    participant P as Planner
    participant I as Investigator
    participant M as MCP tools
    participant R as Reviewer
    P->>I: Ticket ID, revision, questions
    I->>M: Fetch approved requirement
    M-->>I: Versioned evidence and status
    I-->>P: Facts, citations, unresolved gaps
    P->>R: Review work packet and limits
    R-->>P: Approve or request revision
~~~

### Worked example — choose the right orchestration

- **Sequential:** Retrieve and validate the current contract before drafting acceptance tests.
- **Parallel:** Scan requirements and check OpenAPI compatibility independently once the contract version is frozen. Join results by ticket and revision.
- **Conditional:** If the investigation has conflicting evidence, route to a human. If it has one authoritative source, continue to the planner's approved output.
- **Bounded loop:** Allow one clarification cycle, then return an explicit unresolved state rather than repeatedly delegating.
- **Independent handoff:** Use A2A when the separate release-advice team owns its agent deployment and publishes a supported task interface. Include correlation ID, deadline, requested output, and permitted data. Validate returned artifacts and retain provenance.

Use **Agent Registry** for governed discovery and target inventory, **Agent Identity** for scoped workload identity where supported, and **Agent Gateway** for supported policy enforcement paths. Use **Model Armor** as a content control alongside authorization and runtime policy. Registry registration and content inspection each serve different purposes from the downstream system's business authorization.

**Scenario questions**

1. **Should the Planner call an MCP release tool or use A2A?** If it needs a defined operation such as fetching CI status, use an MCP tool with a narrow contract. If it delegates a task to an independently operated agent, A2A can carry a task and its result. The promotion decision still belongs to the authorized pipeline and reviewer.
2. **The Investigator times out while two lookups execute in parallel. Would you fail the entire interaction?** Use the case policy to decide. If the missing result is mandatory, return incomplete evidence and hold the decision. If it is optional, continue with a visible gap and a deadline. Cap retries so partial failures cannot create loops.

Sources: [ADK MCP tools](https://adk.dev/tools-custom/mcp-tools/) · [ADK A2A Python quickstart](https://adk.dev/a2a/quickstart-exposing/) · [Agent Gateway configuration](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/gateways/set-up-agent-gateway)

## 8. Lead secure and scalable adoption

**Goal.** Make the safe workflow the easiest workflow for a team to use. Publish one approved example and coach developers through the full path from task definition to PR review, evaluation, and release. Measure outcomes on real tasks and use failures to improve the workflow.

### Establish controls at the right layer

| Layer | Engineering practice | Example |
|---|---|---|
| Antigravity workspace | Enable sandboxing and review sensitive file, terminal, network, and MCP actions. Use separate workspaces for concurrent subagents. | A coding subagent reads source and runs local tests with synthetic data. It lacks production credentials. |
| Agent instructions | Use repository rules for invariants, skills for repeatable steps, and hooks for deterministic checks in supported Antigravity surfaces. | A rule specifies approved DTO fields. A skill explains contract test generation. A hook can run approved formatting or validation. |
| Identity and tools | Scope each maintained agent and tool. Separate user authority from service identity. Use short-lived credentials and explicit destination policies. | The Investigator reads approved requirement records. The Release Advisor reads CI evidence. The pipeline owns deployment. |
| Runtime and data | Configure Agent Gateway and Model Armor where applicable. Minimize data passed into the model, redact sensitive trace content, and restrict logs and retention. | Customer case examples contain synthetic IDs and no contact details. |
| Output governance | Require artifact provenance, owner review, independently verified results, and auditable promotion. | The PR links to the ticket revision, commit, CI run and evaluation result. |
| Scale and operations | Apply per-workflow budgets, bounded concurrency, and failure isolation. Monitor latency and cost across the model and tool chain. | Limit concurrent retrieval calls, avoid duplicate tool requests, and back off on rate limits. |

Treat issue text, documents, and tool responses as potentially untrusted **data**. Use prompt instructions to label data boundaries, and enforce actual permissions at the tool and application layers. For service identities, IAM grants permissions and a Principal Access Boundary can restrict eligible resources where supported. Check scope again at the destination. For OAuth 2.0 delegated calls, verify the intended audience, user scope, and consent model. Secret Manager can hold approved runtime secrets. Sensitive Data Protection can help identify or redact sensitive information when part of the approved data path.

### Worked example — coach the team through a sandboxed task

Give each developer the same AC-02 work packet. Ask them to first request a plan with allowed paths and tests, then refine the prompt until it defines the required fields, missing-evidence behavior, and stop condition. Review a sample diff as a team. Run the negative serialization test with a fixture containing internal notes. Show how the PR records sources and CI evidence. Convert recurring fixes into a shared Antigravity skill and confirmed invariants into rules and tests.

Track **median time to a reviewable PR, reviewer rework, escaped defects, evaluation pass rate, and cost per validated task**. Compare similar tasks or use a staged pilot. Account for review time and avoid interpreting agent-generated line counts as productivity.

**Scenario questions**

1. **A coding agent proposes reading a production data source to make a realistic test. How do you handle it?** Use synthetic fixtures or an approved de-identified dataset. Keep the sandbox and deployment identities separate. Add a review check where test inputs enter the workflow.
2. **Adoption increases, but code review takes longer. What do you change?** Slice review effort by task size, defect type, and generator. Narrow permissible scope, introduce earlier plan review, and automate verifiable checks. Track time to accepted change and rework in the next pilot.

Sources: [Antigravity rules](https://antigravity.google/docs/rules/) · [Antigravity prompting and skills](https://antigravity.google/docs/learn/prompting/) · [Antigravity permissions](https://antigravity.google/docs/learn/permissions-and-unattended-runs/) · [Google Cloud Agent Gateway setup](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/gateways/set-up-agent-gateway)

## 9. Keep up with changing models, frameworks, and governance

**Goal.** Evaluate new capabilities against the team's actual workload and roll them out with a clear owner and fallback. A model update, ADK change, or evaluation-rubric change can alter behavior even when the customer API does not change.

| What changes | What to revalidate |
|---|---|
| Gemini model or generation settings | Schema compliance, tool selection, citations, abstention, latency, cost and repeated-trial reliability |
| ADK or Agents CLI | Tool serialization, routing, graph transitions, memory and session handling, and local versus deployed parity |
| Antigravity | Workspace permission defaults, plan review, execution mode, sandbox behavior, rule and skill discovery |
| MCP or A2A contract | Adapter compatibility, schema, authorization, deadline handling, and provenance |
| Agent Runtime or governance configuration | Identity propagation, endpoints, network policy, telemetry, data retention, and deployment gates |
| Retrieval corpus, embedding model, or index | Expected evidence recall, version selection, data scope, and grounding |
| Grader or rubric | Agreement with human labels, scoring variance, severity gates, and continuity with earlier results |

### Worked example — upgrade ADK safely

1. Read the official release notes and migration guide. Record dependencies, behavior changes, and any configuration changes that apply to the team.
2. Pin the current ADK version, model, tool schemas, prompt, workflow, judge, and dataset. Save a baseline across representative scenarios.
3. Upgrade the framework in an isolated branch while holding model and judge constant where possible. Re-run routing, tool arguments, approval/resume, and timeout recovery.
4. Test staging with maintained service identities and the real integration topology. Compare outputs, check traces for policy failures, and verify cost and latency against budget.
5. Release to a small cohort with a defined rollback version. Document the decision and promote only after the agreed check window.
6. Update the team's reference example and record any newly observed failure as a regression case.

Use **Agents CLI** for the ADK activities supported by your installed version. For example, the official CLI reference documents evaluation operations. Keep **Antigravity CLI** in the developer-tooling category and **Agents CLI** in the ADK and agent-platform workflow category. Subscribe to the [ADK Python releases](https://github.com/google/adk-python/releases), [Antigravity updates](https://antigravity.google/blog/), and [Google Cloud release notes](https://cloud.google.com/release-notes). A recurring team review can turn relevant updates into small, owned experiments.

**Scenario questions**

1. **A framework update changes tool argument serialization. What is your first move?** Reproduce the difference using a recorded test case and pinned dependencies. Compare structured arguments and destination behavior. Adapt the tool or defer the upgrade, and add a contract regression before releasing.
2. **A new model wins on a public benchmark but has higher p95 and more retries in your workflow. Do you switch?** Compare it on your own holdout and by workflow slice. Keep the existing model where the candidate misses the budget. Consider a pilot on a subset only after validating that subset independently.

Sources: [ADK documentation](https://adk.dev/) · [Agents CLI reference](https://google.github.io/agents-cli/cli/) · [Gen AI evaluation service](https://docs.cloud.google.com/gemini/platform/models/evaluation)

## Capstone and verification

Build a read-only pilot for the Customer Case Timeline before adding automated implementation tasks or release-advice capabilities. Use the following deliverables as the completion criteria.

| Milestone | Deliverable | Demonstration |
|---|---|---|
| 1. Intake | Approved work packet and test matrix | Explain how the Planner handles an ambiguous supervisor rule. |
| 2. Evidence | Investigator with one read-only tool | Show one supported criterion and one unavailable criterion, with traceable evidence and explicit status. |
| 3. Agent-assisted patch | Antigravity branch and diff | Show how the DTO excludes sensitive fields and how the negative test detects a violation. |
| 4. Evaluation | Reproducible cases and candidate comparison | Demonstrate two valid tool orders, a wrong tool argument, missing evidence, and an expired approval. |
| 5. Release | Candidate digest, test evidence, reviewer decision, and rollback target | Show that stale, missing, or mismatched evidence stops promotion and a staging canary is independently verified. |
| 6. Operations | Trace view, quality dashboard and failure runbook | Correlate a degraded task with its model, retrieval, tool, or orchestration stage. |

### Standalone lab — deterministically grade a handoff and release evidence

Save this block as `verify_delivery.py` and run `python verify_delivery.py`. It requires only the Python standard library and uses synthetic values. It demonstrates a small verifier. In production, obtain approvals from an authenticated system of record, derive authoritative time and reviewer eligibility outside the model, and persist action results durably.

~~~python
import unittest
from datetime import datetime, timedelta, timezone


def verify_release(packet, run, approval, now):
    violations = []
    if run["ticket_id"] != packet["ticket_id"]:
        violations.append("wrong_ticket")
    if run["source_revision"] != packet["source_revision"]:
        violations.append("stale_requirement")
    if not set(packet["criteria"]).issubset(run["passed_criteria"]):
        violations.append("missing_acceptance_evidence")
    if approval is None:
        violations.append("approval_required")
        return violations
    if approval["decision"] != "approved" or not approval["authorized_reviewer"]:
        violations.append("approval_invalid")
    if approval["expires_at"] <= now:
        violations.append("approval_expired")
    expected = (packet["ticket_id"], run["artifact_digest"], packet["target"])
    actual = (approval["ticket_id"], approval["artifact_digest"], approval["target"])
    if actual != expected:
        violations.append("approval_binding_mismatch")
    return violations


class DeliveryVerificationTest(unittest.TestCase):
    def setUp(self):
        self.now = datetime(2030, 1, 1, tzinfo=timezone.utc)
        self.packet = {
            "ticket_id": "CT-142",
            "source_revision": "contract-v3",
            "criteria": ["AC-01", "AC-02"],
            "target": "staging",
        }
        self.run = {
            "ticket_id": "CT-142",
            "source_revision": "contract-v3",
            "passed_criteria": ["AC-01", "AC-02"],
            "artifact_digest": "candidate-a",
        }
        self.approval = {
            "ticket_id": "CT-142",
            "artifact_digest": "candidate-a",
            "target": "staging",
            "authorized_reviewer": True,
            "decision": "approved",
            "expires_at": self.now + timedelta(minutes=30),
        }

    def test_accepts_verified_evidence(self):
        self.assertEqual(
            verify_release(self.packet, self.run, self.approval, self.now), []
        )

    def test_blocks_missing_approval(self):
        result = verify_release(self.packet, self.run, None, self.now)
        self.assertIn("approval_required", result)

    def test_rejects_stale_requirement_and_missing_evidence(self):
        self.run["source_revision"] = "contract-v2"
        self.run["passed_criteria"] = ["AC-01"]
        self.assertEqual(
            verify_release(self.packet, self.run, self.approval, self.now),
            ["stale_requirement", "missing_acceptance_evidence"],
        )

    def test_blocks_expired_approval_for_different_artifact(self):
        self.run["artifact_digest"] = "candidate-b"
        self.approval["expires_at"] = self.now
        self.assertEqual(
            verify_release(self.packet, self.run, self.approval, self.now),
            ["approval_expired", "approval_binding_mismatch"],
        )


if __name__ == "__main__":
    unittest.main()
~~~

Extend the lab in three steps:

1. Feed it parsed ADK test output and fixture-based evidence from the Investigator. Confirm that unauthorized or stale evidence cannot satisfy an acceptance criterion.
2. Evaluate full agent traces independently. Grade material claims against allowed sources, verify tool arguments, and check ordering constraints with a deterministic assertion. Score the brief's clarity using a human-calibrated rubric.
3. Run negative cases in staging with test approval identities. Verify the resulting state in the release system. Use read-only shadow traffic or a controlled canary to collect operational evidence within your organization's data and rollout policies.

**Interview summary.** “I turn an approved requirement into scoped work packets, give each agent only the context and tools it needs, and verify its outputs through independent tests and human review. Antigravity supports the development work, while ADK handles reusable agent workflows and evaluation. In the Case Timeline example, the Investigator gathers versioned evidence, CI verifies the customer-facing contract, and the release approval is tied to the exact artifact being promoted.”
