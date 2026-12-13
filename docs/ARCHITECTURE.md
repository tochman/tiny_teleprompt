# Technical architecture

## Purpose

This document records the technical direction for Tiny Teleprompt. It separates confirmed product requirements from proposed implementation choices and questions that must be validated through a working macOS prototype.

The architecture is intentionally small. Tiny Teleprompt is a local macOS utility; the initial release does not require a backend, account system, remote database or network service.

## Decision status

The terms below are used consistently throughout this document:

- **Confirmed:** a product requirement or explicit project decision.
- **Proposed:** a technical recommendation that is suitable as the starting point but remains subject to prototype validation.
- **Open:** a question that must not be treated as decided.

## Confirmed product and platform requirements

- The product is a native macOS application.
- The primary interface is a compact, discreet teleprompter reading surface.
- The widget should remain above ordinary application windows while reading.
- The widget must not take keyboard focus away from the application the presenter is using.
- The widget should be positioned at the top of the display and horizontally aligned with the camera as closely as the display configuration permits.
- The user can move the widget and restore its default position.
- Scripts and preferences are stored locally for the initial release.
- Voice-following and speech-paced scrolling are outside the initial release scope.

## Proposed technology stack

| Area | Proposed technology | Rationale and status |
|------|---------------------|----------------------|
| Language | Swift | Native language for macOS development. Proposed. |
| Application framework | AppKit | Provides direct control over macOS windows, panels, events and display integration. Proposed as the foundation. |
| UI composition | SwiftUI hosted inside AppKit | Allows SwiftUI views for script presentation and settings while AppKit owns the panel lifecycle and window behaviour. Proposed. |
| Floating reading surface | NSPanel | A panel is a better conceptual fit than a conventional document window. Its activation, level and collection behaviour must be prototyped. Proposed. |
| Local preferences | UserDefaults or an equivalent preferences store | Suitable for small settings such as position, dimensions, text size and appearance. Proposed. |
| Script storage | Local files, with a documented format | Avoids introducing a backend or database before there is a demonstrated need. Exact format remains open. |
| Concurrency | Swift Concurrency where asynchronous work is needed | Use structured concurrency and keep UI updates on the main actor. Proposed. |
| Tests | XCTest | Unit tests for reading logic and persistence; integration/manual tests for macOS window behaviour. Proposed. |
| Distribution | Signed and notarised macOS application | Expected for a distributable build. Signing identity, packaging and release workflow remain open. |

## Application structure

The following is a logical responsibility map, not a requirement to create one class per item.

| Component | Responsibility |
|-----------|----------------|
| AppController | Application lifecycle and coordination of major services. |
| TeleprompterPanel | Creates and configures the floating NSPanel, including visibility, level, activation and screen placement. |
| TeleprompterView | Displays the reading surface. SwiftUI is the proposed view technology. |
| ScriptManager | Creates, opens, edits, selects and saves scripts. |
| ReadingEngine | Owns reading position, pause/resume, speed and time-based progression. It must not depend on window rendering. |
| KeyboardShortcutManager | Maps supported global shortcuts to application commands. The underlying macOS API is not yet selected. |
| DisplayManager | Tracks displays and calculates safe widget placement. Camera discovery is not assumed to be available or reliable. |
| PreferencesManager | Loads, validates, saves and resets user preferences. |

Keep business logic independent from the UI wherever practical. In particular, ReadingEngine should be testable without creating a window or rendering SwiftUI.

## Window and panel behaviour

### Proposed direction

Use an AppKit NSPanel as the reading widget's host window. Host the reading interface in the panel using NSHostingView or NSHostingController.

Apple documents NSPanel as a specialised window type and describes floating panels as appropriate for small, supplementary interfaces that do not normally take keyboard focus. Apple also provides the nonactivatingPanel style mask, which is specifically intended for a panel that does not activate its owning application.

Relevant documentation:

