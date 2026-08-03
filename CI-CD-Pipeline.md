# CI/CD Pipeline

## Overview

This project implements a Continuous Integration/Continuous Deployment (CI/CD) pipeline using **GitHub Actions**. The pipeline automates code validation, testing, and quality analysis for Salesforce components (Apex, LWC, Aura) and JavaScript.

The pipeline consists of two main workflows:

- **`CI`** - Runs on push to `master`
- **`CI on PR`** - Runs on Pull Requests

---

## Workflow: CI (Push to Master)

**File:** `.github/workflows/ci.yml`

Runs automatically on push to the `master` branch (except when the only changes are to `sfdx-project.json` or `README.md`). It can also be triggered manually via `workflow_dispatch`.

### CI Pipeline Jobs

#### 1. **format-lint-lwc-tests** 🧹

Validates JavaScript code quality and LWC components.

| Step                      | Description                                          |
| ------------------------- | ----------------------------------------------------- |
| **Checkout**              | Checks out the repository code                        |
| **Restore npm cache**     | Restores `node_modules` if it exists (speeds up runs) |
| **Install dependencies**  | Installs dependencies if there was no cache hit        |
| **Prettier formatting**   | Verifies code formatting with Prettier                 |
| **Lint LWC/Aura**         | Runs ESLint on LWC and Aura components                 |
| **Jest unit tests**       | Runs LWC unit tests with coverage                      |
| **Upload LWC coverage**   | Uploads the coverage report to Codecov (flag `LWC`)    |

#### 2. **developer-org-test** 🧪

Validates and runs Apex code tests against a Dev Hub-scratch org authentication.

| Step                       | Description                                                 |
| -------------------------- | ------------------------------------------------------------ |
| **Checkout**                | Checks out the code                                          |
| **Setup PMD**               | Installs the static analysis tool                             |
| **Apex PMD scan**           | Scans all Apex classes with the custom ruleset (`ruleset.xml`) |
| **Install Salesforce CLI**  | Installs the Salesforce CLI (`sf`)                             |
| **Populate auth file**      | Creates the auth file from the `DEVHUB_SFDX_URL` secret        |
| **Authenticate Dev**        | Authenticates against the Dev Hub                              |
| **Run Apex tests**          | Runs Apex tests with `sf apex test run -c -r human -d ./tests/apex -w 20` |
| **Delete coverage temp**    | Removes the coverage file Codecov cannot parse                |
| **Upload Apex coverage**    | Uploads the coverage report to Codecov (flag `Apex`)           |

**Dependency:** `format-lint-lwc-tests` must complete successfully first.

---

## Workflow: CI on PR (Pull Requests)

**File:** `.github/workflows/ci-pr.yml`

Runs when a Pull Request is opened, synchronized (new commits pushed), or reopened. It can also be triggered manually via `workflow_dispatch`.

### CI on PR Pipeline Jobs

#### 1. **add-labels** 🏷️

Automatically adds a label to the PR based on the branch's path prefix (the segment before the first `/`).

| Branch prefix   | Label added   |
| --------------- | ------------- |
| `enhancement/`   | `enhancement` |
| `module/`        | `module`      |
| `project/`       | `project`     |
| `dependencies/`  | `dependencies`|

**Example:** branch `enhancement/new-feature` → adds the `enhancement` label. Any other prefix is skipped (no label is added).

#### 2. **update-desc** 📝

Updates the PR description with the list of commits included in the PR. Depends on `add-labels`.

| Step                       | Description                                              |
| --------------------------- | ---------------------------------------------------------- |
| **Checkout**                 | Checks out the code                                          |
| **Update PR description**    | Uses the GitHub CLI (`gh`) to fetch the PR commits and rewrite the PR body with a formatted list |

**Output:** Replaces the PR body with a formatted commit list:

```
Commits in the PR:
- 📝 abc1234 Commit message
- 📝 def5678 Another commit
```

#### 3. **format-lint-lwc-tests** 🧹

Same job as in the `CI` workflow: validates JavaScript/LWC code (Prettier, ESLint, Jest, Codecov upload).

#### 4. **developer-org-test** 🧪

Same intent as in the `CI` workflow (Apex PMD scan, Dev Hub authentication, Apex tests, Codecov upload), but adapted for PR validation:

| Step                       | Description                                                                                       |
| --------------------------- | --------------------------------------------------------------------------------------------------- |
| **Apex PMD scan**            | Only runs if `.cls` files exist under `force-app/main/default/classes`; otherwise it is skipped     |
| **Run Apex tests**            | Uses `sf project deploy validate --source-dir force-app --results-dir ./tests/apex --coverage-formatters json -w 20`, and only runs if Apex classes exist |

**Dependency:** `format-lint-lwc-tests` must complete successfully first.

