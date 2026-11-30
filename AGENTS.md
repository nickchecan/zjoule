## Commit messages

Commit messages follow Angular semantic-release conventions, even when semantic-release isn't set up. Format: `<type>(<scope>): <subject>`.

Types:

- `feat`: a new feature.
- `fix`: a bug fix.
- `perf`: a performance improvement.
- `refactor`: restructuring or cleaning up internal code without fixing a bug or adding external functionality.
- `docs`: changes only to documentation, READMEs or code comments.
- `test`: adding missing tests or correcting existing unit or integration tests.
- `build`: build scripts, bundlers or external dependencies (for example package.json or Dockerfiles).
- `ci`: CI/CD config and workflow scripts (for example GitHub Actions).
- `chore`: routine maintenance, tooling configs or auxiliary tasks that don't touch production code or tests.
- `style`: formatting that doesn't affect execution (whitespace, lint fixes, semicolons).
- `revert`: reverting a previous commit, written as `revert: <original header>`.

Example: `fix(entry): pass dayKeys resolver to EntryRecordMapper`.
