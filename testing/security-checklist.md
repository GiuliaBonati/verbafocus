# Security checklist

## Before external beta
- [x] Anonymous session read/edit/delete rejection reported in synthetic test.
- [ ] Verify ordinary account A cannot read, edit or delete account B's records.
- [ ] Verify project, task, category and session ownership enforcement across direct requests.
- [ ] Verify bulk deletion and workspace reset cannot affect another owner's records.
- [ ] Verify historical record preservation and active-session protection.
- [ ] Review public screenshots and documentation for private information.
- [ ] Verify paid feature authorization before Pro launch.

Reported owner-or-admin rules and client-side filtering do not establish cross-user isolation by themselves. This checklist is not a security certification or penetration test.