> **Note:** `ci-pr.yml` guards the PMD scan and Apex test steps with an existence check for `.cls` files, and uses `sf project deploy validate` (a source-deploy dry run) instead of the `sf apex test run` command used in `ci.yml`. This makes the PR pipeline usable on branches/PRs that don't touch Apex code.

---

## Requirements and Secrets

### Required Secrets

For the workflows to run successfully, configure these secrets in the repository:

| Secret             | Description                                    | How to obtain it                                    |
| ------------------- | ------------------------------------------------ | ------------------------------------------------------ |
| `DEVHUB_SFDX_URL`   | SFDX auth URL for the Dev Hub                    | `sf org display --json` (verbose) and store the `sfdxAuthUrl` value |
| `CODECOV_TOKEN`     | Token to upload coverage reports                  | [Codecov.io](https://codecov.io)                         |
| `GH_PAT`            | Personal Access Token used by `update-desc` to edit the PR body | Generated under GitHub Settings → Developer settings    |

### Environment Variables

- `GH_TOKEN`: Token for the GitHub CLI, set from `${{ secrets.GH_PAT }}` in `update-desc`
- `GITHUB_TOKEN`: Automatic token provided by GitHub Actions, used by `add-labels`

---

## Execution Flow

### On Push to Master

```
push to master
    ↓
[format-lint-lwc-tests]
    ├─ Prettier formatting
    ├─ Lint LWC/Aura
    ├─ Jest tests
    └─ Upload LWC coverage
    ↓
[developer-org-test]
    ├─ Apex PMD scan
    ├─ Apex tests (sf apex test run)
    └─ Upload Apex coverage
```

### On Pull Request

```
Pull Request opened / synchronized / reopened
    ↓
[add-labels]
    ├─ Reads the branch path prefix
    └─ Adds the matching label
    ↓
[update-desc]
    ├─ Fetches commits via gh CLI
    └─ Rewrites the PR description
    ↓
[format-lint-lwc-tests]
    └─ Same as in CI
    ↓
[developer-org-test]
    ├─ Apex PMD scan (skipped if no Apex classes)
    └─ Apex tests via sf project deploy validate (skipped if no Apex classes)
```

---

## Tools Used

### Code Analysis

| Tool         | Purpose                            | Configuration                                                 |
| ------------- | ------------------------------------ | ---------------------------------------------------------------- |
| **Prettier**  | Formats JavaScript and metadata files | `.prettierrc` / `.prettierignore`                                |
| **ESLint**    | Lints LWC/Aura JavaScript             | `force-app/main/default/lwc/.eslintrc.json`, `force-app/main/default/aura/.eslintrc.json` |
| **PMD**       | Static analysis for Apex              | `ruleset.xml`                                                    |

### Testing

| Tool                | Purpose                    |
| -------------------- | ----------------------------- |
| **Jest (sfdx-lwc-jest)** | LWC unit tests             |
| **Salesforce CLI**       | Apex tests / deploy validation |

### Coverage

- **Codecov.io** - Central repository for coverage reports
- Flags: `LWC` and `Apex` to keep the reports separate

---

## Monitoring and Debugging

### Viewing workflow logs

1. Go to the **Actions** tab in the repository
2. Select the workflow run
3. Click on the job to see its details
4. Expand individual steps to see logs

### Common Issues

#### ❌ "Missing DEVHUB_SFDX_URL secret"

- **Cause:** The secret is not configured (or the workflow is running from a fork, which doesn't have access to repository secrets)
- **Solution:** Add `DEVHUB_SFDX_URL` under Settings → Secrets and variables → Actions

#### ❌ "Cache not found"

- **Cause:** First run, or `package-lock.json` changed
- **Solution:** Expected — the cache will be generated on the next run

#### ❌ "No Apex classes found to scan" / Apex steps skipped in `ci-pr.yml`

- **Cause:** No `.cls` files under `force-app/main/default/classes`
- **Solution:** Expected behavior — not a critical error, the PMD scan and Apex tests are simply skipped for that PR

---

## Best Practices

### ✅ Branch Naming

- `enhancement/new-feature` → labeled as `enhancement`
- `module/component-refactor` → labeled as `module`
- `project/new-project` → labeled as `project`
- `dependencies/package-bump` → labeled as `dependencies`

### ✅ Commits

- Write descriptive commit messages
- They will automatically show up in the PR description

### ✅ Before Pushing

- Run locally: `npm run prettier:verify`
- Run locally: `npm run lint`
- Run locally: `npm run test:unit:coverage`

---

## References

- [GitHub Actions Documentation](https://docs.github.com/en/actions)
- [Salesforce CLI Documentation](https://developer.salesforce.com/docs/atlas.en-us.sfdx_cli_reference.meta/sfdx_cli_reference/)
- [PMD Documentation](https://pmd.github.io/)
- [Jest Documentation](https://jestjs.io/docs/getting-started)
- [Codecov Documentation](https://docs.codecov.io/)
