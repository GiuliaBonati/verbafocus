# User stories

| ID | As a... | I want to... | So that... |
| --- | --- | --- | --- |
| US-01 | Translator | Run continuous focus cycles | I can work without repeatedly restarting a timer |
| US-02 | Localization specialist | Record target words manually | I can measure productivity without text monitoring |
| US-03 | Freelance professional | Classify billable and non-billable time | I can understand how I spend working hours |
| US-04 | Project-based linguist | Associate sessions with projects and tasks | I can review work by assignment |
| US-05 | User | Correct or delete historical sessions | My reports remain accurate |
| US-06 | User | Archive completed projects | My active workspace stays organized |
| US-07 | User | Preserve history when deleting a project | I do not lose past productivity data |
| US-08 | User | Plan daily work and optional break activities | I can organize my day without sacrificing rest |
| US-09 | Freelancer | Configure client and project rates | I can estimate earnings from recorded work |

US-08 and US-09 are planned features.

## Acceptance examples
- Given an archived project, when configuring a new session, then it is excluded from active selectors.
- Given a project deletion with history preservation, when viewing history, then retained sessions display historical project and task labels.
- Given an active project timer, when requesting destructive project operations, then the operation is blocked.
- Given an internal management session, when saving, then target words are not required.
- Given a future hourly earnings estimate, when the timer is paused or on break, then estimated earnings do not increase.

These are requirements and acceptance scenarios, not a claim that every scenario has passed testing.
