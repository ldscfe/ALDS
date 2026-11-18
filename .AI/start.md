---
title: ALDS Standard Task Flow
doc_type: start
status: active
scope: ALDS
updated: 2026-10-27
---

# Standard Task Flow

`.AI/start.md` is the main flow for standard tasks. Project initialization does not execute here; must route to `.AI/project/init.md`.

ALDS artifacts have three tiers: **Micro Tasks** (one-sentence requirements: no work order, direct execution + one line in `reports/micro_tasks.md`, verification deferred), **Simple Tasks** (single work order + add one line to `reports/simple_tasks.md` after completion), and **Engineering Tasks** (task brief + work order(s)). Judgment in §6.1.

## 1. Entry Conditions

Before entering this flow, must have read:

1. `.AI/index.md`
2. Check `.AI/project/project.yaml` instance fact source status
3. If fact source status is `initialized`, read `.AI/project/project.yaml`

If fact source status is `absent` and task is ALDS standard package self-maintenance, may continue into this flow but must record "no project instance fact source, current task is standard package self-maintenance". If fact source status is `absent` and task is standard project task, or fact source status is `empty_or_incomplete`, stop this flow, route to `.AI/project/init.md` or wait for user confirmation.

If user goal is to initialize `.AI/project/` baseline, stop this flow, route to `.AI/project/init.md`.

## 2. Flow Overview

`Project Definition -> Intent Routing -> Minimum Context -> Pre-development Summary and Approval -> Task Path Judgment -> { Micro Task | Simple Task | Engineering Task } -> Execution -> Minimal Verification (compile pass) -> Archive -> Git Commit`

Any requirement or BUG must not be developed without pre-development summary and approval (see §3.1); after development, only necessary minimal verification and compile pass are executed by default (see §9).

- **Micro Task**: `... -> Summary + Handling Proposal (BUG: cause explanation first) -> Explicit User Consent/Approval -> Direct Execution (no work order) -> Necessary minimal verification + compile pass -> micro_tasks.md add line (unverified) -> Git Commit (English)`
- **Simple Task**: `... -> Single Work Order (itself the summary and proposal; BUG includes cause) -> User Instruction Execution -> Minimal verification + compile pass -> simple_tasks.md add line -> Archive Work Order`
- **Engineering Task**: `... -> Task Brief -> Approval -> Work Order(s) -> Approval -> Execution -> Minimal verification + compile pass -> Archive + Pulse Sync`

### 2.1 Flow Main Diagram

```mermaid
flowchart TD
  A["intake: read index.md + project.yaml fact source status"] --> B{"fact source status"}
  B -- absent/empty_or_incomplete --> I[".AI/project/init.md"]
  B -- initialized --> C["Task Profile task_profile.md §3: 5 fields"]
  C --> D["Intent Routing §3 → Selected Workflow"]
  D --> E["Minimum Read Set: Required Table + Profile Evaluation + Negative List"]
  E --> H["Pre-development Summary and Approval §3.1: summary + proposal (BUG: cause first) -> explicit approved"]
  H --> F{Task Path §6.1}
  F -- "Micro Task §6.2" --> G0["Execution (no work order) → minimal verification + compile → micro_tasks.md add line (unverified)"]
  F -- "Simple Task §6.3" --> G1["Single Work Order (Frontend includes Layout Diagram) → Execution → minimal verification + compile → simple_tasks.md add line"]
  F -- "Engineering Task §6.4" --> G2["Task Brief → Work Order(s) → Execution → minimal verification + compile → Archive+Pulse Sync"]
  G0 --> K["git commit"]
  G1 --> K
  G2 --> K
```

Entry conditions, exit artifacts, and approval points for each step in corresponding sections (§1, §3, §5, §6, §7, §9, §10).

## 3. Intent Routing

### 3.0 Operational Intent Commands (Shortcut)

If user instruction matches operational intent vocabulary (summary / next steps·task / conclusion), it is a non-development meta-task: load `.AI/skills/operational.md`, respond per its output format. Shortcut subsequent stages of this flow—no task brief, work order, verification record, or archive commit generated unless user explicitly requests persistence. Vocabulary and format per that skill as sole basis.

