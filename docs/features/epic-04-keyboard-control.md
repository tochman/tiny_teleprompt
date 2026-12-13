# EPIC-04: Keyboard control

> Epic file — for an overview of all epics see [FEATURES.md](../FEATURES.md).

Keyboard control allows the presenter to operate the teleprompter while continuing to use another application, such as Zoom, Microsoft Teams or a browser. The widget must not need to become the active application merely to receive a reading command.

**Stories:** US-0401, US-0402, US-0403

**Status:** 📋 Planned

---

## User Stories

**US-0401: Control reading with global keyboard shortcuts**
- As a **presenter in a video call**, in order to **control the teleprompter without leaving my meeting application**, I would like to **use keyboard shortcuts that work while another application is active**.
- **Epic:** EPIC-04
- **Priority:** High
- **Complexity:** High
- **Acceptance Criteria:**
  - [ ] Space toggles pause and resume.
  - [ ] Up arrow increases scrolling speed.
  - [ ] Down arrow decreases scrolling speed.
  - [ ] Left arrow moves backwards through the script.
  - [ ] Right arrow moves forwards through the script.
  - [ ] Home moves to the beginning of the script.
  - [ ] End moves to the end of the script.
  - [ ] The shortcuts work when a supported third-party application is the active application.
  - [ ] The teleprompter does not need keyboard focus to respond.
  - [ ] The implementation requests and explains any macOS permission required for global shortcut monitoring.
- **Dependencies:** EPIC-03, EPIC-05

**US-0402: Avoid stealing keyboard focus**
- As a **presenter**, in order to **continue interacting with my meeting or presentation application**, I would like to **use teleprompter shortcuts without the widget taking keyboard focus**.
- **Epic:** EPIC-04
- **Priority:** High
- **Complexity:** High
- **Acceptance Criteria:**
  - [ ] Receiving a teleprompter shortcut does not activate the widget or move focus away from the current application.
  - [ ] Text input and ordinary keyboard interaction in the active application continue to work when no teleprompter shortcut is being invoked.
  - [ ] The widget does not intercept unrelated keystrokes.
  - [ ] Shortcut handling does not cause duplicate actions in the teleprompter.
  - [ ] The focus behaviour is verified in supported meeting and presentation applications.
- **Dependencies:** US-0401, EPIC-05

**US-0403: Configure or disable global shortcuts**
- As a **presenter**, in order to **avoid conflicts with shortcuts used by other applications**, I would like to **change or disable teleprompter keyboard shortcuts**.
- **Epic:** EPIC-04
- **Priority:** Medium
- **Complexity:** High
- **Acceptance Criteria:**
  - [ ] The user can see the active teleprompter shortcut assignments.
  - [ ] The user can disable global shortcut handling.
  - [ ] Conflicting shortcut assignments are detected and reported where the operating system makes that possible.
  - [ ] Changes take effect without requiring a full system restart.
  - [ ] The application provides a way to restore the default shortcut assignments.
  - [ ] Shortcut preferences persist between application sessions.
- **Dependencies:** US-0401, EPIC-06

---

## Open questions

- **Q1 — macOS permissions:** Which permission model is required for the chosen global shortcut implementation, and how should permission denial be handled?
- **Q2 — Default key conflicts:** Arrow keys and Space are common application controls. Should the initial release use the requested keys as defaults, or use configurable modifier combinations?
- **Q3 — Key repeat:** Should holding Up or Down continuously change speed, or should each key press change speed by one increment?
- **Q4 — Scope:** Should shortcuts be active globally whenever the app is running, or only while a reading session is active?
