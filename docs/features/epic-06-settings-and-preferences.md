# EPIC-06: Settings and preferences

> Epic file — for an overview of all epics see [FEATURES.md](../FEATURES.md).

Settings allow the presenter to adapt the reading experience to their display, script and personal preferences. Configuration should be performed outside the active reading flow wherever possible, and preferences should be retained between sessions.

**Stories:** US-0601, US-0602, US-0603

**Status:** 📋 Planned

---

## User Stories

**US-0601: Adjust text appearance**
- As a **presenter**, in order to **read comfortably without moving closer to the screen**, I would like to **adjust the appearance of the script text**.
- **Epic:** EPIC-06
- **Priority:** High
- **Complexity:** Medium
- **Acceptance Criteria:**
  - [ ] The user can adjust the script text size.
  - [ ] Text remains readable at the supported size limits.
  - [ ] Text wrapping adapts to the available reading width.
  - [ ] Appearance changes are reflected in the widget without restarting the application.
  - [ ] Text appearance preferences persist between application sessions.
- **Dependencies:** EPIC-01

**US-0602: Adjust widget transparency and contrast**
- As a **presenter**, in order to **keep the script readable over different video backgrounds**, I would like to **adjust the widget's background transparency and text contrast**.
- **Epic:** EPIC-06
- **Priority:** Medium
- **Complexity:** Medium
- **Acceptance Criteria:**
  - [ ] The user can adjust background transparency within a defined and tested range.
  - [ ] Text remains legible at every supported transparency setting.
  - [ ] The application provides a readable default configuration.
  - [ ] Changes are visible immediately in the widget.
  - [ ] Preferences persist between application sessions.
- **Dependencies:** US-0104

**US-0603: Retain user preferences**
- As a **presenter**, in order to **avoid configuring the widget every time I use it**, I would like the application to **remember my selected preferences**.
- **Epic:** EPIC-06
- **Priority:** High
- **Complexity:** Medium
- **Acceptance Criteria:**
  - [ ] The application retains supported preferences such as widget position, width, text size and appearance.
  - [ ] Preferences are restored when the application starts again.
  - [ ] Invalid or obsolete preference values are handled safely and replaced with usable defaults.
  - [ ] A reset action restores documented default preferences.
  - [ ] Resetting preferences does not delete saved scripts unless the user explicitly requests that action.
- **Dependencies:** EPIC-01, US-0601, US-0602

---

## Open questions

- **Q1 — Configuration surface:** Should settings live in a conventional macOS settings window, a menu-bar interface or a temporary expanded widget?
- **Q2 — Text alignment:** Should script text be left-aligned or centred? This should be evaluated with a realistic script and the narrow reading width.
- **Q3 — Theme:** Is a dark translucent background the only initial theme, or should light and dark variants be available?
- **Q4 — Presets:** Should the user be able to save named presentation profiles, or are global preferences sufficient for the first release?
