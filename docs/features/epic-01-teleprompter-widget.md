# EPIC-01: Teleprompter widget

> Epic file — for an overview of all epics see [FEATURES.md](../FEATURES.md).

The teleprompter widget is the primary reading surface. It should sit immediately below the camera area, attached to the top edge of the display, and remain narrow enough to minimise horizontal eye movement. It should look and behave like a discreet widget rather than a conventional application window.

**Stories:** US-0101, US-0102, US-0103, US-0104, US-0105, US-0106

**Status:** 📋 Planned

---

## User Stories

**US-0101: Position the widget flush with the top edge of the display**
- As a **presenter**, in order to **keep the reading surface as close to the camera as possible**, I would like to **have the widget attached directly to the top edge of the display**.
- **Epic:** EPIC-01
- **Priority:** High
- **Complexity:** Medium
- **Acceptance Criteria:**
  - [ ] The widget is positioned against the top edge of the selected display, with no intentional vertical gap.
  - [ ] The widget remains within the visible bounds of that display.
  - [ ] The default position is restored when the user chooses the reset-position action.
  - [ ] The widget does not drift from its saved position during ordinary use.
  - [ ] The implementation handles the macOS menu bar and camera housing/notch without placing the widget outside the usable display area.
  - [ ] The exact relationship between the physical screen edge, menu bar and notch is documented and verified on supported Mac display configurations.
- **Dependencies:** EPIC-05 window positioning foundation

**US-0102: Align the widget with the camera**
- As a **presenter**, in order to **minimise eye movement while reading**, I would like to **have the reading area horizontally aligned with the camera**.
- **Epic:** EPIC-01
- **Priority:** High
- **Complexity:** Medium
- **Acceptance Criteria:**
  - [ ] The default horizontal position is centred on the built-in camera for supported Mac displays where the camera position is known.
  - [ ] If camera position cannot be determined reliably, the widget uses the horizontal centre of the selected display as a documented fallback.
  - [ ] The reading area, rather than decorative window margins, is the alignment reference.
  - [ ] The user can adjust the horizontal position.
  - [ ] The selected position is retained between application sessions.
  - [ ] Positioning is recalculated or safely restored when the selected display configuration changes.
- **Dependencies:** US-0101, EPIC-05 display handling

**US-0103: Keep the reading surface narrow**
- As a **presenter**, in order to **avoid large side-to-side eye movements**, I would like to **read from a narrow text area close to the camera**.
- **Epic:** EPIC-01
- **Priority:** High
- **Complexity:** Low
- **Acceptance Criteria:**
  - [ ] The default widget width is deliberately narrow and centred around the camera alignment point.
  - [ ] The text wraps within the reading area rather than extending into long lines.
  - [ ] The width can be adjusted without making the text inaccessible or clipping it.
  - [ ] Resizing preserves the widget's top-edge alignment unless the user explicitly moves it.
  - [ ] The chosen width is retained between application sessions.
- **Dependencies:** None

**US-0104: Display a discreet reading surface**
- As a **presenter**, in order to **read without unnecessarily obscuring the video or presentation**, I would like to **use a visually discreet, translucent widget**.
- **Epic:** EPIC-01
- **Priority:** High
- **Complexity:** Medium
- **Acceptance Criteria:**
  - [ ] The widget has a translucent background.
  - [ ] Text remains legible against both light and dark content behind the widget.
  - [ ] The widget has no conventional title bar or standard window controls in reading mode.
  - [ ] Borders, shadows and corner treatments are restrained and do not compete with the script.
  - [ ] The widget does not display decorative animation during reading.
  - [ ] The visual treatment remains consistent while the widget is moved or resized.
- **Dependencies:** EPIC-06 appearance preferences

**US-0105: Adjust the widget position**
- As a **presenter**, in order to **adapt the reading position to my camera and display setup**, I would like to **move the widget when necessary**.
- **Epic:** EPIC-01
- **Priority:** High
- **Complexity:** Medium
- **Acceptance Criteria:**
  - [ ] The user can move the widget horizontally.
  - [ ] The user can move the widget vertically when a non-default position is needed.
  - [ ] The widget can be returned to its default camera-aligned position.
  - [ ] The widget remains within the selected display's visible bounds.
  - [ ] Moving the widget does not reset the current script or reading position.
  - [ ] The custom position is retained between application sessions.
- **Dependencies:** US-0101, US-0102, EPIC-05

**US-0106: Keep the reading interface minimal**
- As a **presenter**, in order to **concentrate on speaking and maintain eye contact**, I would like to **see only the script and the minimum controls needed while presenting**.
- **Epic:** EPIC-01
- **Priority:** High
- **Complexity:** Low
- **Acceptance Criteria:**
  - [ ] The script is the primary visual element of the widget.
  - [ ] Editing, library and configuration controls are not shown in the compact reading presentation.
  - [ ] Controls that are not needed during reading are hidden or available only on demand.
  - [ ] The widget does not show a conventional application toolbar or menu in reading mode.
  - [ ] The reading surface remains visually calm and does not draw attention away from the presenter.
- **Dependencies:** EPIC-02, EPIC-06

---

## Open questions

- **Q1 — Screen edge and menu bar:** Should the widget sit at the physical top edge of the display, potentially behind/overlapping the menu bar area, or immediately below the macOS menu bar while remaining flush with the usable content area? The reference image shows the widget directly below the menu bar; the intended zero-gap behaviour must be confirmed against actual macOS window behaviour.
- **Q2 — Camera alignment:** Is the initial release limited to the built-in Mac camera, with external-camera alignment handled manually?
- **Q3 — Width and height:** What default width and number of visible lines feel right? These should be validated with a working visual prototype rather than fixed from assumptions.
- **Q4 — Resizing:** Should width be changed by dragging the sides, through settings, or both?
