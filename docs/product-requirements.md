# Product requirements

## Purpose
Provide a focused workspace for translators and localization professionals to track active work, productivity and billable time without monitoring their text or keystrokes.

## Functional requirements
| ID | Requirement | Status |
| --- | --- | --- |
| FR-01 | Continuous focus and break cycles; pause and resume | Implemented |
| FR-02 | Synchronized standalone mini timer | Implemented |
| FR-03 | Manual target-word counts and personal benchmarks | Implemented |
| FR-04 | Translation, post-editing, revision, hourly work and internal management modes | Implemented |
| FR-05 | Projects, tasks and historical session reporting | Implemented |
| FR-06 | Independent billing classification; missing historical classification remains unclassified | Implemented |
| FR-07 | Session editing, deletion and filtered bulk deletion | Functionally validated |
| FR-08 | Project archive, restore, deletion and statistics reset | Final validation pending |
| FR-09 | Workspace export and destructive data management | Planned |
| FR-10 | Daily planner, break planner and daily review | Planned |
| FR-11 | Client rates and estimated earnings | Planned Pro |

## Business rules
- Active work time excludes breaks and pauses.
- Internal management is time-based and does not require words or language pairs.
- Billable ratio excludes unclassified time from its denominator; no classified time means not applicable.
- Historical labels and benchmark snapshots must remain meaningful after configuration changes.
- Destructive operations require explicit confirmation; project deletion defaults to preserving session history.
- Productivity target words and future billable words must remain distinct.

## Non-functional requirements
Protect private records at the authorization layer, preserve data integrity, support responsive dark and light interfaces, and provide clear error feedback. External beta requires cross-user authorization testing.

This document reflects current product requirements and reported implementation, not independently audited source code.
