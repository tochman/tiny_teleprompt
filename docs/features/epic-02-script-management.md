# EPIC-02: Script management

> Epic file — for an overview of all epics see [FEATURES.md](../FEATURES.md).

Script management covers getting text into the application and preparing it for a reading session. The workflow must keep the reading surface simple while allowing the presenter to prepare and select the text to be displayed.

**Stories:** US-0201, US-0202, US-0203, US-0204

**Status:** 📋 Planned

---

## User Stories

**US-0201: Enter or paste a script**
- As a **presenter**, in order to **prepare text for a presentation**, I would like to **paste or enter a script in the application**.
- **Epic:** EPIC-02
- **Priority:** High
- **Complexity:** Low
- **Acceptance Criteria:**
  - [ ] The user can paste multi-paragraph text from the macOS clipboard.
  - [ ] The user can enter and edit script text in an editing interface.
  - [ ] Paragraph breaks and the order of the text are preserved.
  - [ ] Preparing or editing a script does not expose editing controls in the compact reading widget.
  - [ ] The user can move from script preparation to the reading view without losing the text.
- **Dependencies:** None

**US-0202: Open a script from a file**
- As a **presenter**, in order to **reuse a script prepared elsewhere**, I would like to **open a text document from my Mac**.
- **Epic:** EPIC-02
- **Priority:** Medium
- **Complexity:** Medium
- **Acceptance Criteria:**
  - [ ] The user can choose a supported local text file through a native macOS file picker.
  - [ ] The supported file formats are explicitly documented.
  - [ ] Text encoding is handled so that common Swedish and other Unicode characters display correctly.
  - [ ] Unsupported or unreadable files produce a clear error without crashing the application.
  - [ ] Opening a file does not silently replace unsaved script content.
- **Dependencies:** US-0201

**US-0203: Save a script**
- As a **presenter**, in order to **use a prepared script again**, I would like to **save the current script locally**.
- **Epic:** EPIC-02
- **Priority:** Medium
- **Complexity:** Medium
- **Acceptance Criteria:**
  - [ ] The user can save the current script to a location they choose.
  - [ ] The application makes it clear when the current script has unsaved changes.
  - [ ] Saving preserves paragraph breaks and Unicode text.
  - [ ] A failed save is reported and does not discard the current in-memory text.
  - [ ] The application asks before discarding unsaved changes when the user replaces or closes the script.
- **Dependencies:** US-0201

**US-0204: Manage more than one prepared script**
- As a **presenter**, in order to **prepare for different presentations**, I would like to **keep and select multiple scripts**.
- **Epic:** EPIC-02
- **Priority:** Medium
- **Complexity:** Medium
- **Acceptance Criteria:**
  - [ ] The user can identify and select a previously saved script.
  - [ ] The selected script is clearly distinguished from other saved scripts.
  - [ ] Selecting another script does not silently discard unsaved changes in the current script.
  - [ ] The application provides a clear way to create a new script.
  - [ ] The reading widget displays the currently selected script.
- **Dependencies:** US-0201, US-0203

---

## Open questions

- **Q1 — File formats:** Should the first release support plain text only, or also Markdown and Word documents?
- **Q2 — Script library:** Is an in-app library of multiple scripts required for the MVP, or is opening and saving individual files sufficient?
- **Q3 — Persistence:** Should unsaved text be restored automatically after an unexpected application exit?
