# AI agent instructions — Tiny Teleprompt

These instructions apply to AI coding agents working in this repository, including Claude Code. They describe how to work on the project; they do not replace the product requirements.

## 1. Product purpose

Tiny Teleprompt is a native macOS teleprompter intended to help a presenter read a script while maintaining eye contact with the camera.

The central interface is a compact, discreet reading widget positioned against the top edge of the display and horizontally aligned with the camera as closely as the display configuration permits. Its reading area should be narrow to minimise horizontal eye movement.

The initial product is deliberately focused. Do not add accounts, cloud services, a backend, collaboration, speech recognition or speech-paced scrolling unless an accepted requirement explicitly introduces them. Voice-following and speech-paced scrolling are future ideas, not part of the initial release.

Do not describe planned behaviour as implemented. Verify the source code, tests and actual device behaviour before making implementation claims.

## 2. Sources of truth

Read the relevant documentation before making changes:

- `README.md` describes the product and links to project documentation.
- `docs/FEATURES.md` is the index of product capabilities and epics.
- `docs/features/` contains user stories and their acceptance criteria.
- `docs/ARCHITECTURE.md` records technical direction, decision status, rationale and open technical questions.
- `docs/TESTING.md` defines test layers, testability requirements, proposed tooling, CI and manual macOS validation.
- `specs/` contains SpecKit feature specifications, plans and task lists.
- `.specify/memory/constitution.md` contains binding project principles for SpecKit.
- This file describes how AI agents are expected to work.

Treat accepted user-story acceptance criteria as the behavioural contract. Treat architecture decisions according to their explicit status:

- **Confirmed** means an explicit product requirement or decision.
- **Proposed** means a recommended technical direction that still requires validation.
- **Open** means unresolved; do not silently decide it.

Do not turn a proposed technology into a final decision merely because it appears in an architecture diagram or a prototype. When implementation evidence changes a proposal, update the architecture documentation and explain the reason.

If requirements conflict, identify the conflict and propose a resolution. Do not invent product requirements. Ask the user when an unresolved choice materially affects user-visible behaviour, privacy, security, data loss, accessibility or distribution.

## 3. Engineering workflow

Use test-driven development for feature and bug-fix work whenever practical:

1. **Red:** write or update a focused test that expresses the expected behaviour and demonstrate that it fails for the intended reason.
2. **Green:** implement the smallest change that makes the test pass.
3. **Refactor:** improve the implementation while keeping tests passing.
4. Run focused tests, then the broader relevant test suite and quality checks.
5. Report exactly what was tested and what was not.

For bug fixes, reproduce the defect with a regression test before fixing it whenever practical.

Tests should cover observable behaviour, edge cases, invalid input and failure paths. Keep automated tests deterministic. Do not make real network calls or depend on a user's personal data in ordinary tests.

Follow the strategy in `docs/TESTING.md`:

- Use unit tests as the primary layer for deterministic core logic; add integration tests for component collaboration and a focused set of UI automation tests for critical user flows.
- Use real-device macOS validation for focus, window level, Spaces, full-screen behaviour, display geometry, global shortcuts, permissions and interaction with other applications. Do not treat mocks or CI as proof of these behaviours.
- Keep ReadingEngine independent of UI rendering and use a controllable time source for deterministic progression tests.
- Isolate persistence so tests use temporary or in-memory data. Never use or alter the user's real scripts or preferences in tests.
- Test shortcut command mapping separately from global registration; test display calculations with controlled geometry.
- Use stable accessibility identifiers for UI automation. Do not rely on screen coordinates where accessibility queries are available.
- Do not impose arbitrary coverage percentages. Prioritise core logic, data integrity, boundary conditions, failure paths and regression coverage.
- For each story, identify automated and manual verification. Do not mark acceptance criteria complete without evidence.
- Report the exact commands or Xcode schemes run, results, environment and checks not performed.

The proposed tooling is Swift Testing for unit/integration tests, XCUIAutomation for UI automation, XCTest where useful for performance testing, Xcode test plans for organisation and GitHub Actions on a macOS runner for CI. Confirm compatibility with the actual Xcode project and supported macOS versions before locking versions or commands.

