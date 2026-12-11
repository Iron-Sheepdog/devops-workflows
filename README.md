# 🛠️ DevOps Workflows

Centralized repository for **shared GitHub Actions workflows** used across the Iron Sheepdog organization.

Instead of duplicating CI/CD logic in every application repository, common automation lives here as [reusable workflows](https://docs.github.com/en/actions/using-workflows/reusing-workflows) that any repo in the org can call with a single `uses:` reference.

## 📋 Available Workflows

| Workflow                         | File                                                                           | Description                                                                                                                                                                                                                                                                                                                                                               |
| -------------------------------- | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Deterministic Security Scans** | [`.github/workflows/security-scans.yml`](.github/workflows/security-scans.yml) | Runs [Gitleaks](https://github.com/gitleaks/gitleaks) (hardcoded-secret detection — the PR's own commits on a pull request, the full history otherwise) and [Trivy](https://github.com/aquasecurity/trivy) (dependency CVE scanning) and [Semgrep](https://github.com/semgrep/semgrep) (static analysis of our own code for injection and input-validation flaws) in parallel. Hard, repeatable baselines for problems LLMs are unreliable at. |
| **Gemini Code Review**           | [`.github/workflows/gemini-review.yml`](.github/workflows/gemini-review.yml)   | Runs an automated code review on pull requests using the official [`google-github-actions/run-gemini-cli`](https://github.com/google-github-actions/run-gemini-cli) action and the [code-review extension](https://github.com/gemini-cli-extensions/code-review). Findings are posted as inline PR review comments plus a summary, with severity levels (Critical → Low). |
| **PR Title Lint**                | [`.github/workflows/pr-title-lint.yml`](.github/workflows/pr-title-lint.yml)   | Validates that the PR title is a Conventional Commit message. Needed by any repo that squash-merges with `squash_merge_commit_title: PR_TITLE`, since the PR title is what lands on `main` and what release-please parses for the next version bump.                                                                                                                      |

## 🚀 Usage — Hybrid Guardrails (recommended)

Run the deterministic security baseline first, and only spend an AI review on PRs that clear it. This is the **recommended default** for every repo: it pairs the hard, repeatable checks (Gitleaks, Trivy and Semgrep) with the more exploratory Gemini code review, without wasting an AI pass on a PR that fails the baseline.

> [!NOTE]
> We run the **Gitleaks CLI binary** directly rather than `gitleaks/gitleaks-action`, because that action requires a **paid license** to scan repositories owned by an organization. The Trivy action is **pinned to a commit SHA** — `trivy-action` has been the target of supply-chain attacks via mutable tags, so never pin it to `@master` or a version tag. Semgrep runs the free Community Edition from its official image, pinned by digest for the same reason.

### Prerequisites

Both halves of this pipeline are keyless — no secrets or API keys to provision:

- **Security scans** need no authentication at all.
- **Gemini review** authenticates via Vertex AI over Workload Identity Federation (WIF). The calling workflow just needs to grant `id-token: write` (for the WIF OIDC token) plus `pull-requests: write` and `issues: write` (so the review can be posted to the pull request).

In your application repository, create `.github/workflows/pr-quality.yml` with the following content:

```yaml
name: PR Quality Guardrails

on:
  pull_request:
    types: [opened, synchronize, reopened]

permissions:
  contents: read
  issues: write
  pull-requests: write
  id-token: write # Needed for Workload Identity Federation

jobs:
  security-baseline:
    uses: Iron-Sheepdog/devops-workflows/.github/workflows/security-scans.yml@v2

  gemini-review:
    needs: security-baseline # Only run the AI review if the deterministic checks pass.
    uses: Iron-Sheepdog/devops-workflows/.github/workflows/gemini-review.yml@v2
```

### Excluding automated PRs

If your repository uses tools like [release-please](https://github.com/googleapis/release-please) or Dependabot, you likely want to skip the AI review on those machine-generated PRs. Add an `if` condition to the job:

```yaml
jobs:
  security-baseline:
    uses: Iron-Sheepdog/devops-workflows/.github/workflows/security-scans.yml@v2

  gemini-review:
    needs: security-baseline
    # Skip release-please version-bump PRs
    if: "!startsWith(github.head_ref, 'release-please--')"
    uses: Iron-Sheepdog/devops-workflows/.github/workflows/gemini-review.yml@v2
```

For Dependabot, use `github.actor != 'dependabot[bot]'`. Both conditions can be combined with `&&`.

### Optional inputs — Gemini Code Review

| Input                            | Default             | Description                                                                                                                                                                                                                                                  |
| -------------------------------- | ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `additional_context`             | _(empty)_           | Extra instructions for the review (e.g. `"Focus on security vulnerabilities"`).                                                                                                                                                                              |
| `gemini_model`                   | `gemini-4-neon`     | Gemini model used for the review.                                                                                                                                                                                                                            |
| `use_followup_model`             | `false`             | Review with `followup_gemini_model` every time after a PR's first review, from a push or the `rerun_label` label. The first review still uses `gemini_model`. See [Cheaper re-reviews](#cheaper-re-reviews).                                                 |
| `followup_gemini_model`          | `gemini-3.8-flash`  | Cheaper model for re-reviews, used only when `use_followup_model` is `true`.                                                                                                                                                                                 |
| `upload_artifacts`               | `false`             | Upload the Gemini CLI's `stdout.log`, `stderr.log`, and `telemetry.log` as a workflow artifact (`gemini-output`) for diagnostics.                                                                                                                            |
| `gemini_debug`                   | `false`             | Enable Gemini CLI debug logging and stream responses to the job log. May expose sensitive content; turn on only when diagnosing issues.                                                                                                                      |
| `gemini_cli_version`             | `0.69.0`            | Gemini CLI version to install. Pinned because 0.70.0 fails to install the code-review extension (`Use of "GIT_CONFIG_SYSTEM" is not permitted without enabling allowUnsafeConfigPaths`, from its simple-git v4 upgrade). Set `latest` to opt out of the pin. |
| `max_session_turns`              | `100`               | Model turns before the review stops with `FatalTurnLimitedError`. The prompt tells the model this budget. See [Large pull requests](#large-pull-requests).                                                                                                   |
| `timeout_minutes`                | `15`                | Wall-clock minutes before the review job is cancelled. The Gemini step gets two minutes less, so a review that runs long still posts its drafted comments as a partial review. On a 38-file, 7,400-line PR the review job took up to 11 minutes in testing.  |
| `gcp_project_id`                 | `iron-sheepdog-dev` | GCP project the review authenticates against via Workload Identity Federation. Use `isd-ai-innovation` for internal OpEx/analyst repos.                                                                                                                      |
| `gcp_location`                   | `global`            | GCP location for Vertex AI inference. `gemini-4-argon` isn't served on regional endpoints like `us-central1`, so keep `global`.                                                                                                                              |
| `gcp_workload_identity_provider` | _(empty)_           | Overrides the WIF provider to impersonate. Falls back to the caller's `VERTEX_WIF_PROVIDER` repository/organization variable if omitted.                                                                                                                     |
| `gcp_service_account`            | _(empty)_           | Overrides the service account to impersonate. Falls back to the caller's `VERTEX_REVIEW_SA` repository/organization variable if omitted.                                                                                                                     |
| `review_once`                    | `false`             | Review a pull request only until it has a submitted Gemini review; later pushes skip it. Adding `rerun_label` still runs a review. See [Reviewing once, re-reviewing on request](#reviewing-once-re-reviewing-on-request).                                   |
| `rerun_label`                    | `gemini-review`     | Label that asks for a review when added to the pull request. The workflow removes it when the run starts, so it can be added again.                                                                                                                          |
| `hide_previous_reviews`          | `true`              | After a review is submitted, hide the earlier Gemini review summaries on the PR as outdated, so only the newest shows expanded. Inline threads stay as they are.                                                                                             |

Pass them via `with:` in the calling job:

```yaml
jobs:
  gemini-review:
    uses: Iron-Sheepdog/devops-workflows/.github/workflows/gemini-review.yml@v2
    with:
      additional_context: Focus on Firestore security rules and query efficiency.
```

### Optional inputs — Security Scans

| Input                   | Default         | Description                                                                  |
| ----------------------- | --------------- | ---------------------------------------------------------------------------- |
| `severity`              | `CRITICAL,HIGH` | Comma-separated Trivy severities to report.                                  |
| `trivy_exit_code`       | `"0"`           | Trivy exit code on findings. `"0"` = report-only; `"1"` = fail the build.    |
| `gitleaks_exit_code`    | `"1"`           | Gitleaks exit code on findings. `"1"` = fail the build; `"0"` = report-only. |
| `scan_ref`              | `.`             | Filesystem path Trivy scans.                                                 |
| `node_version`          | `22.x`          | Node version used for environment context.                                   |
| `run_gitleaks`          | `true`          | Toggle the Gitleaks job.                                                     |
| `run_trivy`             | `true`          | Toggle the Trivy job.                                                        |
| `gitleaks_full_history` | `false`         | Scan the whole history even on a pull request. Non-PR events always do.      |
| `run_semgrep`           | `true`          | Toggle the Semgrep job.                                                      |
| `semgrep_config`        | `p/javascript p/typescript p/react p/nodejsscan p/secrets` | Space-separated Semgrep rulesets: registry names (`p/python`, `p/terraform`) or rule files in your repo. |
| `semgrep_exit_code`     | `"0"`           | Semgrep exit code on findings. `"0"` = report-only; `"1"` = fail the build.  |
| `semgrep_full_scan`     | `false`         | Report every finding in the repo even on a pull request. Non-PR events always do. |

### What Gitleaks scans

On a `pull_request` event, Gitleaks scans **only the commits the PR adds** (`merge-base..head`, merges excluded). Every other event — `schedule`, `push`, `workflow_dispatch` — scans the full history, and a PR can opt into that with `gitleaks_full_history: true`.

The reason is cost versus what the check actually tells you. On `react-app` (~30k commits reachable from GitHub refs) the full scan takes **8m24s** against a 10-minute timeout, and re-proves a fact about commits the PR never touched. Worse, a hit on an old commit blocks an author who cannot act on it: remediating a committed secret means rotating the credential and rewriting history, not editing the PR. Scoped to the PR's own commits the same scan takes well under a second, while still catching a secret that was added and then deleted within the branch — which a working-tree scan would miss.

Full-history scanning keeps its own value, since newer Gitleaks releases ship rules that catch secrets older versions missed. That belongs on a schedule against the default branch, reporting to whoever owns security, rather than on the critical path of every pull request.

> [!TIP]
> GitHub's native [secret scanning with push protection](https://docs.github.com/en/code-security/secret-scanning/introduction/about-push-protection) is the stronger control where it is available, because it rejects the push before the secret ever enters history. Treat this job as the second layer, not the only one.

### What Semgrep scans

Semgrep looks at our own source code for insecure patterns: injection, path traversal, unsafe regexes, hardcoded credentials and similar. That's the gap Gitleaks (secrets in history) and Trivy (known CVEs in dependencies) leave open, and the evidence the SOC 2 Input Validation control asks for. It runs the free Community Edition CLI with community rulesets, with no Semgrep account and no token. Set `semgrep_config` for a repo that isn't JavaScript or TypeScript, for example `p/python` or `p/terraform`.

On a `pull_request` event it reports **only the findings the PR introduces**: Semgrep scans the PR and compares it with the merge base (`--baseline-commit`), so an old finding never shows up on someone else's PR. Every other event scans the whole repo, and a PR can opt into that with `semgrep_full_scan: true`.

Results don't go to GitHub's Security tab, because uploading SARIF to code scanning needs paid GitHub Code Security on private repos. Instead:

- **Job summary:** each run's summary page lists the findings, most severe first, with links to the code.
- **Artifact:** `semgrep-results` holds the full `semgrep.sarif` and `semgrep.json`.

It is report-only by default (`semgrep_exit_code: "0"`): findings don't fail the build, but a broken scan (a ruleset that won't download, a bad config) still does. To mark a false positive, add `// nosemgrep: <rule id>` with the reason on the flagged line. To skip generated or vendored files, add a [`.semgrepignore`](https://semgrep.dev/docs/ignoring-files-folders-code) at the repo root.

#### Weekly full scan

Scheduled runs only happen on the default branch, so each repo adds its own small caller. This one scans the whole repo every Monday and can be started by hand from the Actions tab:

```yaml
name: Semgrep weekly scan

on:
  schedule:
    - cron: '0 9 * * 1' # Mondays 09:00 UTC
  workflow_dispatch:

permissions:
  contents: read

jobs:
  semgrep:
    uses: Iron-Sheepdog/devops-workflows/.github/workflows/security-scans.yml@v2
    with:
      run_gitleaks: false
      run_trivy: false
```

### How the Gemini review works

1. A pull request is opened or updated in your repository.
2. Your workflow calls the reusable `gemini-review.yml` workflow in this repo. Authentication is handled transparently via Workload Identity Federation — nothing to configure on the caller side beyond the `id-token: write` permission.
3. The workflow checks out the code, saves the PR's description, existing review threads and diff, and runs the official [`google-github-actions/run-gemini-cli`](https://github.com/google-github-actions/run-gemini-cli) action with a prompt that includes them. The model uses the `code-review-commons` skill from the [`code-review` extension](https://github.com/gemini-cli-extensions/code-review) to review security, performance, reliability, maintainability, and functionality, and posts through the GitHub MCP server. See [Large pull requests](#large-pull-requests) for why the workflow builds its own prompt instead of running the extension's `/pr-code-review` command.
4. Findings are posted back to the pull request as inline review comments plus a summary, with severity levels (Critical → Low). The workflow ends each summary with a small "Reviewed with `<model>`" line, so every review says which model wrote it.
5. When a pull request has no issues worth raising as inline comments, the review summary ends with a final `LGTM :+1:` line as a sign-off. This is steered via the review prompt (the review is always submitted as a `COMMENT`-type review, so this is a tidy comment rather than a GitHub "Approved" status), and is layered on top of any `additional_context` you pass.

### Converging across review rounds

Because every push re-runs the full review with no built-in memory of prior rounds, the workflow
bakes in standing process rules (layered on top of any `additional_context` you pass) so repeated
pushes converge on "done" instead of resurfacing an endless stream of new nits:

- **Thread-aware dedup** — the prompt lists the existing PR review threads (including resolved
  ones) and the review won't re-post a duplicate. The GitHub MCP server has no tool for
  replying on an existing thread, so a declined suggestion that comes back with new evidence is
  raised in the summary, pointing at the file and line, rather than as a new thread.
- **Summary marker** — each review summary starts with a `<!-- gemini-review-summary -->` marker
  line. Each round still posts a new summary: the MCP server can't edit an earlier one, and asking
  the model to try sent it looking for tools it doesn't have. Instead, the last step of the job
  hides every earlier summary as _outdated_ (GitHub's `minimizeComment`), so only the newest one
  shows expanded. Hidden summaries can be expanded or unhidden from the PR page, and their inline
  threads aren't touched. Set `hide_previous_reviews: false` to keep them all expanded.
- **Severity floor for inline threads** — only `MEDIUM` and above get inline review threads; `LOW`
  observations are folded into the summary as a bullet list instead of opening a new thread.
- **Convergence rule** — if the diff since the last review only addresses prior feedback and all
  threads are resolved, the review refreshes the summary with the `LGTM :+1:` sign-off rather than
  hunting for new nits.

These are prompt-level instructions honored on a best-effort basis by the model, not
deterministically enforced — expect a few rounds of drift on any given PR. See
[issue #22](https://github.com/Iron-Sheepdog/devops-workflows/issues/22) for the full rationale and
follow-up ideas (e.g. incremental re-review of only the delta since the last reviewed commit).

### Reviewing once, re-reviewing on request

Every review reads the whole pull request, so re-reviewing on each push multiplies the Vertex AI
token cost of a long-lived PR. One `internal_app` release PR took 32 reviews over two days. With
`review_once: true` a pull request is reviewed until it has a submitted Gemini review, and after
that only when someone adds the `rerun_label` label (`gemini-review` by default):

- **"Reviewed" means a submitted review whose body has the `<!-- gemini-review-summary -->`
  marker**, written by a bot. Partial reviews count too, so a review that keeps stopping early
  doesn't repeat on every push. If the reviews can't be listed, the run reviews anyway.
- **The PR is reviewed on the first run that reaches the review**, not only on `opened`. A caller
  that reviews only after its checks pass still gets a review on the first green push.
- **The label is removed when the run starts**, so adding it again asks for another review.
  Adding it is limited to people with triage access or higher. Create the label in your repo
  first (`gh label create gemini-review`).
- **A label run doesn't wait for the caller's other jobs.** It is a separate run, started by a
  person who asked for it.

The caller has to trigger on `labeled`, and the decision runs in a small `Decide whether to review`
job before the review. Put the label trigger in its own workflow when your main CI workflow does
more than review, so adding a label doesn't re-run CI or cancel a run in progress. For a CI
workflow that reviews after its checks pass, as `react-app` does:

```yaml
# .github/workflows/ci.yml: the first review, after the checks pass
jobs:
  gemini-review:
    needs: [build-and-test, e2e]
    uses: Iron-Sheepdog/devops-workflows/.github/workflows/gemini-review.yml@v2
    with:
      review_once: true
```

```yaml
# .github/workflows/gemini-rereview.yml: a review whenever someone adds the label
name: Gemini Re-review

on:
  pull_request:
    types: [labeled]

permissions:
  contents: read
  issues: write
  pull-requests: write
  id-token: write

jobs:
  gemini-review:
    if: github.event.label.name == 'gemini-review' && github.event.pull_request.head.repo.full_name == github.repository
    uses: Iron-Sheepdog/devops-workflows/.github/workflows/gemini-review.yml@v2
    with:
      review_once: true
```

Pass the same `with:` inputs in both callers (`timeout_minutes`, `max_session_turns`,
`additional_context` and so on), so a label review runs like the first one.

### Cheaper re-reviews

The first review of a pull request finds most of what a review will find; later rounds mostly
check the fixes. Set `use_followup_model: true` and every review after the first uses
`followup_gemini_model` (`gemini-3.8-flash` by default), whether a push or the `rerun_label` label
asks for it. The first review, and any run that can't tell whether the PR was reviewed before, uses
`gemini_model`:

```yaml
jobs:
  gemini-review:
    uses: Iron-Sheepdog/devops-workflows/.github/workflows/gemini-review.yml@v2
    with:
      use_followup_model: true
      # followup_gemini_model: gemini-3.8-flash  # the default; set it to use another model
```

- **"Reviewed before" is the same test as `review_once`'s**: a submitted bot review with the summary
  marker, partial reviews included.
- **It works with or without `review_once`.** Without it, every push after the first review uses the
  cheaper model. With it, only label re-reviews run, and they use the cheaper model.
- **A different base model also has its own Vertex AI per-minute quota**, so re-reviews no longer
  compete with first reviews for the `gemini_model` quota.
- **Each review says which model wrote it.** The workflow appends "Reviewed with `<model>`, the
  follow-up model for re-reviews" to the summary on the pull request (and the gate's step summary
  records it too).
- **Check the model's lifecycle before you change it.** `gemini-3.8-flash` is GA on Vertex AI's
  `global` endpoint and retires on Sep 2, 2027 or later
  ([model versions](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/learn/model-versions));
  a retired model fails every re-review, so move the default before then.

### Large pull requests

A review stops with `FatalTurnLimitedError` when it uses up `max_session_turns`. Large PRs used to
hit that limit because most of their turns went to fetching and re-fetching the diff, and to tool
calls that could not work in this job. The workflow now prevents that:

- **The pull request is in the prompt.** Gemini CLI cuts any MCP result over 40,000 characters to
  its first and last parts. It also keeps only the newest ~50,000 tokens of tool output in context
  and replaces older results with a short stub, and that budget can't be changed from settings. On
  a large PR the model read the diff, lost it a few turns later, and spent most of its turns
  re-reading changed files. Now a step saves the PR's description, its existing review threads and
  its diff under `.pr-review/`. The prompt references them as `@path`, which Gemini CLI inlines
  into the prompt itself, and the prompt is never masked. The extension's `/pr-code-review` command
  fetches the diff with a tool call, so the workflow builds its own prompt and keeps the
  extension's `code-review-commons` skill for the review criteria.
- **Very large diffs are read in parts.** The diff is saved in parts of at most 1,500 lines. Over
  500,000 characters (~125k tokens), the parts stay on disk and the model reads them one per turn,
  commenting on each before the next. GitHub won't return the diff of a PR over 20,000 lines or
  300 files, so for those the step rebuilds it from the per-file patches (up to 3,000 files).
  `pull_request_read` `get_files` isn't an option: it has the same array bug as `get_reviews`.
- **Diff lines carry their line numbers.** Each hunk line in the saved diff starts with `R<n>`
  (line in the new file) or `L<n>` (line in the old file) and a `|`, followed by the diff line, so
  the `+`/`-` marker always comes right after the `|`. Without the numbers the model spent many
  turns reading small slices of the source to find the line to comment on.
- **Threads come from GraphQL.** With GitHub MCP v0.27.0, `pull_request_read`'s `get_reviews` and
  `get_comments` methods always fail: they return an array as `structuredContent`, which Gemini
  CLI's MCP client rejects. The threads in the prompt replace those calls.
- **Only the tools the review needs are offered.** A deny rule in a Gemini CLI
  [policy file](https://geminicli.com/docs/reference/policy-engine) takes the shell, web access, file
  writes and progress narration (`update_topic`) out of the tools the model sees. The workflow
  writes the file outside the checkout and loads it with the `policyPaths` setting. It replaces
  `tools.exclude`, which Gemini CLI has deprecated. The GitHub MCP server exposes only
  `pull_request_read`, `pull_request_review_write` and `add_comment_to_pending_review`. A tool the
  model can't see is a tool it doesn't spend turns trying.
- **The prompt sets the order of work.** It tells the model how many turns it has, to create the
  pending review in its first turn, to add comments as it goes, to read whole files several per
  turn, and that `node_modules` isn't installed and `.env` files can't be read.
- **Drafted comments aren't lost.** Inline comments sit in a pending review until the review is
  submitted at the end. If the run still stops early, whether at the turn limit or two minutes
  before `timeout_minutes`, a final step submits the pending review with a summary marked
  _partial_ that links to the run. The job still fails, so the incomplete review is visible in the
  checks. A run that is cancelled instead (by a newer push, the job timeout or a lost runner)
  leaves its pending review behind, so the next run deletes that pending review before it starts
  the review.

To see where a review spends its turns, set `upload_artifacts: true` and read `telemetry.log` in the
`gemini-output` artifact.

## 🔀 Picking it apart (standalone workflows)

The hybrid setup above is the recommended default, but each workflow also runs fine on its own — e.g. a repo that doesn't want the AI review yet, or wants security scanning without the extra `id-token` permission.

### Code Review only

```yaml
name: Code Review

on:
  pull_request:
    types: [opened, synchronize, reopened]

permissions:
  contents: read
  issues: write
  pull-requests: write
  id-token: write # Needed for Workload Identity Federation

jobs:
  gemini-review:
    uses: Iron-Sheepdog/devops-workflows/.github/workflows/gemini-review.yml@v2
```

That's it — every pull request will now receive an automated Gemini code review. No API key to configure. See [Excluding automated PRs](#excluding-automated-prs) and [Optional inputs — Gemini Code Review](#optional-inputs--gemini-code-review) above for the same knobs as the hybrid setup.

### Security Scans only

```yaml
name: Security Scans

on:
  pull_request:
    types: [opened, synchronize, reopened]

permissions:
  contents: read

jobs:
  security:
    uses: Iron-Sheepdog/devops-workflows/.github/workflows/security-scans.yml@v2
```

No secrets or API keys required — all three tools run free. See [Optional inputs — Security Scans](#optional-inputs--security-scans) above.

### PR Title Lint only

```yaml
name: PR Title Lint

on:
  pull_request:
    types: [opened, edited, synchronize, reopened]

jobs:
  lint-title:
    uses: Iron-Sheepdog/devops-workflows/.github/workflows/pr-title-lint.yml@v2
```

Fails the check if the PR title isn't a valid Conventional Commit message (e.g. `feat(scope): summary`). Include `edited` in the trigger's `types:` — GitHub doesn't re-run status checks just because the title changed, so without it a title fixed after the fact never gets re-validated.

#### Optional inputs — PR Title Lint

| Input           | Default                                                                  | Description                                               |
| --------------- | ------------------------------------------------------------------------ | --------------------------------------------------------- |
| `allowed_types` | `build\|chore\|ci\|docs\|feat\|fix\|perf\|refactor\|revert\|style\|test` | Pipe-separated list of allowed Conventional Commit types. |

```yaml
jobs:
  lint-title:
    uses: Iron-Sheepdog/devops-workflows/.github/workflows/pr-title-lint.yml@v2
    with:
      allowed_types: build|chore|ci|docs|feat|fix|perf|refactor|revert|style|test|deps
```

## 🏷️ Versioning

This repo follows [Semantic Versioning](https://semver.org/). Each release is cut as an immutable tag (`v1.0.0`, `v1.1.0`, …), and a **moving major tag** (`v1`) always points at the latest `v1.x.x`.

| Pin       | Behaviour                                  | Use when                                                         |
| --------- | ------------------------------------------ | ---------------------------------------------------------------- |
| `@v1`     | Latest non-breaking `v1.x.x` (recommended) | Normal usage — get fixes & features, never a breaking change     |
| `@v1.2.3` | Exact release, never moves                 | You need a fully reproducible pin                                |
| `@<sha>`  | Exact commit                               | Maximum strictness / security                                    |
| `@main`   | Bleeding edge                              | Testing unreleased changes only — **not** for production callers |

Breaking changes ship under a new major tag (`v2`); the old major (`v1`) keeps working so consumers migrate on their own schedule.

Releases are automated via [release-please](https://github.com/googleapis/release-please): merging Conventional Commits to `main` opens a release PR; merging that PR cuts the tag, updates `CHANGELOG.md`, and re-points the `v1` alias.

## 🤝 Contributing

- Changes to workflows in this repository affect **all** consuming repositories pinned to that major version — review carefully before merging.
- Follow [Conventional Commits](https://www.conventionalcommits.org/) (e.g. `ci(gemini): adjust review prompt`). `feat:` → minor bump, `fix:` → patch bump, `feat!:`/`BREAKING CHANGE:` → major bump.
- Let release-please cut releases — don't create tags by hand.