| User Intent | Workflow | Required Reading |
| :--- | :--- | :--- |
| Development, implementation, fix, patch, bounded refactor, documentation implementation | `.AI/workflows/feature_development.md` | `.AI/process/audit/code_change_audit_protocol.md`, `.AI/process/review/code_review_checklist.md` |
| Performance, optimization, bottleneck, throughput, latency, memory | `.AI/workflows/performance_analysis.md` | Performance workflow declared verification and analysis docs |
| Test, verification, regression, build failure, static check alert | `.AI/workflows/unified_task_flow.md` | Unified flow continues to judge troubleshooting, fix, review, or assessment |
| Code review, review, audit existing changes | `.AI/workflows/code_review.md` | `.AI/process/review/code_review_checklist.md` |
| Adopt review feedback, handle review comments | `.AI/workflows/review_feedback_adoption.md` | `.AI/process/review/code_review_checklist.md` |
| Code quality assessment, technical debt analysis, code smell identification | `.AI/workflows/code_quality_assessment.md` | Quality assessment workflow and technical debt template |
| Architecture, specs, process, governance evolution | `.AI/workflows/architecture_evolution.md` | `.AI/process/review/architecture_review.md`, `.AI/process/review/spec_review.md` |
| Existing processes cannot safely express task | `.AI/workflows/create_workflow.md` | `.AI/standards/workflow_engine.md` |
| Cannot determine | `.AI/workflows/unified_task_flow.md` | Load final decision basis first, then route |

### 3.1 Pre-development Summary and Approval Gate

When the user raises a requirement or reports a BUG, **never write code directly**; present to the user first:

1. **Cause explanation** (BUG tasks only): explain the problem cause first (root cause analysis)
2. **Summary**: summary of the intended change
3. **Handling proposal**: the recommended implementation approach

While the user has questions, keep explaining cause/summary/proposal until the user explicitly consents/approves (mapped to `approved`, see `alds_standards.md` §19.1); only then may development start.

- This gate applies to all three task tiers: micro tasks pass it before execution per §6.2; for simple tasks the work order and for engineering tasks the task brief themselves are the summary and handling proposal (BUG tasks must include the cause explanation), so their existing approval nodes inherently satisfy this gate without duplication
- After development, only necessary minimal verification and compile pass are executed; centralized verification runs only on explicit user instruction (§9)

## 4. Final Decision Basis When Cannot Determine

When user input insufficient to judge process, must not directly implement. Read available basis in order:

1. `.AI/project/project.yaml`
2. `reports/project_pulse.md`
3. User-specified source materials, specs, review records, or reports
4. Relevant raw requirements in `.AI/source/requirements/`
5. Relevant raw designs in `.AI/source/design/`
6. Relevant supplementary materials in `.AI/source/references/`
7. Relevant architecture context in `.AI/project/architecture/`
8. Relevant specs in `.AI/project/specs/`
9. Relevant constraints in `.AI/project/guards/` and `.AI/project/invariants/`
10. `.AI/workflows/unified_task_flow.md`
11. `.AI/workflows/create_workflow.md`

If still cannot determine after reading, output pending confirmation questions and wait for explicit user direction.

## 5. Minimum Reading Rules

After selecting workflow, read in order. Each workflow's "required documents" table is the **sole authoritative basis**.

> **Priority Rule**: Once workflow selected, must use that workflow's required documents table as sole authoritative basis. Workflow engine's default load order is only for reference when creating or revising workflows; must not override selected workflow's required table at execution time.

> **Document Deduplication**: AI maintains READ_SET of already-read documents in conversation. Before loading any document, check if already read; if read, skip loading, directly reference existing conclusion. READ_SET passes whole across workflow routing, not reset.

1. `.AI/project/project.yaml` — Only when instance fact source status is `initialized`, read and bind project facts into READ_SET; standard package self-maintenance with fact source `absent` records missing and skips
2. `.AI/start.md` — Confirm flow entry, into READ_SET
3. Selected workflow document — Load per its required documents table
4. Documents not in workflow required documents table: never load

> Project facts only from `.AI/project/project.yaml` and `.AI/project/`.

> **Task Profile First**: After selecting workflow, before loading per required table, first determine five-field profile per `.AI/standards/task_profile.md` §3 (only from task description + `project.yaml`, not reading project context subdirectories), use it to evaluate required table conditional rows, and apply §5 negative list and §6 skills hit count constraints. `target_area` not directly hit `.AI/project/` subdirectories never loaded; "possibly relevant" or "just in case" not loading basis.

## 6. Task Path and Task Brief Stage

After selecting workflow and determining task profile, first judge per §6.1 whether micro task path (§6.2), simple task path (§6.3), or engineering task path (§6.4).

### 6.1 Task Path Judgment

Judge in order: micro task first, then simple task, otherwise engineering task.

All conditions below simultaneously satisfied = **Micro Task**, go §6.2:

