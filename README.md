<div align="center">
  <img src="assets/verbafocus-logo.svg" alt="VerbaFocus logo" width="104" />

  <h1>VerbaFocus</h1>
  <p><strong>Make every word count.</strong></p>
  <p>A productivity and time-tracking application for translators, localization specialists and language professionals.</p>
  <img src="https://img.shields.io/badge/Status-Private%20alpha-063B54?style=flat-square" alt="Private alpha" />
  <img src="https://img.shields.io/badge/Built%20with-Base44-BFCFBB?style=flat-square" alt="Built with Base44" />
  <img src="https://img.shields.io/badge/Portfolio-VerbaLab-063B54?style=flat-square" alt="VerbaLab portfolio" />
  <p><a href="#product-preview">Product preview</a> · <a href="#implemented-features">Features</a> · <a href="#roadmap">Roadmap</a> · <a href="#development-approach">Development</a> · <a href="#quality-and-privacy">Quality &amp; privacy</a></p>
</div>

---


## Product preview

*Private alpha — actual application screenshots captured during development.*

### Focus & productivity

![Focus workspace](screenshots/01-focus-workspace.png)

Configure focus duration, work mode and personalized target-word goals.

<table>
<tr><td width="70%"><img src="screenshots/02-active-session.png" alt="Active focus session"/></td><td width="30%"><img src="screenshots/03-mini-timer.png" alt="Standalone mini timer"/></td></tr>
<tr><td>Active session with cumulative word tracking.</td><td>Standalone mini timer with quick word-count controls.</td></tr>
</table>

### Project & workflow management

![Projects and tasks](screenshots/04-projects-and-tasks.png)

Organize assignments and track project-level activity.

![Session history](screenshots/05-session-history.png)

Review saved sessions, filter records and export CSV reports.

![Internal management](screenshots/06-internal-management.png)

Track time spent on internal activities without requiring word counts or language pairs.

### Analytics & reporting

![Dashboard in light mode](screenshots/09-dashboard-light-mode.png)

Review active time, service-specific productivity and billing classification. The screenshot also demonstrates the light theme.

### Personalization

![General settings](screenshots/07-general-settings.png)

Configure focus defaults, milestones, appearance and data export.

![Audio and benchmarks](screenshots/08-audio-and-benchmarks.png)

Customize audio cues and personal language-pair productivity benchmarks.

[Browse all screenshots](screenshots/)

## Why VerbaFocus?

Generic productivity tools rarely distinguish translation, post-editing, revision and internal freelance operations. VerbaFocus brings focused work, language-specific productivity benchmarks and billable time tracking into one workspace.

## Implemented features

- Continuous Pomodoro focus and break cycles, with pause and resume.
- Standalone mini timer and synchronized session state.
- Manual target-word tracking and personalized productivity benchmarks.
- Translation, post-editing, revision, hourly work and internal management modes.
- Project and task management.
- Billable, non-billable and unclassified time tracking.
- Session history, dashboard and CSV export.
- Configurable audio notifications.
- Session editing and individual or bulk deletion.
- Project archiving, restoration, deletion and statistics reset (final validation ongoing).

## Roadmap

| Milestone | Status |
| --- | --- |
| Continuous timer | Implemented |
| Audio notifications | Implemented |
| Internal management | Implemented |
| Data management | In progress |
| Daily and break planners | Planned |
| Daily review and private beta | Planned |
| VerbaFocus Pro | Planned |

The planned Pro edition will introduce client and project rates, estimated earnings in real time, optional earnings milestones and financial reports. These features are not currently available.

See the full [product roadmap](ROADMAP.md) and [development changelog](CHANGELOG.md) for sprint-level progress and validation notes.

## Development approach

VerbaFocus is being developed with Base44 using AI-assisted development, iterative requirements engineering, acceptance testing and synthetic test data. The project emphasizes localization-specific workflows, historical data integrity and clear separation between productivity metrics and billing metrics.

## Technical documentation

| Document | Scope |
| --- | --- |
| [Product requirements](docs/product-requirements.md) | Functional requirements and business rules |
| [Logical architecture](docs/architecture.md) | Conceptual data model and session lifecycle |
| [User stories](docs/user-stories.md) | User needs and acceptance scenarios |
| [Free vs Pro](docs/free-vs-pro.md) | Planned edition differentiation |
| [Development methodology](docs/development-methodology.md) | AI-assisted development and quality practices |

## Testing and quality assurance

| Document | Scope |
| --- | --- |
| [Test strategy](testing/test-strategy.md) | Test methodology and release criteria |
| [Acceptance tests](testing/acceptance-tests.md) | Reported functional validation results |
| [Bug tracker](testing/bug-tracker.md) | Reported defects and resolutions |
| [Security checklist](testing/security-checklist.md) | Authorization and release gates |
| [Regression checklist](testing/regression-checklist.md) | Pending and recurring validation scenarios |

## Quality and privacy

The application is still in private alpha. Functional validation is ongoing, and cross-user authorization testing remains a release prerequisite. Word counts are entered manually; the application is not designed to monitor text in other applications.

## About this repository

This is a documentation-first portfolio repository. Application source code is not currently included. Screenshots, development notes and a case study will be added progressively. No confidential client or employer data will be published.

Created by Giulia Bonati as part of VerbaLab.