- [NSPanel](https://developer.apple.com/documentation/appkit/nspanel)
- [NSWindow.StyleMask.nonactivatingPanel](https://developer.apple.com/documentation/appkit/nswindow/stylemask-swift.struct/nonactivatingpanel)
- [NSPanel.isFloatingPanel](https://developer.apple.com/documentation/appkit/nspanel/isfloatingpanel)
- [AppKit integration with SwiftUI](https://developer.apple.com/documentation/swiftui/appkit-integration)
- [NSHostingView](https://developer.apple.com/documentation/swiftui/nshostingview)

### Constraints and validation

- A floating level does not by itself prove that the panel will appear above every application window or every full-screen Space.
- The panel must not become the key window during ordinary reading.
- Clicking or dragging the panel must not unexpectedly activate Tiny Teleprompt or steal focus from the host application.
- The panel's behaviour when the owning application is deactivated must be explicitly tested; Apple's default panel behaviour may hide it when the app is deactivated.
- Full-screen applications, Spaces, Stage Manager, multiple displays and menu-bar/notch geometry require real-device tests.
- Do not use a higher window level than necessary.

## Global keyboard shortcuts

### Confirmed user interaction

The intended reading controls are:

| Key | Action |
|-----|--------|
| Up | Increase scrolling speed |
| Down | Decrease scrolling speed |
| Space | Pause or resume |
| Left | Move backwards |
| Right | Move forwards |
| Home | Return to the beginning |
| End | Move to the end |

These controls are intended to work while another application, such as a video meeting application, is active.

### Technical status: open

Ordinary view-level keyboard handling is not sufficient to guarantee shortcuts while another application is frontmost. A global shortcut mechanism must be selected and tested.

Two API areas require investigation:

- Carbon Event Manager global hot-key registration, including the legacy RegisterEventHotKey API, may be appropriate for registering discrete shortcut combinations. Verify current SDK availability, behaviour and compatibility before choosing it.
- Quartz Event Services event taps, exposed through CGEventTapCreate / CGEvent.tapCreate, can observe low-level input events. Apple documents that event taps may require user-granted access for keyboard events. Input Monitoring is a user-controlled macOS privacy permission. A broad keyboard event tap has privacy and usability implications and should not be adopted without a clear need.

Apple references:

- [Quartz Event Services](https://developer.apple.com/documentation/coregraphics/quartz-event-services)
- [CGEventTapCreate](https://developer.apple.com/documentation/coregraphics/cgevent/tapcreate%28tap%3Aplace%3Aoptions%3Aeventsofinterest%3Acallback%3Auserinfo%3A%29)
- [CGEventTapOptions.listenOnly](https://developer.apple.com/documentation/coregraphics/cgeventtapoptions/listenonly)
- [Apple Support: Control access to input monitoring on Mac](https://support.apple.com/en-asia/guide/mac-help/mchl4cedafb6/27/mac/27)

Do not assume that global arrow keys or unmodified Space can be safely intercepted without conflicts. The prototype must test shortcut conflicts, permission requirements, behaviour when permission is denied and whether the selected mechanism can register only the required combinations.

Prefer the least-privileged mechanism that meets the product requirement. Do not monitor or record unrelated keystrokes.

## Reading engine

The reading engine should be independent of the display frame rate.

Proposed behaviour:

- Represent reading progress as a logical position in the script.
- Advance progress using elapsed time and the configured speed, rather than a fixed number of pixels per rendered frame.
- Support pause, resume, speed changes and bounded forward/backward movement.
- Keep the current position when the widget is moved or resized.
- Define and test behaviour at the beginning and end of a script.
- Make the core progression logic deterministic and unit-testable.

The exact unit of speed (for example, points per second or lines per minute) remains open until the visual prototype establishes a useful interaction model.

## Display and camera positioning

The display's usable area, physical bounds, menu bar and camera housing/notch must not be treated as interchangeable coordinate systems.

Proposed responsibilities for DisplayManager:

- Identify the display hosting the widget.
- Calculate a valid default position within the supported visible area.
- Restore a saved position safely when display geometry changes.
- Fall back to the horizontal centre of the selected display when camera alignment cannot be determined reliably.

Open questions:

- Whether the widget sits against the physical screen edge or immediately below the menu bar/notch.
- Whether built-in camera position can be obtained reliably across supported Mac models.
- How external cameras are handled.
- How the widget behaves when displays are connected, disconnected or rearranged.

Do not promise automatic camera detection until a prototype demonstrates a dependable supported API and behaviour.

## Local data and preferences

No backend, login or cloud synchronisation is required for the initial release.

Proposed separation:

- Scripts are stored as local files in a documented format.
- Preferences are stored separately from scripts.
- Preferences include only supported settings, such as widget position, dimensions, text size, transparency and reading speed.
- Invalid, missing or obsolete preference values are handled safely.
- Resetting preferences must not delete scripts.
- File access and errors must be communicated clearly to the user.

The script file format, import/export behaviour and backup expectations remain open.

## Testing strategy

### Automated tests

- Unit tests for ReadingEngine progression, pause/resume, speed changes and boundary conditions.
- Unit tests for preference validation, defaults, persistence and reset behaviour.
- Tests for script parsing and file operations once the script format is selected.
- Tests for command mapping from keyboard shortcuts to reading actions.

### Manual macOS validation

Window and system integration must be tested on actual supported macOS versions and hardware. Mocks alone cannot establish correct behaviour for focus, Spaces, full-screen applications, display geometry or privacy permissions.

At minimum, validate:

- The panel stays visible above ordinary application windows.
- The active application retains keyboard focus.
- Zoom or Teams remains usable while the widget is visible.
- The widget can be moved and reset.
- Behaviour with a full-screen application and multiple Spaces.
- Behaviour with a built-in camera, a notch where applicable and an external display.
- Global shortcut registration, conflicts and permission-denied states.

## Initial technical prototype

The first prototype should answer the highest-risk platform questions before broad feature implementation:

- Create a minimal native Swift macOS application.
- Create a narrow, dark, translucent NSPanel.
- Host a simple sample reading view in the panel.
- Position it flush against the agreed top boundary.
- Centre it horizontally as an initial fallback.
- Keep it above ordinary windows without activating the app.
- Move the panel and restore its default position.
- Test focus retention with a real foreground application and during an actual video meeting.
- Record observed behaviour on the target Mac and macOS version.

The prototype is successful only when the focus and window behaviour is demonstrated on a real device. Full-screen and Spaces behaviour must be recorded separately rather than assumed.

## Architecture decisions and change control

The following are provisional architecture decisions:

- **TA-001:** Build a native macOS application using Swift.
- **TA-002:** Use AppKit for application/window lifecycle and NSPanel-based widget hosting.
- **TA-003:** Use SwiftUI for suitable view content hosted inside AppKit.
- **TA-004:** Keep reading logic independent from window and view code.
- **TA-005:** Store scripts and preferences locally for the initial release.

A decision becomes final only after its relevant prototype or implementation evidence has been recorded. Update this document when a decision changes; do not silently let implementation drift away from the documented direction.