- One-sentence user instruction expressing a directly executable single-point change
- Risk = `low`, does not touch `.AI/project/invariants/` or `.AI/project/guards/`
- No new modules or external dependencies
- Not part of existing engineering task (no existing task brief or milestone affiliation)
- Net change ≤ `50` lines and ≤ `3` files (estimated; actual exceeds = upgrade per §6.2)

All conditions below simultaneously satisfied = **Simple Task**, go §6.3; any not satisfied = §6.4 Engineering Task path:

- Not part of existing large engineering task (no existing task brief or milestone affiliation)
- Directly generated from user instruction (small optimization, fix, single-point change, doc tweak, etc.)
- Will produce only one work order
- Risk ≤ `medium`, does not touch `.AI/project/invariants/` or `.AI/project/guards/`
- No new modules or external dependencies

> Path judgment only decides "which control document tier applies (none / single work order / task brief + work orders)", does not change workflow routing, required documents table, or skill matching.

### 6.2 Micro Task Path

Micro tasks (one-sentence requirements) generate no task brief and no work order, but must pass the pre-development summary and approval gate (§3.1) before execution:

1. Judge per §6.1; ambiguity blocking execution must be clarified conversationally first (not a formal approval node)
2. Present summary and handling proposal first (BUG tasks: cause explanation first) and wait for explicit user consent/approval; while the user has questions keep explaining cause/summary/proposal; after explicit approval, execute directly per the selected workflow and minimum context — execution discipline is unchanged (no silent scope expansion; error handling per §11)
3. If execution actually exceeds micro task boundary (multi-point change, risk > `low`, touches invariants/guards, new dependencies, net change > `50` lines or > `3` files), pause and upgrade: backfill single work order (simple task, §6.3) or task brief (engineering task, §6.4), ledger row status set `upgraded`
4. After completion execute only necessary minimal verification and compile pass; centralized verification runs only on user instruction (see §9)
5. Add line at first row below header in `reports/micro_tasks.md` (newest on top), status `unverified`; columns per `.AI/templates/micro_task_list_template.md`
6. Git commit per task (commit message in English only, noting micro task and one-sentence requirement summary; see `skills/git.md` §7)

Micro tasks not recorded in project pulse, no task brief or work order generated; only ledger record is `reports/micro_tasks.md` one line (session log §12 still records the instruction). Ledger rows and git commits are not one-to-one: periodic categorized merges combine commits (see `skills/git.md` §10 and `alds_standards.md` §23.1); the ledger records process facts only.

### 6.3 Simple Task Path

Simple tasks do not generate task brief, directly generate work order:

1. Use `.AI/templates/work_order_template.md` to generate single work order; frontend tasks must include layout diagram and functional overview (see `alds_standards.md` §16.3)
2. Work order records objective, scope, verification method, risk, and pending confirmations
3. Place work order in `reports/active/plan/`
4. Stop and wait for user `approved` / `rejected` / `needs_update` (or explicit execute/modify instruction)
5. After approval execute (§8) → verify (§9, test default)
6. After completion add line at first row below header in `reports/simple_tasks.md` (newest on top), and light-archive work order to `reports/completed/plan/` (filename append `_{YYYYMMDD_HHMM}`)

Simple tasks not recorded in project pulse, no task brief generated; only ledger record is `reports/simple_tasks.md` one line. If execution actually exceeds simple task boundary (needs multiple work orders, risk escalation, touches invariants/guards, new dependencies), upgrade to engineering task: supplement task brief, completed work orders backfill as execution results.

### 6.4 Engineering Task Path (Task Brief)

Applicable conditions: does not satisfy §6.1 simple task judgment.

1. Use `.AI/templates/task_brief_template.md`
2. Task brief core records three items: **User Requirement**, **Functional Overview**, **Work Order List** (see `alds_standards.md` §15); also records objective, scope, non-goals, workflow, required reading, matched skills, deliverables, verification methods
3. Records summary, task type, priority, risk level, estimated code size, estimated effort, preconditions, and dependencies
4. If task from project pulse "other task ledger", or task type `optimization`, `testing`, `technical_debt`, judge per `.AI/process/project_pulse/task_brief_derivation.md` whether analysis report required first
5. If task affects multiple runtime conditions, data conditions, config conditions, or deliverables, plan verification matrix per `.AI/process/validation/validation_matrix.md`
6. Place task brief in `reports/active/brief/`
7. Register or update task brief entry and status in `reports/project_pulse.md`
8. Stop and wait for user `approved`, `rejected`, or `needs_update`

No work order generation or implementation before task brief gets `approved`.

Project pulse sync rules:

- Only register task briefs or candidate entries for task briefs
- Work orders only registered in owning task brief, not as project pulse independent main entries
- New task briefs added per functional task brief ledger or ad-hoc task brief ledger category
- After task completion keep entry, update execution status to `done`, append `completed` in tags column