The repository may initially contain documentation but no application project or test tooling. Do not invent build commands, test commands, coverage percentages or project conventions. First inspect the actual project files. Recommend and document tooling when the implementation stage requires it.

## 4. Architecture and platform principles

The current proposed technical direction is:

- Swift for the native macOS application.
- AppKit for application lifecycle, window management and panel behaviour.
- An AppKit `NSPanel` as the proposed host for the floating reading widget.
- SwiftUI hosted inside AppKit for suitable interface content.
- A reading engine that is independent of window rendering and UI state.
- Local script and preference storage for the initial release.
- XCTest for automated tests, subject to the actual project setup.

These are proposals until validated as described in `docs/ARCHITECTURE.md`.

Important constraints:

- The widget must not steal keyboard focus from the application the presenter is using.
- A floating window level does not prove correct behaviour over every application, full-screen Space or system interface.
- Test panel activation, visibility, Spaces, full-screen applications, Stage Manager and multiple displays on real supported macOS configurations.
- Do not assume the camera position can be discovered reliably. Use a documented fallback until detection is proven.
- Distinguish physical display bounds from the usable area affected by the menu bar and camera housing/notch.
- Keep reading progression independent of rendering frame rate. Prefer elapsed-time-based progression over fixed per-frame increments.
- Choose the least-privileged global shortcut mechanism that meets the accepted requirements. Do not monitor unrelated keystrokes or request broad input permissions without a demonstrated need.
- Never claim a macOS permission, API or window behaviour works without checking current Apple documentation and validating it where practical.

Do not introduce a backend, database, account system, telemetry service or network dependency without an accepted requirement and documented rationale.

## 5. Product behaviour and interaction

The following keyboard actions are part of the intended product behaviour:

| Key | Action |
|-----|--------|
| Up | Increase scrolling speed |
| Down | Decrease scrolling speed |
| Space | Pause or resume |
| Left | Move backwards |
| Right | Move forwards |
| Home | Return to the beginning |
| End | Move to the end |

They are intended to work while another application is active. Their implementation mechanism remains an architectural question until evaluated and tested.

Preserve the user's reading position when the widget is moved or resized. Do not add interaction that distracts from the reading experience. Keep editing and configuration controls out of the compact reading presentation unless the requirements specify otherwise.

Do not lock unresolved visual details—such as exact width, height, line count, text alignment, transparency or top-edge relationship—without user approval or documented prototype evidence.

## 6. Privacy, security and local data

The initial product is a local utility. Treat scripts as private user content.

- Do not send script content to external services unless an explicit, accepted requirement authorises it.
- Do not add analytics, telemetry, crash-report uploads or remote logging without explicit approval and a documented privacy assessment.
- Never put script content, personal data, credentials or secrets in logs, test output, screenshots, fixtures or issue reports.
- Use synthetic text in tests and demonstrations.
- Keep scripts separate from application preferences.
- Resetting preferences must never delete scripts.
- Do not silently overwrite or discard user content. Handle file errors and interrupted writes conservatively.
- Do not commit credentials, signing certificates, provisioning profiles, private keys or local environment files.
- Do not change macOS privacy permissions or system settings as part of testing without the user's explicit instruction. Restore any setting changed for an approved test.

## 7. Code quality and scope control

- Inspect the existing project structure and follow established conventions before changing code.
- Prefer small, cohesive components and explicit responsibilities.
- Keep domain logic separate from UI, platform integration and persistence.
- Avoid unnecessary abstractions, dependencies and frameworks.
- Do not perform broad refactors unrelated to the requested story.
- Do not silently change public interfaces, stored data formats or accepted behaviour.
- Handle errors explicitly; never swallow failures or report false success.
- Keep accessibility, keyboard navigation, readable contrast and reduced-motion behaviour in scope when they affect the feature.
- Update documentation when behaviour, architecture, build instructions or developer workflow changes.

## 8. Working with the user

Work autonomously on routine implementation details that are already determined by the requirements and architecture.

Do not ask the user to decide routine technical details that can be resolved from the repository, current platform documentation and focused experiments.

