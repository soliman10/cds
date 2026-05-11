## 2024-05-11 - Command Injection in CI Scripts
**Location:** `scripts/ci/shouldRunVisreg.mjs` (Line 12) and `apps/mobile-app/scripts/utils/getAffectedRoutes.mjs` (Line 19)
**Exploit Vector:** Both scripts read the `BASE_BRANCH` environment variable (or `GITHUB_BASE_REF`) and interpolate it directly into a string that is then split by spaces and executed using `spawnSync` with `shell: true`. Because `shell: true` is enabled, an attacker who controls the branch name (e.g., via a malicious Pull Request where `GITHUB_BASE_REF` takes the branch name) can inject arbitrary shell commands.
**Severity:** CRITICAL
