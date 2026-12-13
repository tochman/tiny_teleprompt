# EPIC-05: macOS integration

> Epic file — for an overview of all epics see [FEATURES.md](../FEATURES.md).

This epic defines how the widget behaves as a macOS desktop surface. It must remain available above other applications, respect display boundaries and avoid interfering with the active application. The implementation must account for macOS window levels, Spaces, full-screen applications, display changes and required system permissions.

**Stories:** US-0501, US-0502, US-0503, US-0504

**Status:** 📋 Planned

---

## User Stories

**US-0501: Keep the widget above other application windows**
- As a **presenter**, in order to **read my script while using Zoom, Teams or another application**, I would like to **keep the teleprompter visible above other windows**.
- **Epic:** EPIC-05
- **Priority:** High
- **Complexity:** High
- **Acceptance Criteria:**
  - [ ] The widget remains visible above ordinary application windows.
  - [ ] The widget remains available when the user switches between supported applications.
  - [ ] The widget does not become the active application merely because another application is selected.
  - [ ] The widget's visibility behaviour with full-screen applications and macOS Spaces is explicitly tested and documented.
  - [ ] The application does not claim support for full-screen scenarios that the chosen macOS window configuration cannot reliably provide.
- **Dependencies:** None

**US-0502: Preserve the active application's interaction**
- As a **presenter**, in order to **continue using my meeting application normally**, I would like the teleprompter to **remain non-intrusive and avoid intercepting interaction intended for other windows**.
- **Epic:** EPIC-05
- **Priority:** High
- **Complexity:** High
- **Acceptance Criteria:**
  - [ ] The widget does not become key or main window during ordinary reading.
  - [ ] The widget does not intercept mouse or keyboard input intended for the application underneath it, except for explicitly supported widget interactions.
  - [ ] Any interactive area used to move or configure the widget is limited and intentional.
  - [ ] The widget's non-activating behaviour is verified in supported macOS versions.
  - [ ] Focus and input behaviour is documented for the cases where macOS requires an exception.
- **Dependencies:** US-0501

**US-0503: Handle display changes**
- As a **presenter**, in order to **keep the teleprompter correctly positioned when my display setup changes**, I would like the application to **handle display connection, disconnection and resolution changes**.
- **Epic:** EPIC-05
- **Priority:** Medium
- **Complexity:** Medium
- **Acceptance Criteria:**
  - [ ] The widget remains on a valid display when a display is disconnected.
  - [ ] The widget is repositioned within the selected display's visible bounds after a resolution or scaling change.
  - [ ] The application does not restore a saved position that places the widget entirely or partially outside all available displays.
  - [ ] The user can identify or select the display used by the widget if multiple displays are supported.
  - [ ] Display changes do not discard the current script or reading position.
- **Dependencies:** US-0101, US-0102

**US-0504: Start and stop the widget predictably**
- As a **presenter**, in order to **begin a reading session without managing a conventional application window**, I would like to **open and close the teleprompter widget predictably**.
- **Epic:** EPIC-05
- **Priority:** Medium
- **Complexity:** Medium
- **Acceptance Criteria:**
  - [ ] Launching the application presents the widget in its configured default state.
  - [ ] Closing or hiding the widget does not unintentionally delete the current script.
  - [ ] The user can show the widget again without losing the current script.
  - [ ] The application provides a predictable way to access settings and script preparation outside the compact reading surface.
  - [ ] Application termination releases system resources and registered shortcuts.
- **Dependencies:** EPIC-01, EPIC-02, EPIC-04

---

## Open questions

- **Q1 — Full-screen applications:** Is visibility over macOS full-screen Spaces a mandatory MVP requirement, or is ordinary window-over-window behaviour sufficient initially?
- **Q2 — Multiple displays:** Is the first release intended primarily for the built-in Mac display, with external display support as a follow-up?
- **Q3 — Click-through:** Should the widget be click-through by default, with a temporary interaction mode for moving or configuring it?
- **Q4 — Launch behaviour:** Should the app launch directly into the widget, or show a small preparation interface first?