Ask before proceeding when a decision:
- changes the product's intended behaviour;
- introduces a material privacy, security or data-loss risk;
- requires a permission with meaningful user impact;
- commits the project to a major dependency or architectural direction not already accepted;
- is destructive or difficult to reverse.

For substantial work, first provide a short plan identifying the relevant story, files, technical risks and verification approach. Keep the plan concise and then proceed when the requirements are clear.

Never claim to have inspected files, run tests, built the app, used a real device, changed GitHub or verified behaviour unless the action actually succeeded.

## 9. Git and repository workflow

- Check the current branch, working tree and recent history before editing.
- Never overwrite, discard or reformat unrelated user changes.
- Keep commits focused and use descriptive commit messages.
- Do not rewrite published history or force-push.
- Use a feature branch and pull request for substantive application-code changes unless the user explicitly directs a different workflow.
- The user has authorised direct commits to `main` for project documentation updates. Keep those changes focused and verify the resulting files on GitHub.
- Never commit secrets, generated build products or unrelated local files.
- Before finishing, inspect the diff and confirm that only intended files changed.

## 10. Definition of done

A feature or bug fix is complete only when:

- The implementation matches the relevant story and acceptance criteria.
- Relevant tests were written and run, using TDD where practical.
- Relevant error and boundary conditions have been considered.
- The application builds successfully when a buildable project exists.
- Platform-dependent behaviour has been tested on a real Mac when mocks cannot establish it.
- Documentation reflects any changed behaviour or architecture.
- The diff contains no unrelated changes, secrets or private user content.
- The final report states what changed, the exact checks run, what was not verified and any remaining limitations.

If a condition is unmet, report it clearly. Do not mark a story or acceptance criterion complete merely because code has been written.

## 11. Spec-driven development with SpecKit

Tiny Teleprompt uses GitHub SpecKit for substantial feature work, following the same
spec-driven workflow used in the Captain's Log project. This is the required workflow for
new product capabilities and changes whose scope, user experience, architecture or acceptance
criteria need structured analysis.

The project constitution at `.specify/memory/constitution.md` is the project-specific
governance source for SpecKit. It complements this file and must remain aligned with it.
The existing epic and user-story documents remain the product-level source of accepted
requirements; SpecKit documents provide the detailed specification and implementation plan
for an individual feature.

### Required workflow

For a substantial feature, use the SpecKit stages in this order:

1. **Specify** — create or update a feature specification from the accepted product intent.
   Describe what the user needs and why, not the implementation. Record assumptions and
   unresolved decisions explicitly.
2. **Clarify** — identify ambiguities that materially affect scope, user experience, privacy,
   data integrity or technical feasibility. Ask focused questions rather than silently
   deciding product behaviour.
3. **Plan** — investigate the technical approach, inspect the existing project and document
   architecture, interfaces, data handling, dependencies, risks and verification strategy.
   Check the plan against the project constitution.
4. **Tasks** — produce an ordered, actionable task list. Include tests before implementation
   tasks in accordance with the test-first workflow. Tasks must be small enough to verify.
5. **Analyze** — check the spec, plan and tasks for contradictions, missing requirements,
   ambiguity, dependency issues and constitution violations. Resolve findings before
   implementation or document a justified exception.
6. **Implement** — execute the tasks in order using Red–Green–Refactor. Update task checkboxes
   only after the work has actually been completed and verified.
7. **Converge** — compare the implementation against the specification, plan, task list and
   constitution. Append any remaining work as new tasks; never mark incomplete work as done.

Use the corresponding project SpecKit skills/commands when they are available:
`speckit-specify`, `speckit-clarify`, `speckit-plan`, `speckit-tasks`,
`speckit-analyze`, `speckit-checklist`, `speckit-implement`,
`speckit-converge` and `speckit-constitution`.
Do not imitate a command's success or claim that a stage ran if its skill, script or required
project configuration is unavailable. Report the missing prerequisite and establish the
SpecKit project scaffolding before relying on the workflow.

### Spec organisation and relationship to epics

