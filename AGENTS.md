## Commit messages

Commit messages follow Angular semantic-release conventions. Format: `<type>(<scope>): <subject>`.

`.releaserc` uses the Angular preset and releases from `main`. The release job runs semantic-release on `main` when `RELEASE_ENABLED` is `true`, the commit message does not contain `skip ci`, and the push changes `com.developer.nefarious.zjoule.feature`, `com.developer.nefarious.zjoule.plugin`, `com.developer.nefarious.zjoule.test`, or `com.developer.nefarious.zjoule.updatesite`. Commit types drive the version: `feat` bumps minor, `fix` and `perf` bump patch, and a `BREAKING CHANGE:` footer bumps major. The Angular preset does not treat `type!:` as breaking. Other types do not release. A revert bumps patch only when the message includes `This reverts commit <hash>`; `revert: <original header>` does not.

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
