# Bug tracker

Reported defects and fixes. Local tracking IDs are documentation identifiers, not GitHub issue numbers.

| ID | Symptom | Reported cause or finding | Resolution | Status |
| --- | --- | --- | --- | --- |
| VF-BUG-001 | Duplicate activity categories | Administrator-visible records from multiple owners appeared in selectors | Scope selector display to current owner | Resolved in reported tests |
| VF-BUG-002 | Mini timer showed no project for internal work | Internal activity context was not displayed appropriately | Show category, subcategory and activity | Resolved in reported tests |
| VF-BUG-003 | Category rename did not persist | Blur event did not reliably reach save handler | Explicit Save/Cancel and validation | Resolved; 12 reported acceptance checks passed |
| VF-BUG-004 | Historical task label lost during session editing | Task label existed without task ID | Preserve historical label | Resolved in reported tests |

Outstanding validation scenarios are tracked separately and are not confirmed defects.
