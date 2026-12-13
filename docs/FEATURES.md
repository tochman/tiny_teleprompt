# Tiny Teleprompt — Features

Overview of all epics. Each epic lives in its own file under [features/](features/). Epics are organised by **product capability**, not by release. A release can contain stories from several epics.

| Epic | Topic | Status |
|------|-------|--------|
| [EPIC-00](features/epic-00-bug-fixes.md) | Bug fixes and regressions reported during use | Reserved |
| [EPIC-01](features/epic-01-teleprompter-widget.md) | Teleprompter Widget: position, dimensions, appearance and reading surface | 📋 Planned |
| [EPIC-02](features/epic-02-script-management.md) | Script Management: enter, open, edit and manage scripts | 📋 Planned |
| [EPIC-03](features/epic-03-reading-and-scrolling.md) | Reading & Scrolling: automatic scrolling, pace, position and playback controls | 📋 Planned |
| [EPIC-04](features/epic-04-keyboard-control.md) | Keyboard Control: shortcuts that work while another app is active | 📋 Planned |
| [EPIC-05](features/epic-05-macos-integration.md) | macOS Integration: floating window behaviour, screen handling and focus | 📋 Planned |
| [EPIC-06](features/epic-06-settings-and-preferences.md) | Settings & Preferences: personalisation and persistent preferences | 📋 Planned |
| [EPIC-07](features/epic-07-technical-foundation.md) | Technical Foundation: native application structure, panel architecture, reading engine, shortcuts, persistence and testing | 📋 Planned |

## Technical architecture

The current technical direction and its decision status are documented in [ARCHITECTURE.md](ARCHITECTURE.md). It distinguishes confirmed product requirements, proposed implementation choices and open technical questions. Proposed choices are not considered final until validated by a prototype or implementation evidence.

The testing layers, proposed tooling, CI approach and manual macOS validation process are documented in [TESTING.md](TESTING.md).

## SpecKit feature specifications

Specifications are created per substantial feature, not per epic. An epic may therefore
have several specifications, each covering one coherent user capability.

A specification normally covers one substantial user story. Closely related stories may
share one specification only when they have the same user outcome, design, dependencies
and implementation/verification scope. Independently deliverable stories require separate
specifications.

Every specification identifies its parent epic and the exact `US-XXYY` story IDs it covers.
Each covered story links back to the specification. The epic and story files remain the
canonical product backlog; `specs/` contains the detailed specification, plan and task list.

See [CLAUDE.md](../CLAUDE.md) for the full SpecKit workflow and scope rules, and
[the project constitution](../.specify/memory/constitution.md) for binding requirements.

## Story numbering

`US-XXYY`: `XX` = epic number, `YY` = story number within the epic.

Status markers: 📋 Planned, 🚧 In progress, ✅ Done. A story is marked done only after its acceptance criteria have been implemented and verified.

## Product principles

- The camera is the visual anchor. The reading surface should sit as close to it as the display layout allows.
- The widget is aligned to the top edge of the display with no intentional gap.
- The reading surface is narrow to reduce horizontal eye movement.
- Reading should not require the teleprompter to take keyboard focus away from the application being used.
- The default experience should be visually quiet and require minimal interaction while presenting.
- Voice-following and speech-paced scrolling are future ideas, not part of the initial release scope.

## Scope and decision status

The epics and stories capture the current product direction. Acceptance criteria describe intended observable behaviour; they do not prescribe an implementation framework or technology stack unless explicitly stated. Technical implementation direction is maintained separately in ARCHITECTURE.md.

Items identified as open questions in an epic must be resolved before the affected behaviour is treated as final. Candidate features are not automatically part of the MVP.

## Reserved epic

EPIC-00 is reserved exclusively for bug fixes, regressions and small corrective changes discovered during development or use. New product capabilities must be assigned to a functional epic.