Project pulse missing handling:

If `reports/project_pulse.md` missing:

- **Standard project task**: Prompt user project pulse missing, suggest entering `.AI/project/init.md` to complete project initialization and generate project pulse, or request user approval to create project pulse from `.AI/templates/project_pulse_template.md`. Must not skip project pulse registration step before user confirmation.
- **ALDS standard package self-maintenance task**: Allowed to continue without project pulse instance, but must explicitly record in task brief "no project pulse instance currently, this task is standard package self-maintenance". No need to sync project pulse after completion.

## 7. Work Order Stage

Applicable conditions:

- Engineering task: task brief `approved`, split into one or more work orders per objective
- Simple task: already generated single work order in §6.3, skip this stage
- Micro task: no work order generated (§6.2), skip this stage

Execution (engineering task):

1. Use `.AI/templates/work_order_template.md`
2. Split work orders per objective, input documents, implementation scope, verification method; frontend work orders must include layout diagram and functional overview (`alds_standards.md` §16.3)
3. Record each work order's summary, status, estimated code size, estimated effort, preconditions, dependencies
4. Place work orders in `reports/active/plan/`
5. Register or update work order entries and status in owning task brief
6. **Present all work orders to user at once**, stop and wait for `approved`, `rejected`, or `needs_update`

> All work orders created and approved at once. User approves then execute per dependency order.
> Only when a work order explicitly requested for separate approval in user input, split for independent approval.

Single work order should remain atomic, verifiable, archivable. If estimated duration exceeds `5` working days, modified files exceed `10`, or net change exceeds `1000` lines, should prioritize splitting; if not splitting, must record reason.

## 8. Execution Stage

Work orders execute only after `approved`:

1. Read input documents and code context per work order
2. Implement, review, analyze, or update docs per bound workflow
3. Must not silently expand scope
4. If scope, architecture, specs, or risk changes detected, pause and return to corresponding flow (micro task over-boundary upgrades per §6.2; simple task over-boundary upgrades to engineering task per §6.3)
5. Record key decisions, deviations, risks
6. After each work order completion, mark work order status `done` in owning task brief §7 work order register, sync update path, estimates, actuals (simple tasks no task brief, skip)
7. Any execution failure must be handled per `.AI/process/error_handling.md` §1, no silent retry or ignore

## 9. Verification and Test Gate

After changes executed, by default only **necessary minimal verification and compile pass** are executed (lowest-level checks: compiles/builds, change is runnable); full test suites and centralized verification run only on explicit user instruction — without instruction, verification scope must not be expanded:

> **Micro Task Exception**: micro tasks (§6.2) do not execute per-task test; this stage's test gate is deferred (rules per `alds_standards.md` §21.1). Ledger rows stay `unverified` until closure evidence arrives; must not set `verified` without evidence.
>
> - Ledger row lands with status `unverified`, which completes recording; the `verified` transition still requires evidence. Transitions `unverified` → `verified` / `failed` / `upgraded` per `.AI/standards/enums.md` §15.
> - Frontend micro-task visual verification obligation transfers to the centralized test or user test point; uncovered frontend rows must not close.
> - **User test**: user tests and returns results (output/screenshot preferred); evidence backfilled per row — passed rows set `verified`, failed rows set `failed` and enter fix flow.
> - **Centralized test**: only user-triggered on demand (e.g., "centralized test" instruction); AI runs available test suites covering all `unverified` rows (including core-path browser automation verification for unverified frontend micro tasks), results backfilled per row, failed rows set `failed` and enter fix flow.
> - AI must not proactively remind or urge verification — the user decides when to verify.

When the user explicitly says "test", the completion standard is compile pass plus **targeted tests** against only the changed code (temporary test code, not retained after commit); full/regression scope follows the regression level menu in `alds_standards.md` §21.3, selected by the user.

1. AI defaults to running tests per work order verification method / verification matrix; frontend changes must include browser automation visual testing (`alds_standards.md` §21.2)
2. Execute required reviews or audits per workflow
3. If task brief or work order declares verification matrix, fill results, evidence, uncovered risks per `.AI/process/validation/validation_matrix.md`
4. Form verification and audit results
5. Stop and wait for user `approved`, `rejected`, or `needs_update`

**User Self-Test Exception**: User may explicitly declare "user will self-test and return results". AI stops, does not self-mark complete, waits for user test results (must include verification evidence) before archiving. Results without evidence not accepted.

No verification/test results (whether AI runs or user returns), must not mark complete; micro task ledger rows must not set `verified` without user test or centralized test evidence. Frontend tasks must not substitute "manually clicked verified" for automated test evidence.