**The unit of specification is a feature, not an epic. Create one SpecKit specification
for each substantial, coherent feature. Do not create one large specification for an
entire epic merely because its stories share an epic number. An epic is a product-area
container and may contain several independently specified features.**

Apply these boundaries consistently:

- A feature spec normally covers one user story when that story represents a coherent,
  independently understandable capability.
- A single spec MAY cover a small group of closely related stories when they contribute
  to the same user outcome, share the same design and dependencies, and can sensibly be
  planned and implemented together. List every covered story ID in the spec and link the
  spec from each relevant story.
- Create separate specs when stories can be delivered independently, have different user
  outcomes, introduce materially different technical risks, or require separate planning
  and verification.
- Do not create a spec for every minor task or acceptance-criteria adjustment. Small
  implementation tasks belong in the relevant feature's `tasks.md`; routine corrections
  and documentation-only changes may follow the exceptions below.
- Before creating a spec, identify its parent epic, the exact story ID or IDs it covers,
  its user outcome and its scope boundaries. Check `specs/` for an existing spec covering
  that scope to avoid duplicates or overlapping specifications.
- Each spec MUST state its related epic and story IDs near the top. Each covered story
  MUST link back to its spec. Keep the epic/story files as the canonical product backlog;
  SpecKit files are the detailed feature-level specification and execution record.
- A spec MUST NOT silently absorb adjacent stories simply to reduce the number of spec
  directories. Conversely, do not split one coherent feature into multiple specs without
  a clear reason.

Store feature specifications under `specs/NNN-short-feature-name/`, using the next
available sequential three-digit number. Use the next available number after inspecting
the existing directories; never assume numbering from a branch name.

A feature directory normally contains `spec.md`, `plan.md`, `research.md`,
  `tasks.md` and, where useful, `checklists/`, `contracts/`, `data-model.md` and
  `quickstart.md`. Include only artifacts that add value to that feature.
- Link the spec from its related user story or epic where appropriate. Do not replace the
  established `US-XXYY` identifiers or move the canonical epic/story requirements into
  the specs directory.
- The epic and story define the accepted product capability and acceptance criteria.
  The feature spec expands those requirements into testable functional requirements,
  user scenarios, edge cases and measurable success criteria.
- The plan records the selected technical approach and its rationale. Keep provisional
  decisions visibly provisional and carry unresolved questions forward.
- The task list is the execution checklist. A task is checked only after implementation
  and verification, not when work merely starts.
- After convergence, update the relevant epic/story status and acceptance checkboxes only
  where evidence supports completion. Keep README, FEATURES and architecture documentation
  aligned when their content changes.

A small, localised correction or documentation-only change may proceed without a new spec
when it does not introduce or materially alter product behaviour. Record the rationale in
the relevant story or change report. Bug fixes remain under EPIC-00 and should use a focused
regression test; use a spec when the fix has broad scope or unresolved behavioural choices.

### Test and quality rules

- SpecKit does not replace the test strategy in `docs/TESTING.md` or the Red–Green–Refactor
  workflow in this file.
- Every user scenario and acceptance criterion must have a verification approach in the
  plan or task list.
- Include automated tests for deterministic logic and persistence, UI automation for
  selected critical flows, and real-device validation for macOS behaviours that cannot
  be established by mocks.
- Do not import Captain's Log-specific rules that do not apply to Tiny Teleprompt, including
  its 85% coverage threshold, JavaScript/Android test stack, journal-specific constraints
  or device procedures.
- A constitution violation must be fixed or explicitly raised for the project owner's
  decision; it must not be silently waived.
- When the workflow cannot be completed, state exactly which stages ran, which did not,
  and why. Never report a feature as converged unless the implementation has been checked
  against its spec, plan and tasks.

## 12. Repository map

The current documented structure is:

- `README.md`: product overview and documentation entry point.
- `docs/FEATURES.md`: epic index and product principles.
- `docs/ARCHITECTURE.md`: technical direction and open decisions.
- `docs/features/`: user stories and acceptance criteria.

As implementation files are introduced, update this map with verified paths and actual build/test commands. Do not predict a source tree before the project structure has been selected.
