## CI Pipeline

This project uses **GitHub Actions** to run automated tests on every push.

### Workflow
- Trigger: `push`
- Environment: Ubuntu (GitHub-hosted runner)
- Python version: 3.11
- Test runner: `pytest`

### Status
✅ All tests pass automatically via CI

This ensures code quality and prevents broken changes from being merged.



