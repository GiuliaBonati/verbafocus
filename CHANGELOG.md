# Changelog

Development milestones for VerbaFocus. These entries describe private-alpha development, not public software releases. Validation status reflects reported development and acceptance tests.

## 2026-12-11 — Project management

### Added
- Project archiving and restoration, with active and archived filters.
- Project deletion with explicit options to preserve or remove session history.
- Project statistics reset, preserving project and task configuration.
- Typed confirmations for destructive actions and active-session protection.

### Validation
- Project totals, historical labels, record preservation and reload persistence verified in synthetic tests.
- Final checks remain for restored project selection, dashboard recalculation, CSV export and active-session protection scenarios.

## 2026-12-11 — Session management

### Added
- Historical session editing, individual deletion and filtered bulk deletion.
- Validation of session fields and recalculation of derived statistics.

### Fixed
- Historical task labels without a task ID are preserved during editing.

### Validation
- Functional validation completed, including reload persistence, billing statistics, project statistics after deletion and anonymous access rejection.
- Cross-user authorization with two ordinary accounts remains untested.

## 2026-12-09 — Internal management

### Added
- Time-based internal management mode with configurable activity categories and subcategories.
- Billable, non-billable and unclassified time reporting.
- Historical activity labels and category archiving.

### Fixed
- Duplicate category display caused by administrator-visible records.
- Category rename persistence through explicit save and cancel controls.
- Internal management activity display in the mini timer.

## 2026-12-06 to 2026-12-07 — Sounds and notifications

### Added
- Configurable focus, break and goal achievement audio cues.
- Volume controls, sound previews and silent mode.
- Shared notification handling across timer windows.

### Validation
- Additional cross-window audio checks remain in the regression backlog.

## 2026-12-04 to 2026-12-06 — Continuous Pomodoro cycle

### Added
- Automatic focus-to-break and break-to-focus transitions.
- Continuous work sessions with cumulative active time, target words and Pomodoro counts.
- Pause and resume handling, with breaks and pauses excluded from active work time.
- Synchronized mini timer.

## Earlier alpha foundation

- Translation, post-editing, revision and hourly work modes.
- Manual target-word tracking and personalized productivity benchmarks.
- Projects, tasks, session history, dashboard and CSV export.

## Security and release notes

External beta remains gated on cross-user authorization testing and outstanding regression checks. Public portfolio examples will use synthetic data only.
