# Logical architecture

This is a conceptual architecture derived from product behavior and development reports. Physical schema, framework versions and implementation internals have not been independently inspected.

## Application layers

- Presentation: focus workspace, mini timer, projects and tasks, history, dashboard and settings.
- Application logic: timer transitions, session validation, billing classification, productivity calculations and data management.
- Persistence and authorization: Base44-managed records and reported owner-or-admin entity rules.

## Conceptual data model

```mermaid
erDiagram
    USER ||--o{ PROJECT : owns
    USER ||--o{ SESSION : records
    PROJECT ||--o{ TASK : contains
    PROJECT o|--o{ SESSION : associates
    TASK o|--o{ SESSION : associates
    USER ||--o{ ACTIVITY_CATEGORY : configures
    ACTIVITY_CATEGORY ||--o{ ACTIVITY_SUBCATEGORY : contains
```

The diagram represents logical relationships, not verified database table names or cardinality constraints.

## Session lifecycle

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Focus: Start
    Focus --> Break: Interval complete
    Break --> Focus: Break complete or skip
    Focus --> Paused: Pause
    Break --> Paused: Pause
    Paused --> Focus: Resume focus
    Paused --> Break: Resume break
    Focus --> Idle: Finish or discard
    Break --> Idle: Finish or discard
    Paused --> Idle: Finish or discard
```

A completed work session aggregates active time across focus intervals. Breaks and pauses are excluded. Historical labels and benchmark snapshots preserve context when related configuration changes.

## Derived metrics
- Productivity = target words / active hours, where applicable.
- Billable ratio = billable time / classified time.
- Project and dashboard totals derive from persisted sessions.

## Security
Anonymous access rejection was reported as tested. Cross-user isolation between ordinary accounts remains a release gate. The precise server implementation and concurrency guarantees are not independently verified.
