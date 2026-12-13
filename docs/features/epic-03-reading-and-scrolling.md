# EPIC-03: Reading and scrolling

> Epic file — for an overview of all epics see [FEATURES.md](../FEATURES.md).

This epic defines how script text is presented and how the presenter moves through it. Scrolling is automatic once started, but the presenter remains in control of pace and position. Speech recognition, voice following and automatic adjustment to speaking tempo are explicitly outside the initial release scope.

**Stories:** US-0301, US-0302, US-0303, US-0304, US-0305

**Status:** 📋 Planned

---

## User Stories

**US-0301: Start and pause automatic scrolling**
- As a **presenter**, in order to **read a script while speaking without manually advancing every line**, I would like to **start automatic scrolling and pause it whenever I need to**.
- **Epic:** EPIC-03
- **Priority:** High
- **Complexity:** Medium
- **Acceptance Criteria:**
  - [ ] The presenter can start automatic scrolling.
  - [ ] The presenter can pause and resume scrolling.
  - [ ] Pausing preserves the current reading position.
  - [ ] Resuming continues from the preserved position rather than restarting the script.
  - [ ] The current reading position remains stable when scrolling is paused.
  - [ ] Scrolling stops when the end of the script is reached.
- **Dependencies:** EPIC-01, EPIC-02

**US-0302: Adjust scrolling speed while reading**
- As a **presenter**, in order to **match the scrolling pace to my delivery**, I would like to **increase or decrease scrolling speed while the script is moving**.
- **Epic:** EPIC-03
- **Priority:** High
- **Complexity:** Medium
- **Acceptance Criteria:**
  - [ ] Scrolling speed can be increased while scrolling is active.
  - [ ] Scrolling speed can be decreased while scrolling is active.
  - [ ] A speed change takes effect without restarting scrolling.
  - [ ] The current speed remains consistent until the user changes it or starts a new session according to the chosen preference.
  - [ ] A minimum and maximum speed prevent unusably slow or fast values.
  - [ ] The speed range and adjustment increment are documented and testable.
- **Dependencies:** US-0301

**US-0303: Navigate through the script**
- As a **presenter**, in order to **recover my place or move ahead when needed**, I would like to **move backwards and forwards through the script**.
- **Epic:** EPIC-03
- **Priority:** High
- **Complexity:** Low
- **Acceptance Criteria:**
  - [ ] The presenter can move backwards from the current reading position.
  - [ ] The presenter can move forwards from the current reading position.
  - [ ] Navigation does not alter the underlying script text.
  - [ ] Navigation is bounded by the beginning and end of the script.
  - [ ] The scrolling state after a navigation action is deterministic and documented.
- **Dependencies:** US-0301

**US-0304: Return to the beginning or end**
- As a **presenter**, in order to **quickly relocate within a long script**, I would like to **jump directly to the beginning or end**.
- **Epic:** EPIC-03
- **Priority:** Medium
- **Complexity:** Low
- **Acceptance Criteria:**
  - [ ] The presenter can jump to the beginning of the script.
  - [ ] The presenter can jump to the end of the script.
  - [ ] Jumping to the beginning positions the reading view at the first readable content.
  - [ ] Jumping to the end positions the reading view at the final readable content.
  - [ ] The behaviour of automatic scrolling after either jump is consistent and documented.
- **Dependencies:** US-0301

**US-0305: Handle the end of a script**
- As a **presenter**, in order to **avoid the reading position moving beyond the available text**, I would like to **have scrolling stop cleanly when the script ends**.
- **Epic:** EPIC-03
- **Priority:** Medium
- **Complexity:** Low
- **Acceptance Criteria:**
  - [ ] Automatic scrolling stops at the end of the script.
  - [ ] The reading view does not continue scrolling through empty space indefinitely.
  - [ ] The final text remains visible and readable.
  - [ ] The presenter can return to the beginning and start again.
  - [ ] Reaching the end does not modify or truncate the script.
- **Dependencies:** US-0301

---

## Open questions

- **Q1 — Scroll unit:** Should speed be defined in points per second, lines per minute or another user-understandable unit?
- **Q2 — Speed adjustment:** Should holding an increase/decrease key repeat continuously, in addition to single-step presses?
- **Q3 — Navigation distance:** Should backward/forward navigation move by a fixed time, a fixed number of lines or a fixed screenful?
- **Q4 — Start behaviour:** Should a new script session always start paused at the beginning, or remember the last reading position?
- **Q5 — End behaviour:** After reaching the end, should the widget remain at the final line or offer an automatic return to the beginning?
- **Out of scope for initial release:** Microphone access, speech recognition, voice-following and automatic matching of scroll speed to spoken pace.
