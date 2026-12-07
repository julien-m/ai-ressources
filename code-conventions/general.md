---
extends: [internationalization]
---
# General Rules (All Languages)

> These rules apply to **every language**. Language-specific files add deltas on top of these.
## Data Model Planning and Review
- Before planning, designing, modifying or reviewing any data model, read [database conventions](database.md), including the required first-plan contract in §0. Apply this even when no ORM, SQL file or database convention is listed in the project's reading index.
- When exposing resource IDs in an API or user-facing link, read [the public identifier rules](database.md#51-public-identifiers) for portable encoding, stable links and object-level authorization.

## Code Planning and Evidence-Based Plan Review
- Before the first code design/implementation plan, read this file, [architecture](architecture.md), [testing](testing.md), [logging](logging.md) and the language/framework deltas and inheritance selected from the observed stack via [the code index](index.yaml). Apply this to existing projects, LiveSpec/APEX and missing/stale/design-only project indexes; no manifest refresh is required.
- Include a proportionate convention-to-plan mapping: requirement, affected module/API/type, exact planned decision/location, verification and justified exception or non-applicability. Reuse existing plan sections; do not create a parallel checklist or speculative infrastructure.
- Cover applicable documentation/comments, modular boundaries and substitution, types/variants/units, constants/configuration, validated construction, result/error contracts, ownership/lifetimes/cleanup, bounded work/cancellation, control flow/data structures and risk-based tests. Use the owning sections below and linked files rather than copying their rules. Performance proposals require a representative measurement plan; do not claim gains before measuring.
- Review actual decisions against the applicable rules, not a list of files read. Cite plan sections and module/contract evidence; distinguish planned checks from executed results. Missing runtime proof at planning time is a named verification step, never a claimed PASS. Missing decisions, contradictions or unreasoned exceptions block approval of the affected plan until resolved.
- Give reviewers the applicable convention content, this gate and the plan mapping, including delegated LiveSpec/APEX review. Keep the separate [data-model gate](database.md#01-evidence-based-plan-review-gate) when persistence is involved; this code gate does not replace it.

## Architecture & Code Rules
### 1. General Principles
- Explicit over implicit — always favor clarity
- Strong typing when the language supports it
- Minimal dependencies — prefer standard library
- All code must be formatted and linted automatically
### 2. Type Safety
- Use the type system to its fullest — avoid untyped containers (`any`, `object`, `void*`, `interface{}`)
- All public functions must have explicit input and output types
- Business objects must be explicitly typed
- Establish domain invariants at a validated creation boundary (named factory, pure constructor where appropriate, or language equivalent); publish only a valid object/result. Preserve invariants through controlled updates, rather than exposing partially initialized mutable bags. Keep dependency-wiring constructors assignment-only (§15); validation must not hide I/O or external side effects.
- Distinguish units and semantic roles when confusion would be dangerous (currency/amount, duration, distance, percentage, identifiers). Use domain types/validated records or equivalent contracts where useful; do not add a wrapper around every primitive without a real invariant.
- Keep values typed across inputs, domain operations and results: use named domain types, typed collections and closed enums/variants instead of loosely shaped objects, magic integers or string-based internal states. Static type inference is valid; it does not mean a value is untyped. In JavaScript, use checked JSDoc/contracts and runtime schemas where static guarantees are unavailable.
- Convert external strings/numbers into validated domain variants at the boundary; map back explicitly for protocols/storage. Do not assume every language represents enums as integers or persist implicit enum ordinals without a stable versioned contract.
- Validate external data at system boundaries
### 3. Project Structure
- Organize by domain/feature, not by technical layer (e.g. `src/user/`, `src/billing/` — not `src/models/`, `src/controllers/`)
- Avoid catch-all folders: `utils/`, `helpers/`, `misc/`, `common/`
- One primary concept per file
- Clear separation: entry points, business logic, data access, external integrations

#### Project initialization
- State the project role (application, service, library), runtime, framework and deployment targets in the brief/README before choosing a starter. Prefer the selected language/toolchain/framework's official generator or IDE template for new projects; do not hand-recreate the skeleton when that creator exists.
- Distinguish package/module initialization from web/mobile scaffolding and from build/run commands. If the selected stack only initializes metadata, add the minimal documented source structure; do not invent a missing generator or silently select a third-party framework.
- Replace command placeholders with actual names/paths and select compatible toolchain/generator versions before execution; record the invoked command or IDE template and resolved versions. Inspect supported options with the selected version's help/docs rather than blindly following moving defaults.
- Use a new target directory by default; inspect existing contents before any supported in-place initialization. Never regenerate over an established project. Review dependencies, configuration, lockfiles and generated code/tests; adapt them to the conventions and verify the project locally. Initialization must not implicitly deploy or publish.
- Read the initialization sections for [TypeScript/JavaScript](javascript.md#project-choice-and-initialization), [Elixir](elixir.md#project-choice-and-initialization), [Go](go.md#project-choice-and-initialization), [Python](python.md#project-choice-and-initialization), [Rust](rust.md#project-choice-and-initialization), [Swift/Kotlin](swift-kotlin.md#project-choice-and-initialization) and [Delphi/Pascal](delphi.md#project-choice-and-initialization).

### 4. Style
- Automatic formatter — no manual formatting debates
- Linter with strict rules
- Consistent across the entire codebase
- No committed code that fails lint or format checks

#### Mandatory UI layout structure
- For every website, web application and native application, implement UI as nested layout containers: screen/page, sections, coherent groups, controls/content. Every element must have a layout owner; each category, field group and action group must have its own layout.
- Layout parents must control alignment, child spacing, padding and external separation using product/platform tokens or deliberate native defaults. Ordinary controls must use layout flow or constraints, without manual coordinate placement or per-child spacing repairs.
- Read [mandatory layout and spacing rules](../design/tokens/spacing.md#mandatory-layout-containers-in-product-code) before implementing UI; apply its platform adaptations and check [UI review rules](../design/quality/ui-rules.md#layout--overlap) before delivery.

#### Shared UI controls and source-level fixes
- Screens, blocks, reusable components, and demos must import the project's existing controls, such as buttons, radio groups, and fields. Do not recreate an equivalent control in consumer markup, JSX, or CSS. If a variant is missing, extend or compose the shared control and preserve its semantics, accessibility, and keyboard behavior.
- Fix behavior, accessibility, and intrinsic appearance in the reusable component's source. Demos supply fixtures, display states, and own their surrounding presentation, including preview padding.
- In review, identify the shared import actually used and verify the corrected behavior in at least one consumer outside the catalogue. A demo-only fix does not satisfy this check.

### 5. Naming
- **Variables**: descriptive names, no single-letter names outside tiny loops. Booleans read naturally: `isActive`, `hasCredits`, `canRetry`, `shouldNotify`
- **Functions**: action verbs (`getUserById`, `createInvoice`). Avoid vague names: `handle`, `process`, `doStuff`
- **Types/Classes**: PascalCase (or language convention). No prefixes (`IUser`, `TUser`)
- **Constants**: UPPER_SNAKE_CASE for globals (or language convention). Centralize business values
- **Files/Folders**: consistent casing, names reflect content
### 6. Functions
- Small and focused: 20–30 lines maximum
- Single responsibility — one reason to change
- Prefer pure functions when possible (no side effects, deterministic)
- Explicit return types on public functions
- Avoid deep nesting — return early
- Define successful, absent and failed outcomes separately in public contracts. Use a documented typed result, Try-style API or named sentinel appropriate to the language/domain; absence is not automatically exceptional, and a valid zero/index must not double as an undocumented failure code.
### 7. Error Handling
- Never silently swallow errors
- Preserve the distinction between normal absence, expected business rejection, cancellation and unexpected failure. Do not catch a failure and return an empty collection/zero/success unless that behavior is an explicit contract; preserve diagnostic context without exposing secrets or internal exceptions to consumers.
- Define domain-specific error types (not generic strings)
- Handle errors at boundaries: HTTP handlers, CLI, job processors
- Internal functions should propagate errors, not catch them
- Log errors with context (what failed, with which input)
### 8. Async / Concurrency
- Use the language's idiomatic async model
- Always handle async errors
- Parallelize independent operations
- Timeouts on all external calls
- Support cancellation where possible
- Never fire-and-forget without explicit intent
### 9. Testing
See [`testing.md`](testing.md) for all cross-cutting testing conventions (UI test identifiers, naming, mocking boundaries, test data, async, integration vs unit, coverage).
### 10. Tooling
Every project must enforce: formatter, linter, type checker (if applicable), test runner. All must pass in CI.
### 11. Data Validation
Always validate external data: HTTP requests, env vars, webhooks, file imports, message queues. Use a schema/validation library. Never trust external input.
### 12. Environment Variables
- Never use raw, unvalidated env vars
- Parse and validate at startup, fail fast if missing
- Type-coerce numeric and boolean values
### 13. API and DTO Rules
Never expose internal models directly. Separate: database entities, API DTOs, domain models. Transform between layers explicitly.
### 14. Magic Values
No hardcoded strings or numbers in business logic. Centralize in constants, enums, or config objects.
- Name stable semantic values and repeated protocol identifiers as constants owned by the responsible module; export only the shared contract. Keep deploy-/tenant-/user-dependent values in validated configuration or caller inputs, not newly hardcoded constants. User-facing prose still uses translation resources.
- Prefer immutable bindings and reuse stable prepared values instead of rebuilding strings, parsing options or allocating objects inside hot loops. Reconfigure when inputs/options change and preserve dynamic safety/freshness checks.
- A constant improves meaning and consistency; it does not by itself prove lower memory use, string interning or a speedup. Verify compiler/runtime behavior before making those claims; do not introduce a global constant registry coupling unrelated modules.

#### Product language and translation resources
- All user-facing text must be multilingual: UI and accessibility text, validation/errors, API presentation messages, emails, notifications, documents and CLI output. Never render French, English or other natural-language literals directly from application logic or templates; use catalog IDs or extractable platform translation resources, including a complete base-language catalog.
- Internal developer logs, traces and operational diagnostics are authored in English. Error codes, protocol fields and identifiers remain stable; user content retains its original language. Translate typed domain errors at presentation boundaries and never expose raw exception messages.
- Read [internationalization conventions](internationalization.md) before implementing product text, locale negotiation, server delivery or framework localization. Apply its request/job locale isolation, fallback, pluralization, formatting and verification rules in every language.
### 15. Dependency Injection
- Avoid implicit/global dependencies — pass via constructors or function parameters
- Dependency-wiring constructors assign dependencies without hidden I/O or orchestration; domain creation validation follows §2.
### 16. Separation of Responsibilities
- **Handlers/Controllers**: parse input, call services, return response
- **Services**: business logic
- **Repositories**: data access
- **Mappers**: transform between layers
- No layer leaks into another
### 17. Idempotent Operations
Critical operations (payments, creation, status changes) must be idempotent.
### 18. Limits and Pagination
Never load unlimited datasets. Always apply limits.
### 19. Logging
- Structured logging (key-value, JSON)
- Author internal log messages in English regardless of the user's locale; user-facing errors use translation catalogs.
- Log at system boundaries only: HTTP, errors, major events
- Avoid excessive logging in business logic
- Include context: IDs, operation names, durations
- See `logging.md` for detailed sensitive data, redaction, and compliance rules
### 20. Time Handling
Centralize time access behind an abstraction — avoid scattering `Date.now()` / `time.Now()`. Enables deterministic testing.
### 21. External Calls
Every external call must include: timeout, error handling, retry strategy if applicable, circuit breaker for critical paths.
### 22. Security
- Never log sensitive data (passwords, tokens, PII) — see `logging.md` for detailed rules
- Never expose internal errors to API consumers
- Validate and sanitize all inputs
- Use parameterized queries (no string concatenation for SQL)

## Documentation Rules
### 23. Module Headers
Every file/module must start with a short description of its responsibility.
### 24. Public API Documentation
Every public function, class, type, or interface must include documentation comments explaining purpose, parameters, return values, and side effects.
### 25. Mandatory Inline Comment Triggers
The following code patterns **require** an inline comment explaining the "why". This is not optional — if the pattern appears, the comment must exist.

| # | Trigger | Expected comment |
|---|---------|------------------|
| 1 | **Magic constant** — numeric or string literal without self-evident meaning | Origin and rationale for the value |
| 2 | **Silent catch** — catch block that ignores, swallows, or returns a default | Why the error is intentionally ignored |
| 3 | **Diff/merge/sync algorithm** — logic comparing two states to produce actions | Strategy summary before the implementation |
| 4 | **Template/string building** — multi-line script, query, or document construction | End-to-end flow description of the generated output |
| 5 | **Non-trivial business branch** — if/else encoding a business rule, not just type narrowing | The business rule in plain language |
| 6 | **Non-obvious default value** — fallback that isn't zero/empty/null | Why this specific default was chosen |
| 7 | **Loop with early exit** — break/continue/return inside a loop body | What condition triggers the exit and why |
| 8 | **Backward compatibility code** — logic supporting an old format, schema, or API | What old version it supports and when it can be removed |
| 9 | **Order-dependent operations** — sequence where reordering would break correctness | Why this order matters (e.g., write-then-rename for atomicity) |
| 10 | **Non-trivial regex** — pattern longer than ~15 characters | What the pattern matches, in plain language |
| 11 | **System/shell interaction** — external process call, OS-specific behavior | The contract: expected inputs, outputs, exit codes, platform quirks |
| 12 | **Lossy data transformation** — conversion that intentionally discards information | What is lost and why it's acceptable |
| 13 | **Intentionally ignored parameter** — received argument not used in a code path | Why it's unused (distinguish from a bug) |
| 14 | **Arbitrary threshold/limit** — any bound not from a standard or spec | Where the number comes from and trade-offs |
| 15 | **High cyclomatic function** — function >20 lines with >2 nesting levels (excluding test bodies) | Strategy summary at the top of the function |
### 26. Comments Explain Why, Not What
Bad: `// increment counter` — Good: `// Retry up to 3 times because the service may temporarily reject requests`
### 27. Keep Comments Synchronized
Outdated comments are worse than no comments. Update comments immediately when logic changes.
### 28. No Trivial Comments
Do not comment code where the intent is obvious from the code itself. The following patterns must **not** be commented:

- Getters, setters, and trivial property access
- Import/require statements
- Function calls where the name is self-documenting (e.g., `validateCronExpression(expr)`)
- Simple assignments and variable declarations
- Types/interfaces whose name fully conveys their purpose
- Standard framework boilerplate (route registration, middleware setup)
- Test bodies — the test name is the documentation
### 29. Document Side Effects and Ownership
Side effects, ownership transfer, and cleanup responsibilities must always be documented.
### 30. Concise Documentation
Short description + parameters + return value. Avoid long explanations that repeat the code.

## External Data & Assets
### 31. Source-First Assets
When source URLs are provided, **always scrape them first** to extract assets and data. Never fall back to Wikipedia/Wikimedia/Google when official sources exist.
- Source URLs are the single source of truth for assets **and data** (extract `og:image`, hero images, metadata: titles, dates, prices, venue names)
- **Cross-validate user-provided data** against source pages — flag mismatches before using
- **Store assets locally** — never hotlink external URLs (they break)
- Fall back to generic sources only if no source URL exists
- Verify every image URL loads (HTTP 200). Wikimedia Commons URLs are fragile — avoid them

### 32. Frontend Taste Data
- Visible UI examples must use domain-specific names, messy-but-plausible metrics, and concrete copy.
- Do not commit `Jane Doe`, `John Smith`, `Acme`, `Lorem ipsum`, or fake-perfect metrics in user-facing examples.
- If data is illustrative, mark it as sample data in code or docs and keep it plausible for the domain.


## Algorithms and Resource Use
### 33. Time, Memory and Control Flow
- Review the algorithm and data structure against actual input size and access frequency before micro-optimizing syntax. Consider repeated scans, nested loops, unnecessary sorting, intermediate collections, string rebuilding, copies, allocations and retained data; account for both time and peak/retained memory.
- For large interactive workloads, process input in bounded batches when partial progress is useful. Reserve capacity from a known batch size, publish coherent batches or deltas, and check cancellation between units of work. Specify ordering, partial-failure behavior and whether consumers can retain the batch. Bound total retained state separately from the working batch.
- For a resizable collection with a reliable input count, reserve capacity before appending. For a reusable batch, reset the logical length and keep the backing storage. With an uncertain count, use the collection's growth policy and avoid shrinking while appends are active. Keep estimates bounded by workload and memory budgets. Reserving can reduce backing-store reallocations and copies; measure allocator fragmentation separately and account for unused reserved capacity and per-item allocations.
- When inputs are already ordered or grouped, let the consumer reuse that work if the ordering, equality and duplicate rules match. Keep bulk loading and incremental updates semantically equivalent where they serve the same operation. Compare first-result latency, total time, peak memory and update cost for representative loads.
- Prefer an immediate typed return when a search result or terminal decision is known; place the not-found result on the actual miss path. Preserve required cleanup and every return-path contract. Do not remove initialization when another reachable path still needs it or equate an assignment with a function call.
- For repeated lookups, compare a direct scan with an index/dictionary or sorted lookup using workload size, construction/invalidation cost, memory and required order. Do not add a cache or hash table for every small list, and do not keep processing once the contract's answer is determined.
- Prefer exhaustive switch/case/match for closed variants with one discriminant; use guard clauses for invalid inputs and early returns to reduce nesting. Preserve branch priority and error behavior; unrelated predicates/ranges need not become an artificial enum. Use capability contracts/polymorphism for open implementation sets as defined in architecture §34.
- Document intent and trade-offs under §§23–30, including early exits and non-trivial algorithms; avoid comments that merely restate obvious syntax. Keep ownership, allocation lifetime and error paths explicit.
- Treat simpler control flow or fewer source assignments as design observations until measured. A performance claim needs representative inputs, target compiler/runtime/version and release settings, equivalent outputs, and elapsed-time/allocation or memory evidence appropriate to the claimed gain. Do not benchmark every trivial function or weaken correctness, typing, encapsulation or safety to win a microbenchmark.
- Read [modular contracts and polymorphism](architecture.md#34-interface-based-modularity-and-polymorphism) and the selected language's implementation rules before proposing structural changes.

#### Worked example on reserving and reusing capacity

A library loader can reserve a track-list buffer using the batch size, publish each batch, and clear its logical count while retaining storage. An album view can reserve space for incoming groups and reuse their order on the initial load.

The examples use track IDs to isolate the allocation behavior. Each consumer reads the occupied part synchronously and finishes using it before the next batch; copy at the boundary if a consumer must retain a batch. A zero or invalid batch size is rejected. Callers supply a capacity bounded by their workload and memory budget.

**Rust** reserves capacity with a fallible operation. Clearing the vector removes the items and retains the allocation.

```rust
use std::{collections::TryReserveError, num::NonZeroUsize};

pub fn publish_track_batches(
    track_ids: impl IntoIterator<Item = u32>,
    batch_size: NonZeroUsize,
    mut publish: impl FnMut(&[u32]),
) -> Result<(), TryReserveError> {
    let limit = batch_size.get();
    let mut batch = Vec::new();
    batch.try_reserve_exact(limit)?;

    for id in track_ids {
        batch.push(id);
        if batch.len() == limit {
            publish(&batch);
            batch.clear();
        }
    }

    if !batch.is_empty() {
        publish(&batch);
    }
    Ok(())
}
```

**TypeScript** uses a fixed-size typed array for validated unsigned 32-bit IDs and a separate count. Ordinary JavaScript arrays expose no capacity reservation API. Use a typed array only when its element representation fits the data. The callback returns `undefined`, so an asynchronous callback cannot satisfy its type.

```ts
export const publishTrackBatches = (
	trackIds: Iterable<number>,
	batchSize: number,
	publish: (batch: Readonly<ArrayLike<number>>) => undefined,
): void => {
	if (!Number.isSafeInteger(batchSize) || batchSize < 1) {
		throw new RangeError("Batch size must be a positive safe integer");
	}

	const buffer = new Uint32Array(batchSize);
	let used = 0;

	for (const id of trackIds) {
		buffer[used] = id;
		used += 1;
		if (used === buffer.length) {
			publish(buffer);
			used = 0;
		}
	}

	if (used > 0) {
		publish(buffer.subarray(0, used));
	}
};
```

The buffer bounds temporary storage. The view separately owns the tracks it retains and its incremental merge must preserve the same grouping keys, order and duplicate handling as its bulk load. Measure first visible result, total load time, allocation activity and peak memory. Use an allocator or heap profiler to evaluate fragmentation on the target runtime.

#### Shared Resource Caches and Object Reuse

- Cache expensive resources by the complete key that defines their value, including variant and version when they affect the result. Share a resource through a lease or an equivalent lifetime guarantee. An active consumer keeps the resource valid; dispose of it only after the last consumer releases it.
- Recycle expensive holders such as offscreen view components separately from their cached contents. Before returning a holder, detach its data and subscriptions, invalidate pending requests and release owned resources. On reuse, start a fresh binding. Apply an asynchronous completion only if it belongs to the current binding, even when two successive bindings use the same key. Request cancellation when useful and handle results that arrive after cancellation.
- Give the cache a budget based on resource cost such as decoded bytes. Limit idle retained instances in the object pool separately from active demand. Define what happens at saturation when all resources are in use. Coalesce concurrent loads for the same key where it prevents meaningful duplicate work, with cancellation scoped to the consumer when others still need the result.
- Compare reuse with ordinary allocation using representative interaction and memory pressure. Measure allocation rate, peak and retained memory, cache hit rate and latency where relevant. Verify that a stale result is released and never displayed, including after rebinding to the same key.

A recycled album thumbnail borrows a decoded image from a shared cache. Each binding has its own request identity. The cache can reject a cancelled request or return a lease if completion races cancellation. The caller either holds the returned lease or releases it. The renderer synchronously detaches the previous image when passed `null`, and the cache's lease release is synchronous. Both callbacks complete without throwing or re-entering the thumbnail.

```ts
export interface ImageLease<Image> {
	readonly image: Image;
	release(): undefined;
}

export interface ImageCache<Image> {
	acquire(key: string, signal: AbortSignal): Promise<ImageLease<Image>>;
}

interface ThumbnailBinding<Image> {
	readonly controller: AbortController;
	lease?: ImageLease<Image>;
}

export class RecycledThumbnail<Image> {
	private binding: ThumbnailBinding<Image> | undefined;

	constructor(
		private readonly cache: ImageCache<Image>,
		private readonly show: (image: Image | null) => undefined,
	) {}

	bind = async (key: string): Promise<void> => {
		const previous = this.binding;
		const binding: ThumbnailBinding<Image> = { controller: new AbortController() };
		this.binding = binding;
		this.retire(previous);

		// Aborting the previous request can synchronously trigger another binding.
		if (this.binding !== binding) return;

		let lease: ImageLease<Image>;
		try {
			lease = await this.cache.acquire(key, binding.controller.signal);
		} catch (error) {
			// A superseded request can no longer affect this thumbnail.
			if (this.binding !== binding) return;
			throw error;
		}

		if (this.binding !== binding) {
			lease.release();
			return;
		}

		binding.lease = lease;
		this.show(lease.image);
	};

	reset = (): void => {
		const previous = this.binding;
		this.binding = undefined;
		this.retire(previous);
	};

	private retire = (previous: ThumbnailBinding<Image> | undefined): void => {
		this.show(null);
		previous?.lease?.release();
		previous?.controller.abort();
	};
}
```

Call `reset` when returning the thumbnail to its pool, even if it has no replacement yet. If the previous album loads after rebinding, the identity check releases its lease and the current image stays visible. The cache owns admission, eviction and any shared download. Resetting one thumbnail relinquishes only that consumer's interest.
