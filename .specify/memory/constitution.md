# Tiny Teleprompt Constitution

This constitution defines the non-negotiable product and engineering principles for Tiny Teleprompt. It governs feature specifications, plans, tasks and implementation decisions produced through SpecKit.

## Core principles

### I. Test-first development

Feature and bug-fix implementation MUST follow Red–Green–Refactor wherever practical:

- Write a focused test that expresses expected behaviour and demonstrate that it fails for the intended reason before implementing the change.
- Reproduce bugs with regression tests before fixing them whenever practical.
- Tests MUST cover observable behaviour, boundaries, invalid input and failure paths.
- Automated tests MUST be deterministic and MUST NOT depend on real user scripts, personal data or unnecessary network access.
- Use fakes, controlled clocks and isolated storage at external or nondeterministic boundaries.

Rationale: the reading engine, local persistence and macOS integration must remain reliable as the product evolves.

### II. User experience before implementation convenience

- The reading surface MUST minimise eye movement and remain visually discreet.
- The widget MUST NOT steal keyboard focus from the application the presenter is using.
- Reading position MUST be preserved when the widget is moved or resized.
- Interaction MUST remain predictable while the presenter is speaking or recording.
- Requirements that affect visible behaviour MUST be resolved with the product owner or supported by prototype evidence; implementation convenience is not a substitute for a product decision.

Rationale: the teleprompter exists to support communication, not to become another application demanding attention.

### III. Native macOS behaviour and least privilege

- The product is a native macOS application.
- Platform APIs MUST be selected based on verified behaviour on supported macOS versions.
- Global keyboard handling MUST use the least-privileged mechanism that satisfies the accepted requirements.
- The application MUST NOT monitor or retain unrelated keyboard input.
- Privacy permissions MUST be explained before they are needed, and the application MUST remain usable when optional permissions are denied.
- Window level, focus, Spaces, full-screen and multi-display behaviour MUST be validated on real supported hardware.

Rationale: system integration is central to the product and must be dependable without asking for unnecessary access.

### IV. Local-first privacy and data integrity

- Scripts and preferences are local user data for the initial release.
- Script content MUST NOT be sent to external services unless a separately accepted requirement explicitly requires it.
- Tests and demonstrations MUST use synthetic scripts, never the user's private content.
- Saving MUST NOT silently overwrite or discard existing user content.
- File errors, malformed data and interrupted writes MUST be handled explicitly.
- Resetting preferences MUST NOT delete scripts.

Rationale: the user's scripts may contain private or unpublished material and must remain under the user's control.

### V. Simple, testable architecture

- Reading progression MUST remain independent of UI rendering and window lifecycle.
- Core logic MUST be testable without creating real application windows.
- Time, persistence, shortcut registration and display discovery MUST be isolated where needed for deterministic tests.
- Abstractions MUST be introduced for meaningful testability or platform boundaries, not mechanically for every type.
- A backend, account system, database, telemetry service or network dependency MUST NOT be introduced without an accepted requirement and documented rationale.

Rationale: a small local utility should remain understandable, maintainable and easy to verify.

### VI. Evidence-based completion

- A story or feature MUST NOT be marked Done solely because code has been written.
- Automated test results and required manual macOS validation MUST be recorded.
- Platform behaviour that mocks cannot establish MUST be tested on real hardware.
- The final report MUST state exactly what was tested, the environment used, what passed and what remains unverified.
- Coverage percentages MAY be used as diagnostic information, but arbitrary repository-wide thresholds MUST NOT be imposed without an evidence-based decision.

Rationale: completion is a claim about verified behaviour, not the amount of code produced.

## Product and requirement constraints

- The accepted user stories in `docs/features/` and their acceptance criteria define the product-level behavioural contract.
- Epics are organised by product capability, not release.
- EPIC-00 is reserved for bugs and regressions.
- SpecKit specifications expand accepted stories; they MUST NOT silently replace, contradict or broaden them.
- Voice-following and speech-paced scrolling remain outside the initial release unless explicitly accepted as new scope.
- Proposed technical choices in `docs/ARCHITECTURE.md` remain provisional until validated and recorded as decisions.
- Planned functionality MUST NOT be described as implemented.

## Development workflow and quality gates

- Substantial features MUST use the SpecKit workflow documented in `CLAUDE.md`: specify, clarify, plan, tasks, analyze, implement and converge.
- The unit of specification is a coherent feature, not an entire epic. An epic MAY contain multiple feature specifications.
- A feature spec normally covers one substantial user story. It MAY cover multiple closely related stories only when they share one user outcome, design, dependencies and implementation/verification scope.
- Stories that can be delivered independently, have distinct user outcomes or materially different risks MUST have separate specs.
- Every spec MUST identify its parent epic and the exact story IDs it covers. Each covered story MUST link to its spec. The epic/story backlog remains the canonical product-level requirements source.
- Before creating a spec, agents MUST check existing specs for overlapping scope. Specs MUST NOT duplicate or silently absorb unrelated stories.
- Minor tasks and acceptance-criteria adjustments belong in the existing feature task list; routine documentation-only changes and small local corrections may use the documented exception.
- The project constitution MUST be checked during planning and analysis.
- Tasks MUST be actionable and verifiable. Test tasks MUST precede the implementation they verify.
- A task checkbox MUST be checked only after the task has been completed and verified.
- Convergence MUST compare the implementation against the specification, plan, tasks and this constitution. Remaining work MUST be appended as tasks rather than reported complete.
- Routine documentation changes and small, localised corrections may skip a new feature spec when they do not materially change product behaviour; the reason MUST be clear.
- Lasting technical decisions MUST be documented in `docs/ARCHITECTURE.md` with their status and rationale.

## Governance

This constitution and `CLAUDE.md` express the same project rules and MUST remain aligned. When they appear to conflict, follow the stricter rule and report the discrepancy.

Amendments require the project owner's explicit approval and a Sync Impact Report. Versioning follows semantic versioning:

- MAJOR for removing or redefining a principle.
- MINOR for adding a principle or materially expanding governance.
- PATCH for clarifications and non-semantic refinements.

Every feature plan and analysis MUST include a constitution check. A violation MUST be fixed or explicitly raised for the project owner's decision; principles MUST NOT be silently weakened.

**Version**: 1.1.0 | **Ratified**: 2026-12-13 | **Last Amended**: 2026-12-13
