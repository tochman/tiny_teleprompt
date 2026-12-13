# Testing strategy

## Purpose

This document defines how Tiny Teleprompt is to be tested during development and before release. The strategy combines automated tests with manual validation on real macOS systems.

The goal is not to maximise a coverage percentage. The goal is to provide repeatable evidence that user-visible behaviour, core logic, data handling and macOS integration work as intended.

The test tooling described here is the proposed starting point. Confirm the exact Xcode project structure, schemes, test targets and supported macOS versions when the application project is established. Do not document commands until they have been verified in the repository.

## Testing principles

- Test observable behaviour and accepted user-story criteria.
- Use test-driven development where practical: Red, Green, Refactor.
- Keep tests deterministic and independent of personal user data, network services and machine-specific state.
- Use synthetic scripts and preferences in test fixtures.
- Test normal operation, boundary conditions, invalid input and failure paths.
- Prefer many fast, isolated tests and a smaller number of integration and UI tests.
- Use real-device validation for behaviours that depend on macOS window management, focus, display geometry, Spaces, permissions or other applications.
- A passing mock-based test is not evidence that an operating-system integration works on a real Mac.
- Record what was tested, the environment used, and any known limitations.

## Test layers

### Unit tests

Unit tests are the largest and fastest automated test layer. They should exercise core logic without creating application windows or relying on live macOS system state.

Expected areas include:

| Component or responsibility | Test coverage |
|-----------------------------|---------------|
| ReadingEngine | Time-based progression, pause/resume, speed changes, forward/backward movement, beginning/end boundaries and behaviour after delayed updates. |
| Script parsing and model | Valid and invalid content, empty scripts, encoding and format-specific edge cases once the script format is selected. |
| Script persistence | Save, load, update, file-not-found, malformed content, permission errors and interrupted or failed writes. |
| PreferencesManager | Defaults, validation, migration of obsolete values, save/load and reset behaviour. |
| Command mapping | Each supported shortcut maps to the correct reading command; invalid or unavailable registrations are handled. |
| Display calculations | Coordinate conversion, bounds, saved positions after geometry changes and fallback placement, using controlled display descriptions. |

Unit tests must not require a visible window, a real video meeting, a real user's script or a granted system permission.

### Integration tests

Integration tests verify collaboration between components while keeping external operating-system dependencies controlled where possible.

Examples:

- Reading commands update ReadingEngine state and the displayed reading model consistently.
- ScriptManager saves and reloads a script through the selected persistence implementation.
- Preferences are restored and applied to the widget configuration.
- A shortcut event is translated into the intended application command.
- Moving or resizing the widget does not reset the reading position.
- Resetting preferences leaves script files untouched.
- Display changes cause the placement logic to recalculate or safely restore the widget position.

Use temporary directories and isolated test stores. Tests must clean up their own data and must not read or modify the user's actual application data.

### UI automation tests

Use Apple's UI automation facilities, expected to be XCUIAutomation, for a small set of important end-to-end user flows.

Candidate flows:

- Launch the application and open the script-management interface.
- Create, edit, select and reopen a script.
- Show and hide the reading widget.
- Start, pause and resume reading.
- Change reading speed and verify the visible state.
- Change supported preferences and verify persistence after relaunch.
- Reset preferences and verify that scripts remain available.
- Verify that important controls expose stable accessibility identifiers and meaningful accessibility labels.

UI tests should locate elements through accessibility properties, not screen coordinates or fragile assumptions about layout. Keep the suite focused: UI tests are slower and more sensitive to environment changes than unit tests.

### Performance tests

Add performance tests when there is a meaningful performance requirement or a known risk. Candidate areas include:

- Reading progression under sustained operation.
- Rendering updates during continuous scrolling.
- Loading and saving large scripts, once realistic size expectations are established.
- Launch time and resource use, if release requirements define acceptable limits.

Do not invent performance thresholds. Establish them from a representative prototype and target hardware, then document the measured baseline and acceptable range.

## macOS system validation

Some of the product's most important requirements depend on macOS behaviour that cannot be established reliably by unit tests or ordinary UI automation. Maintain a manual system-validation checklist and run it on real supported hardware.

At minimum, validate the following:

| Area | Validation |
|------|------------|
| Window level | Widget remains visible above ordinary application windows as required. |
| Activation and focus | Showing, moving and updating the widget does not steal keyboard focus from the foreground application. |
| Video meetings | Verify normal use with Zoom and/or Teams active, including typing and interaction in the meeting application. |
| Panel lifecycle | Observe behaviour when Tiny Teleprompt becomes inactive, is hidden, reopened or relaunched. |
| Full-screen and Spaces | Test full-screen applications, switching Spaces and the documented supported behaviour. |
| Multiple displays | Connect, disconnect and rearrange displays; verify safe placement and recovery of saved positions. |
| Menu bar and notch | Verify the agreed top-edge relationship on hardware with and without a camera housing/notch. |
| Widget movement | Move the widget, restart the application and verify the documented position behaviour. |
| Global shortcuts | Test every agreed key action while another application is frontmost, including conflicts and unavailable registrations. |
| Permissions | Test first-run permission explanation, granted access, denied access and recovery after permission changes. |
| Long-running use | Leave reading active for an extended period and check for drift, stalls, unexpected pauses or resource growth. |