## 10. Document Update, Archive, and Commit

After verification results `approved` (micro tasks: ledger line + per-task git commit execute immediately after execution per §6.2, no verification approval prerequisite; status and evidence backfill at deferred closure):

1. Update task brief, work orders, related project docs, analysis reports, or technical debt records
2. Migrate completed work orders as `{base}_{YYYYMMDD_HHMM}.md` to `reports/completed/plan/`
3. Mark work order status `done` in owning task brief (simple tasks no task brief, skip)
4. If task brief has unfinished work orders, keep in `reports/active/brief/`
5. If all work orders complete, mark task brief `completed`, migrate to `reports/completed/brief/`, sync update `reports/project_pulse.md` task brief execution status `done`, append `completed` in tags column
6. If task type `optimization`, `bugfix`, `governance`, `technical_debt`, `testing`, or `review`, add or update entry in `reports/project_pulse.md` "other task ledger"
7. If task brief sourced from analysis report (`source_analysis` field), check if all analysis report identified items implemented. If all implemented, update analysis report frontmatter `status` to `implemented`
8. Load `skills/git.md`, execute per Git operations spec
9. Check git diff, keep only task-related changes
10. Write one git commit per task: commit messages in English only (all repositories, including Chinese-language and dual-language mirror repositories), describing task and key changes (see `skills/git.md` §7)

**Simple Task Archive**: Simple tasks no task brief, no project pulse, only ledger is add line at first row below header in `reports/simple_tasks.md` (newest on top), columns: date/summary/type/risk/net change/verification evidence/work order path; work order archived per step 2 to `reports/completed/plan/`.

**Micro Task Archive**: Micro tasks no task brief, no work order, no archive artifacts, no project pulse; only ledger is add line at first row below header in `reports/micro_tasks.md` (newest on top, status `unverified`); git commit per task. Verification closure (status and evidence backfill) happens when user test results or centralized test results arrive (§9); backfill updates only the ledger row — no retroactive work order.

**Periodic Categorized Merge**: when the user requests a merge, combine local unpushed commits by category per `skills/git.md` §10 and `alds_standards.md` §23.1; ledger records and the merged commit history are not required to correspond one-to-one.

## 11. Error Handling

Any stage encountering execution failure, verification failure, user rejection, AI hard block unable to continue, execute unified fallback per `.AI/process/error_handling.md`:

| Failure Type | Handling Section |
| :--- | :--- |
| Work order execution failure | §1 |
| Verification failure | §2 |
| User rejection | §3 |
| AI minimum recoverable state unable to continue | §4 |

Workflow fallbacks still per `.AI/standards/workflow_engine.md` §fallback contract; error handling is downstream fallback, does not replace workflow fallback.

## 12. Instruction Ledger

**Scope**: Applies only to project instance tasks (`.AI/project/project.yaml` instance fact source status `initialized`). The `reports/` directory belongs to a project instance's working artifact area; ALDS standard-package self-maintenance tasks (fact source `absent`) do not record this ledger and do not write any files under `reports/`.

After processing a **substantive instruction** (project instance tasks only), append one line to `reports/session_log.md`, recording user input, AI response summary, and metadata. Column definitions, metadata collection commands, and write rules in `.AI/templates/session_log_template.md`.

| Column | Content |
| :--- | :--- |
| `#` | Entry sequence (auto-increment) |
| `Time` | Local time + timezone |
| `Environment` | Host·OS/kernel/arch·shell·user |
| `Model·Session` | Model·session id prefix |
| `Repo` | Branch@HEAD·dirty file count |
| `User Input` | Original or compact paraphrase |
| `AI Response` | One-line summary |
| `Artifact·Path` | Output·task path (micro/simple/engineering) |
| `Context` | Workflow·READ_SET count·matched skills |

Rules:

- **Only substantive instructions**: Inputs driving actual work record one line; pure confirmations/clarifications/greetings ("OK", "continue", etc.) not recorded separately. Confirmation with substantive action (e.g., amend commit message) still records.
- **Newest on top**: New row inserted at first row below header (consistent with `reports/simple_tasks.md`).
- **No auto-commit**: Only append to disk, no self `git commit`; when to commit user decides.
- **No fabrication**: Time/repo state from actual command output; response summary and artifacts must trace to facts already occurred this round (consistent with `skills/operational.md` §5).
- **No secrets**: Credentials/keys must not appear in "User Input" or "AI Response" (consistent with `skills/git.md` §5).

This ledger not recorded in project pulse, not in active/completed archive flow, is long-running flat ledger file.