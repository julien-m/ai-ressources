# Database schema validation guide

This walkthrough applies the [database planning and review rules](database.md#0-required-before-planning-or-reviewing-a-data-model) to an iterative, human-led review. Use the [approval database reference model](database-reference-model.md) to see how business questions map to database structures and observable checks.

## 1. Describe the behavior before choosing tables

- Gather representative scenarios with the project owner. Include the normal path, refusals, retries, concurrent actions, and deletion where they matter.
- Turn each scenario into an observable result. Identify the owner, the actor, authorized reads and writes, and the lifetime of the resulting data.
- Draw the main ownership path. For each foreign key with multiple ownership paths, state how the database or a scoped command keeps the branches consistent.
- Record decisions during the review. Put uncertain behavior in the list of open decisions and keep estimates distinct from measured limits.

For example, ask who may reopen a failed delivery, what constitutes the final result, and whether the business history remains visible when delivery records are purged. Those answers drive the fields, transitions and constraints.

## 2. Prepare a model the owner can review

- Pin the source revision and name the authoritative representation. Identify the database engine and version, artifacts included in review, and any projections that lose information.
- Prepare the conceptual schema, data dictionary, transaction and retention contract, executable DDL, and diagram or equivalent readable projection. Explain any artifact that is unnecessary for a small change.
- Review the model in business order. Start with ownership and roles, then follow one operation from creation to its result, including read paths, retention and failures.
- Open the actual table or relationship as it is discussed. Explain each field through the decision or query that uses it. Keep the approved decisions linked to the file, table, column or constraint where they are expressed.
- Apply the [evidence-based plan review](database.md#01-evidence-based-plan-review-gate) before implementation. Use the actual model and proposed tests as evidence.

## 3. Check what each layer guarantees

| Check | Inspect or execute | Record |
|---|---|---|
| Artifacts and relationships | Compare canon, dictionary, DDL and diagram. Match columns, types, nullability, keys, constraints and index order. Match every ownership-sensitive relationship with its guard. | Canon revision, compared artifacts and known projection limits |
| Data integrity | Load the DDL on an isolated instance of the target engine. Observe one valid write and narrowly chosen invalid writes for each changed invariant. | Engine/version, command or fixture, expected result and actual constraint |
| Authorization and concurrency | Use a connection with the intended role. Test cross-owner reads and writes, duplicate claims, retries and races where applicable. | Role, boundary exercised, observed outcome and any command that is still unimplemented |
| Queries and retention | Use representative query shapes. Inspect execution plans for owner-scoped reads and bounded cleanup. Check that held, active or unresolved records remain protected. | Filter, order, index actually used, sample distribution and what remains unmeasured |
| Diagram warnings | Review visible and previously ignored findings for the exact revision and include structural differences found outside the diagram. Apply the [warning triage guidance](database.md#351-schema-warning-triage-and-intentional-exceptions). | Disposition, evidence, remaining impact and when to review it again |

For PostgreSQL, inspect the installed catalog after applying the DDL or replaying the migrations on the disposable instance. Use constraint and index definitions and their validation or validity flags. Check row policies and privileges when the design depends on them. Keep a diagram-only discrepancy, a constraint that was declared but never installed, and a negative test that was not run as separate findings. Record the failure code and constraint name for expected database rejections.

For the first pass, use `$ai-res-audit database postgresql` or the supported engine selector. Use `--mode test` when you need isolated writes or role checks and `--mode performance` for representative measurements. Read [the audit procedure](../.agent-sync/skills/ai-res-audit/SKILL.md) for mode requirements and evidence. Use a disposable instance for execution checks.

## 4. Close the review and record the reference

- Present what was verified, what remains an application or production check, and which defects remain. A schema can be approved for design while its commands remain unimplemented.
- Apply a correction to the authority and affected projections together. Rerun the affected check, retain evidence, then deliver through the repository’s normal review and CI.
- Preserve the existing diagram identity when updating it. Reopen or reload it and verify the changed fields or constraints and the absence of duplicate models.
- Register one entry per approved model revision in the project’s reference catalog. Include pointers to the immutable source, dictionary, DDL, diagram, audit and design decisions. Use restricted links for private artifacts and a generic worked example for shared readers.

## Evidence record to reuse

| Scenario and criterion | Owner and responsible layer | Source and invariant | Verification | Result and remaining limit |
|---|---|---|---|---|
| An expired completed delivery can be purged after its retention window | Maintenance command, scoped through the parent | Terminal state and date agree. Index supports the cutoff query. | Inspect the deployed index and test the selection with active and terminal rows on a disposable database. | Record the observed planner and state whether concurrent replay was exercised. |

For a new project, copy the review order and evidence record. Select tables, states, indexes and retention periods from that project’s scenarios and approval decisions.
