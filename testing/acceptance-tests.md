# Acceptance test register

Checkpoint: 2026-12-11. Results below summarize reported development tests.

| ID | Scenario | Status | Reported evidence |
| --- | --- | --- | --- |
| AT-01 | Continuous focus/break transition | PASS | Session context and cumulative words retained |
| AT-02 | Pause exclusion | PASS | Paused interval excluded from active work |
| AT-03 | Mini timer synchronization | PASS | State synchronized in reported transition tests |
| AT-04 | Single session persistence | PASS | One record saved in accelerated cycle test |
| AT-05 | Audio cues | PARTIAL | Instrumented checks passed; cross-window checks outstanding |
| AT-06 | Internal activity rename | PASS | Save, reload and historical label preservation |
| AT-07 | Billing classification | PASS | Classified ratio and unclassified exclusion tested |
| AT-08 | Edit historical session | PASS | Duration, words and classification persisted |
| AT-09 | Filtered bulk deletion | PASS | Only selected records removed |
| AT-10 | Project totals after session deletion | PASS | Synthetic totals changed from 90 min/1700 words to 30 min/500 words and persisted |
| AT-11 | Archive project | PASS | Excluded from new session selection; history retained |
| AT-12 | Restore project | PARTIAL | Active status reported; Focus selector reappearance not directly confirmed |
| AT-13 | Delete project preserving history | PASS | Historical labels retained and obsolete references cleared |
| AT-14 | Delete project with sessions | PASS | Associated records removed; unrelated records retained |
| AT-15 | Reset project statistics | PASS | Sessions removed; project and tasks retained |
| AT-16 | Dashboard after project deletion/reset | NOT TESTED | Separate dashboard verification pending |
| AT-17 | CSV export after history-preserving deletion | NOT TESTED | Actual exported file not captured |
| AT-18 | Active project destructive-action protection | PARTIAL | Archive/delete blocked; reset and mini timer checks pending |
| AT-19 | Anonymous session access | PASS | Unauthenticated read/edit/delete rejected in reported test |
| AT-20 | Cross-user authorization | NOT TESTED | Two ordinary accounts required |

PASS applies only to the stated scenario and evidence, not all variants.