Record the Mac model, macOS version, display arrangement, foreground application and outcome for each relevant validation run. Do not generalise a result beyond the configurations actually tested.

## Testability requirements

Design the application so that core behaviour can be tested without invoking real system services unnecessarily.

Prefer explicit boundaries or injectable dependencies for:

- **Time:** ReadingEngine should receive a controllable clock or time source so tests can advance time deterministically without sleeping.
- **Persistence:** Script and preference storage should be accessed through replaceable interfaces or clearly isolated implementations. Tests should use temporary or in-memory stores where appropriate.
- **Window management:** Keep reading logic independent from NSPanel and view rendering. Isolate panel configuration and lifecycle behind a narrow boundary where this improves testability.
- **Keyboard shortcuts:** Separate shortcut registration and operating-system event handling from command mapping. Tests should exercise command mapping without requiring global registration or privacy permissions.
- **Display information:** Separate display geometry calculations from live screen discovery so coordinate and fallback logic can be tested with controlled inputs.

These are design requirements for testability, not a mandate to create an interface for every class. Introduce abstractions only where they create a useful seam for testing or platform isolation.

## Proposed test tooling

The proposed starting point is:

| Need | Proposed tool | Status |
|------|---------------|--------|
| Unit tests | Swift Testing | Proposed; confirm compatibility with the selected Xcode and deployment targets. |
| Integration tests | Swift Testing and, where useful, XCTest | Proposed. |
| UI automation | XCUIAutomation | Proposed for a small number of critical user flows. |
| Performance tests | XCTest performance testing or suitable Swift Testing support | Select when a concrete performance need exists. |
| Test organisation | Xcode test plans and schemes | Proposed; configure once the project structure exists. |
| Continuous integration | GitHub Actions with a macOS runner | Proposed; verify runner image, Xcode availability and project compatibility before relying on it. |

Swift Testing and XCTest may coexist in an Xcode project. Choose the simplest arrangement supported by the actual project and selected toolchain; do not introduce parallel frameworks without a clear benefit.

The exact Xcode version, minimum macOS version, test bundle layout and CI runner image remain open until the application project is created and target requirements are known.

## Continuous integration

Once a buildable Xcode project exists, establish a GitHub Actions workflow on a macOS runner.

The intended pipeline should:

1. Check out the repository.
2. Select the documented Xcode version.
3. Build the application using the verified scheme and configuration.
4. Run the automated unit and integration test suites.
5. Run UI tests only in a runner environment where the required simulator or desktop automation is supported and stable.
6. Publish test results and useful failure diagnostics.
7. Fail the workflow when required build or test steps fail.

Do not put signing certificates, provisioning profiles, Apple credentials or other secrets in the repository. Signing and notarisation should be handled in a separately documented release workflow when distribution requirements are decided.

CI results do not replace real-device validation of focus, window level, Spaces, full-screen behaviour, display geometry or interaction with Zoom/Teams.

## Coverage policy

Do not impose an arbitrary repository-wide coverage percentage at this stage.

Instead:

- Require automated tests for core reading logic and persistence behaviour.
- Add tests for every reported bug or regression where practical.
- Cover important boundary conditions and failure paths, not only successful cases.
- Review untested code according to risk, especially data-loss, privacy, shortcut and platform-integration paths.
- Use coverage reports as diagnostic information, not as the sole measure of test quality.
- Introduce explicit thresholds only when the codebase and test suite provide a meaningful baseline and the threshold can be justified.

## Relationship to user stories

Each story should identify how its acceptance criteria will be verified. Verification may be automated, manual or a combination.

A story must not be marked Done solely because implementation code exists. The completion record should identify:

- Tests added or changed.
- Exact automated test commands or Xcode schemes run.
- Whether the relevant tests passed.
- Manual system checks performed, including device and macOS details where relevant.
- Acceptance criteria that remain unverified and why.

For platform-dependent behaviour, link or refer to the recorded system-validation evidence.

## Definition of test readiness

The test foundation is ready when:

- The application has a repeatable, documented local build and test workflow.
- Core logic has an automated test target.
- Time, persistence and platform boundaries can be controlled or replaced in tests where required.
- Critical UI flows have stable accessibility identifiers.
- A manual macOS system-validation checklist is maintained.
- CI builds and runs the required automated suites on a supported macOS runner.
- Test data is synthetic and isolated from the user's real scripts and preferences.
- The project documents which checks are automated and which require a real Mac.

## Open decisions

- Which Xcode version will be the project's supported development toolchain?
- What is the minimum supported macOS version?
- Which test runner and UI automation configuration are reliable for the selected CI environment?
- Which performance requirements should have measurable thresholds?
- How will manual system-validation results be recorded in the repository?
