# EPIC-07: Technical foundation

> Epic file — for an overview of all epics see [FEATURES.md](../FEATURES.md).

This epic establishes the native macOS application foundation and validates the platform behaviours on which the product depends. It covers the application structure, widget window, reading-engine boundary, global shortcut mechanism, local persistence and test foundation.

Technical choices in this epic are provisional where they depend on prototype evidence. See [ARCHITECTURE.md](../ARCHITECTURE.md) for the current technical direction, source references and open questions.

**Stories:** US-0701, US-0702, US-0703, US-0704, US-0705, US-0706

**Status:** 📋 Planned

---

## User Stories

**US-0701: Establish the native macOS application foundation**
- As a **developer**, in order to **build on platform capabilities required by the product**, I would like to **establish a native macOS application structure**.
- **Epic:** EPIC-07
- **Priority:** High
- **Complexity:** Medium
- **Acceptance Criteria:**
  - [ ] The project builds as a native macOS application using Swift.
  - [ ] The application has a documented entry point and lifecycle owner.
  - [ ] AppKit is responsible for application lifecycle and window-level behaviour.
  - [ ] SwiftUI can be hosted in AppKit where appropriate, without making the reading engine dependent on SwiftUI.
  - [ ] The project structure separates application coordination, UI, reading logic, persistence and platform integration.
  - [ ] The supported minimum macOS version is explicitly selected and documented before relying on version-specific APIs.
  - [ ] The application can launch and terminate cleanly on the target development Mac.
- **Dependencies:** None

**US-0702: Implement and validate the floating panel foundation**
- As a **presenter**, in order to **keep the script visible while using another application**, I would like the reading widget to use a suitable native macOS panel.
- **Epic:** EPIC-07
- **Priority:** High
- **Complexity:** High
- **Acceptance Criteria:**
  - [ ] The reading surface is hosted by an AppKit NSPanel or a documented alternative justified by prototype results.
  - [ ] The panel can remain above ordinary application windows.
  - [ ] The panel does not activate the owning application during ordinary presentation use.
  - [ ] The foreground application retains keyboard focus when the widget is shown, moved or updated.
  - [ ] The panel's behaviour when Tiny Teleprompt is deactivated is explicitly tested and documented.
  - [ ] Full-screen applications and Spaces are tested; unsupported behaviour is documented rather than implied to work.
  - [ ] The selected window level and collection behaviour are documented with a rationale.
- **Dependencies:** US-0701, EPIC-05

**US-0703: Separate reading progression from the user interface**
- As a **developer**, in order to **make reading behaviour reliable and testable**, I would like to **implement a UI-independent reading engine**.
- **Epic:** EPIC-07
- **Priority:** High
- **Complexity:** Medium
- **Acceptance Criteria:**
  - [ ] Reading position and speed are represented independently from view geometry.
  - [ ] Progression is based on elapsed time rather than a fixed increment per rendered frame.
  - [ ] Pause, resume, speed adjustment and position changes are exposed as explicit operations.
  - [ ] Moving or resizing the widget does not reset reading position.
  - [ ] Beginning and end-of-script behaviour is defined and tested.
  - [ ] Unit tests cover progression, pause/resume, speed changes and boundary conditions.
- **Dependencies:** US-0701, EPIC-03

**US-0704: Select and implement a least-privilege global shortcut mechanism**
- As a **presenter**, in order to **control reading while another application is active**, I would like to **use the agreed keyboard shortcuts globally**.
- **Epic:** EPIC-07
- **Priority:** High
- **Complexity:** High
- **Acceptance Criteria:**
  - [ ] Candidate macOS mechanisms are evaluated and the selected mechanism is documented in ARCHITECTURE.md.
  - [ ] The implementation registers only the shortcut combinations required by the product.
  - [ ] Required commands work while a supported third-party application is frontmost.
  - [ ] Shortcut conflicts and unavailable registrations are detected and communicated.
  - [ ] Any required macOS privacy permission is explained to the user before it is needed.
  - [ ] The application remains usable when permission is denied or shortcuts cannot be registered.
  - [ ] The implementation does not collect or retain unrelated keyboard input.
  - [ ] The agreed Up, Down, Space, Left, Right, Home and End actions are tested individually, including their interaction with the foreground application.
- **Dependencies:** US-0701, EPIC-04

**US-0705: Establish local script and preference persistence**
- As a **presenter**, in order to **continue using my scripts and preferred setup between sessions**, I would like the application to **store scripts and preferences locally**.
- **Epic:** EPIC-07
- **Priority:** High
- **Complexity:** Medium
- **Acceptance Criteria:**
  - [ ] Scripts are stored locally in a documented format selected before implementation.
  - [ ] Preferences are stored separately from script content.
  - [ ] Supported preferences can be loaded on launch and saved after changes.
  - [ ] Missing, invalid or obsolete preference data is handled safely.
  - [ ] Resetting preferences does not delete saved scripts.
  - [ ] File read/write failures are surfaced without silently losing existing content.
  - [ ] Automated tests cover persistence, validation and reset behaviour.
- **Dependencies:** US-0701, EPIC-02, EPIC-06

**US-0706: Establish the test and build foundation**
- As a **developer**, in order to **verify changes consistently and prepare the application for distribution**, I would like to **establish a repeatable test and build process**.
- **Epic:** EPIC-07
- **Priority:** Medium
- **Complexity:** Medium
- **Acceptance Criteria:**
  - [ ] The repository contains a documented way to build the application locally.
  - [ ] Automated tests can be run through a verified command or Xcode scheme documented in the repository.
  - [ ] Core reading logic and persistence behaviour have automated test targets covering normal operation, boundaries and failure paths.
  - [ ] Tests can control time and isolate persistence so core tests do not depend on real-time sleeps or the user's actual data.
  - [ ] Shortcut command mapping and display-placement calculations can be tested independently of live system registration and display discovery.
  - [ ] Critical UI controls expose stable accessibility identifiers suitable for UI automation.
  - [ ] Platform-dependent behaviour that cannot be reliably automated is listed in the manual system-validation checklist in [TESTING.md](../TESTING.md).
  - [ ] The proposed CI workflow builds the application and runs required automated tests on a supported macOS runner.
  - [ ] Build configuration does not contain signing secrets or credentials.
  - [ ] The intended signing and notarisation approach is documented before public distribution.
  - [ ] A clean checkout can be built by following the repository instructions on a supported Mac.
- **Dependencies:** US-0701

---

## Open questions

- **Q1 — Minimum macOS version:** Which macOS releases must the initial version support?
- **Q2 — Application presentation:** Should the app run as a menu-bar utility, a regular application, or a background-style accessory with a settings surface?
- **Q3 — Global shortcuts:** Does Carbon RegisterEventHotKey satisfy the required key behaviour, or is another mechanism necessary? What permissions and conflicts apply on supported macOS versions?
- **Q4 — Shortcut configuration:** Are the listed keys fixed, or should users be able to configure combinations?
- **Q5 — Script format:** Should scripts use plain text, Markdown or a small structured format?
- **Q6 — Distribution:** Will the initial release be distributed directly, through a website, or through the Mac App Store?
- **Q7 — Display boundary:** Does “flush with the top edge” mean the physical display edge or the usable area below the menu bar/notch?
- **Q8 — Camera alignment:** Can the built-in camera position be determined reliably on supported hardware, or should display-centre alignment remain the default?
