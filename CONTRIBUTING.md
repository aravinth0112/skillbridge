# Contributing to SkillBridge

Contributions to matching quality, API reliability, accessibility and documentation are welcome.

## Development workflow

1. Fork the repository and create a focused branch.
2. Follow the local setup instructions in [README.md](README.md).
3. Use synthetic student data only. Never commit real student records, credentials, or local databases.
4. Run `python -m pytest -v` before submitting changes.
5. Open a pull request describing the problem, approach, tests run and any limitations.

## Useful contributions

- Add boundary-case tests for weighted skill matching.
- Improve keyboard navigation and accessible labels in the dashboard.
- Document reproducible bugs with expected and actual behavior.
- Improve offline search fallback coverage.

Keep changes focused and disclose tests that could not be run. For security or privacy concerns, avoid posting sensitive details publicly.
