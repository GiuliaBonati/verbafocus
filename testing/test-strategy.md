# Test strategy

## Scope
Validate timer behavior, productivity metrics, project and session management, reporting, persistence and authorization before external beta.

## Method
Use synthetic projects, tasks and sessions. Record expected and actual behavior, distinguish PASS, FAIL, PARTIAL and NOT TESTED, and remove synthetic records after testing. Re-test affected workflows after fixes.

Evidence in this repository is based on reported Base44 acceptance tests and user observations, not an independent source-code audit.

## Release criteria
Resolve confirmed release-blocking defects, complete outstanding regression scenarios and demonstrate isolation between two ordinary user accounts before external beta.
