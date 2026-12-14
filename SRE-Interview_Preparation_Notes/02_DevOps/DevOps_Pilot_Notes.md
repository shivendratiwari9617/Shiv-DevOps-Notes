# DevOps — Pilot Notes (Higher-Quality Format)

**Pilot topics:** C1 CI/CD (GitHub Actions) · C2 Infrastructure as Code (Terraform).
**What changed vs the earlier DevOps notes:**
- Every fact below was checked against the **official docs** (links at the end of each topic). Anything I composed myself is labelled *composed*.
- Each topic has: **Say it in the interview** (a spoken, first-person answer) → **How it works** (mechanics, limits, defaults) → **Hands-on** (real YAML / HCL / commands) → **Follow-ups** (spoken answers) → **Gotchas**.

---

# C1. CI/CD Pipelines and Release Automation (GitHub Actions)

## Say it in the interview
"CI/CD turns a commit into running software automatically. On every pull request the pipeline lints, builds, and runs tests. On merge it builds **one immutable artifact**, a container image identified by its digest, and promotes that same artifact through staging to production, so what we tested is exactly what we ship. Production sits behind an **environment** with required reviewers and automated checks. Pipeline credentials are short-lived: the workflow gets an **OIDC token** and assumes a cloud role, so there are no stored access keys. For speed I cache dependencies, run jobs in parallel, and use **concurrency groups** to cancel superseded runs. My target is a PR result in about ten minutes, and rollback means redeploying the previous digest."

## How it works

**Workflow model**
- A workflow is triggered by **events** (`on: push`, `pull_request`, ...). Jobs run on **runners**; `needs:` builds a job dependency graph. If a needed job fails or is skipped, dependent jobs are skipped unless they use a condition such as `always()`.
- `timeout-minutes` defaults to **360** per job, so set it explicitly. A matrix generates at most **256 jobs** per workflow run.
- **Concurrency:** one running and one pending run per group; a newer pending run replaces the older pending one. With `cancel-in-progress: true` the running one is cancelled. Group names are case-insensitive.

**`GITHUB_TOKEN` permissions (how they are calculated)**
1. Start from the default set at enterprise, organisation, or repository level (a new personal repo defaults to read for `contents` and `packages`).
2. Adjust at the **workflow** level, then at the **job** level. Listing any permission sets all unlisted permissions to no access.
3. For PRs from forks (other than `pull_request_target`), write permissions are reduced to read unless the "send write tokens to workflows from pull requests" setting is on.
- Practice: set read-only by default and raise permissions per job.

**Caching (`actions/cache`)**
- Exact `key` match = cache **hit**. On a miss the job saves a new cache if it succeeds. **Caches are immutable**; to change content, change the key.
- `restore-keys` are tried in order as prefixes when there is no exact hit (partial restore). Lookup order: current branch, then the default branch; a PR can also use its base branch. Caches from child or sibling branches are not restored.
- Limits: key ≤ **512 characters**; entries unused for **7 days** are evicted; default **10 GB** total per repository (oldest-accessed evicted first). Anyone with read access can create a PR and read cache contents, so never cache secrets.

**Reusable workflows**
- Defined with `on: workflow_call` (inputs and secrets declared). Called with `uses:` **at the job level**, not inside steps. Pin the ref to a **commit SHA** for stability and security.
- Max **10 levels** of nesting (caller plus up to 9); loops are not allowed; permissions can only be kept or reduced down the chain. Secrets are passed only to the **directly** called workflow, so a middle workflow must pass them on.

**Environments**
- Up to **6 required reviewers** (one approval is enough); optional **prevent self-review**; wait timer 1–43,200 minutes (not billed); restrict which branches or tags may deploy.
- **Environment secrets** reach a job only after the protection rules pass. A job referencing an environment is not sent to a runner until all rules pass. Environments for private repos need a Pro or Team plan; required reviewers on Free/Pro/Team plans are for public repos only.

**OIDC to AWS (no stored keys)**
- The workflow requests a short-lived JWT from GitHub (`permissions: id-token: write`; this does **not** grant write access to anything) and `aws-actions/configure-aws-credentials` exchanges it with AWS STS (`AssumeRoleWithWebIdentity`).
- The IAM **trust policy** must check `token.actions.githubusercontent.com:aud` (= `sts.amazonaws.com`) and **`:sub`**, which identifies repo plus branch or environment.
- **Recent change:** for repositories created after **July 15, 2026** (or opted in), the `sub` claim includes immutable owner and repo IDs, for example `repo:octo-org@123456/octo-repo@456789:ref:refs/heads/octo-branch`. A trust policy copied from an older tutorial may not match.

## Hands-on

**1) A real pipeline** (*composed* from verified syntax)
```yaml
name: ci
on:
  push:
    branches: [main]
  pull_request:

permissions:
  contents: read            # default to least privilege

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true  # a new push cancels the old run

jobs:
  test:
    runs-on: ubuntu-latest
    timeout-minutes: 15
    strategy:
      matrix:
        node: [18, 20]
    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node }}
          cache: npm        # built-in dependency caching
      - run: npm ci
      - run: npm test

  deploy:
    needs: test
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    environment: production   # required reviewers apply here
    permissions:
      contents: read
      id-token: write         # needed to request the OIDC token
    steps:
      - uses: aws-actions/configure-aws-credentials@<full-commit-sha>
        with:
          role-to-assume: arn:aws:iam::123456789012:role/deploy-prod
          aws-region: us-east-1
      - run: ./deploy.sh
```
Pin third-party actions to a **full-length commit SHA** (shown as a placeholder above).

**2) IAM trust policy for that role** (from the GitHub docs, environment form)
```json
"Condition": {
  "StringEquals": {
    "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
    "token.actions.githubusercontent.com:sub": "repo:octo-org/octo-repo:environment:production"
  }
}
```
Because the job uses `environment: production`, the `sub` claim contains the environment, not the branch. Match whichever your job actually produces.

**3) Reusable workflow**
```yaml
# .github/workflows/build.yml (the reusable one)
on:
  workflow_call:
    inputs:
      config-path:
        required: true
        type: string
    secrets:
      token:
        required: true
```
```yaml
# caller
jobs:
  call-build:
    permissions:
      contents: read
    uses: my-org/shared-workflows/.github/workflows/build.yml@<full-commit-sha>
    with:
      config-path: .github/config.yml
    secrets:
      token: ${{ secrets.GITHUB_TOKEN }}
```

**4) Script-injection fix**
```yaml
# BAD: the PR title is pasted into the shell script, so a crafted title can run commands
- run: echo "${{ github.event.pull_request.title }}"

# GOOD: pass untrusted input through an environment variable
- env:
    TITLE: ${{ github.event.pull_request.title }}
  run: echo "$TITLE"
```

## Follow-ups (spoken answers)
- **"How does OIDC remove stored keys?"** "The runner asks GitHub for a signed JWT describing the run: repo, branch or environment. AWS validates it against the GitHub OIDC provider and, if the role's trust policy conditions on `aud` and `sub` match, issues temporary credentials. Nothing long-lived is stored, and a leaked token is short-lived and scoped to that repo and environment."
- **"Why pin actions to a SHA?"** "Tags can be moved or deleted if the action's repo is compromised, so a tag can silently change what runs in my pipeline. A full commit SHA is immutable. I verify the SHA belongs to the action's repository, not a fork."
- **"What is dangerous about `pull_request_target`?"** "It runs privileged, with access to secrets and the base branch cache. If it also checks out untrusted PR code, that code can steal secrets or take over the repo. I avoid combining the two, and use plain `pull_request` for untrusted code."
- **"Your pipeline takes 45 minutes. What do you do?"** "Measure queue, setup, build, and test time to find the critical path. Then cache dependencies, shard and parallelise tests, run only impacted tests on PRs, move slow suites to post-merge, and scale runners. I also fail fast: lint and unit tests first."
- **"How do you roll back?"** "Because I promote one immutable artifact by digest, rollback is redeploying the previous digest through the same pipeline or GitOps change. Database changes use expand-contract so both versions work."

## Gotchas
- `id-token: write` is required **and** the trust policy `sub` must match the claim your job produces (branch vs environment vs pull request). A mismatch gives `AccessDenied`.
- Setting any `permissions:` key removes all the others, so list everything the job needs.
- A matrix job calling a reusable workflow works; the caller job cannot use `environment`, but the called workflow's job can.
- Cache hit does not mean fresh: with `restore-keys` you can restore a stale prefix match. Check the `cache-hit` output for exact hits.
- A missing environment secret resolves to an empty string with no error.

**Sources:** [Workflow syntax](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax) · [Dependency caching](https://docs.github.com/en/actions/reference/workflows-and-actions/dependency-caching) · [Reusable workflows](https://docs.github.com/en/actions/how-tos/reuse-automations/reuse-workflows) · [Environments](https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/manage-environments) · [OIDC in AWS](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws) · [Secure use](https://docs.github.com/en/actions/reference/security/secure-use)

---

# C2. Infrastructure as Code (Terraform)

## Say it in the interview
"Terraform lets me describe infrastructure declaratively and manage it through the same pull-request workflow as application code. The core loop is **configuration + state + real infrastructure**. `plan` compares them and shows exactly what will change, and `apply` makes it happen. State is the critical piece: it maps my resources to real objects, so I keep it in a **remote backend with locking, encryption, and versioning**, and I never edit it by hand. In CI, a pull request runs `fmt`, `validate`, and `plan`; I save the plan and apply **that exact plan** after approval. I split state by environment and component to limit blast radius, pin provider versions, commit the lock file, and run a scheduled refresh-only plan to catch drift."

## How it works

**The loop**
- `terraform plan` reads configuration, state, and the real remote objects, then proposes create, update, or destroy actions.
- `-out=FILE` saves the plan. `terraform apply FILE` runs that saved plan **without prompting**, and you cannot add planning options to it. Use `terraform show FILE` to inspect it first. Without `-out`, the plan is speculative and `apply` re-plans.
- **`-detailed-exitcode`:** `0` = no changes, `1` = error, `2` = changes present. In CI, treat `2` as "there is a diff", not as a failure.
- **`plan -refresh-only`:** updates state and outputs to match changes made outside Terraform (drift) without proposing config-driven changes.
- `validate` does **not** check remote services or the backend; run `terraform init -backend=false` first for a pure local check. `fmt -check` exits non-zero if any file is unformatted.

**State and the S3 backend**
- Required arguments: `bucket`, `key`, `region`. Set `encrypt = true`. HashiCorp strongly recommends enabling **bucket versioning** for recovery after deletion or human error.
- **Locking:** S3-native locking via `use_lockfile = true` (introduced in 1.10, generally available in 1.11); **DynamoDB-based locking is deprecated** and will be removed in a future minor version. Using the lock file needs `s3:GetObject`, `PutObject`, and `DeleteObject` on `<key>.tflock`.
- **State contains secrets in plaintext** (database passwords, tokens, resource attributes). Treat the state as sensitive: encrypt at rest, restrict access, never commit it. `sensitive` only hides values from CLI output; it does not encrypt state.

**State surgery**
- `state list` and `state show ADDRESS` inspect. `state mv SOURCE DEST` rebinds an existing object to a new address; coordinate with teammates, because anyone planning in between may plan to destroy the old object and create a new one. `state rm` forgets an object **without destroying it**; a later plan will want to create it again. All state-modifying commands write backups, and the backup cannot be disabled.
- `force-unlock LOCK_ID` removes a lock; use it only for **your own** stuck lock, because unlocking someone else's lock allows multiple writers. `-lock=false` is dangerous for the same reason.

**Config-driven refactoring (prefer over CLI surgery)**
- `import` block (Terraform 1.5+) plus `terraform plan -generate-config-out=FILE` (experimental; the file must not already exist).
- `moved` block: rename or move a resource without destroying it.
- `removed` block (1.7+): stop managing a resource; with `destroy = false` it is removed from state but the real resource stays.

**Lifecycle**
- `prevent_destroy`: plans that would destroy it error out. **It does not protect a resource whose configuration you delete.**
- `create_before_destroy`: build the replacement first (watch for unique-name conflicts).
- `ignore_changes`: skip listed attributes when planning updates (for example autoscaling-managed `desired_count`).
- `replace_triggered_by`: replace the resource when a referenced resource changes. Only literal values are allowed in these meta-arguments.

**Versions and lock file**
- `~> 1.1` allows `1.2` and `1.10` but not `2.0`; `~> 1.0.4` allows `1.0.5` and `1.0.10` but not `1.1.0` (only the right-most component increments). Root modules should set lower and upper bounds with `~>`; reusable modules should constrain only the minimum.
- `.terraform.lock.hcl` pins the **provider** versions (and checksums) chosen at `terraform init`. **Commit it.** It tracks providers only, not remote modules.

## Hands-on

**1) Backend, versions, providers** (*composed* from documented arguments)
```hcl
terraform {
  required_version = "~> 1.11"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }

  backend "s3" {
    bucket       = "acme-tfstate-prod"
    key          = "network/terraform.tfstate"
    region       = "us-east-1"
    encrypt      = true
    use_lockfile = true      # S3-native locking; DynamoDB locking is deprecated
  }
}
```

**2) CI sequence** (*composed*)
```bash
terraform fmt -check -recursive
terraform init -input=false
terraform validate
terraform plan -input=false -out=tfplan -detailed-exitcode   # exit 2 = changes
terraform show tfplan                                        # reviewers read this
# after approval, in the apply job:
terraform apply -input=false tfplan                          # applies exactly the reviewed plan
```
Scheduled drift check: `terraform plan -refresh-only -detailed-exitcode`. Exit `2` means drift, so alert.

**3) Refactor without destroying anything**
```hcl
moved {
  from = aws_instance.a
  to   = aws_instance.b
}

import {
  to = aws_iot_thing.bar
  id = "foo"
}

removed {
  from = aws_instance.old
  lifecycle {
    destroy = false     # forget it, keep the real resource
  }
}
```

**4) Protect a critical resource**
```hcl
resource "aws_db_instance" "main" {
  # ...
  lifecycle {
    prevent_destroy = true
  }
}
```

## Follow-ups (spoken answers)
- **"Two engineers applied at the same time and state looks corrupted. What now?"** "First I stop all applies. Prevention is a remote backend with locking, so this should not happen. For recovery I restore the last good state version from bucket versioning, run `plan` to see the difference from reality, and use `import` or `state mv` carefully to reconcile. Then I make sure applies only run from the pipeline."
- **"Why save the plan and apply that file?"** "A bare `apply` re-plans, so the result can differ from what the reviewer approved if something changed in between. Applying the saved plan guarantees we execute exactly what was reviewed."
- **"How do you rename a resource without destroying it?"** "A `moved` block. Terraform then treats it as the same object at a new address and does not destroy it. It is safer than `state mv` because it's in code and reviewed, and every teammate's plan picks it up."
- **"How do you stop managing a resource but keep it running?"** "A `removed` block with `destroy = false`, which replaces `terraform state rm` and is reviewable."
- **"How do you structure Terraform for 100+ teams?"** "Shared, versioned modules; one state per team, environment, and component to keep blast radius small; account-per-environment; policy checks (OPA or Checkov) in CI; and apply only through a pipeline identity. I'd pin providers with `~>` and commit the lock file."
- **"Where do secrets end up?"** "In state, in plaintext, even if I mark variables sensitive. So the backend must be encrypted with tight access, and where possible I avoid putting secrets into resources at all, for example by using ephemeral values or a secrets manager."

## Gotchas
- `prevent_destroy` does not help if someone deletes the resource block; protect critical data stores with separate state, IAM, and backups too.
- `-detailed-exitcode` returns `2` on success-with-changes; a naive CI step that fails on non-zero will break.
- `state rm` plus a later plan = Terraform wants to create the object again (possible name conflict).
- `force-unlock` and `-lock=false` can cause concurrent writers.
- `validate` does not check the backend or provider APIs, so a green validate is not a green plan.
- `-generate-config-out` is experimental and refuses to write to an existing file.

**Sources:** [S3 backend](https://developer.hashicorp.com/terraform/language/backend/s3) · [plan](https://developer.hashicorp.com/terraform/cli/commands/plan) · [apply](https://developer.hashicorp.com/terraform/cli/commands/apply) · [state commands](https://developer.hashicorp.com/terraform/cli/commands/state) · [state locking](https://developer.hashicorp.com/terraform/language/state/locking) · [import](https://developer.hashicorp.com/terraform/language/import) · [moved](https://developer.hashicorp.com/terraform/language/block/moved) · [removed](https://developer.hashicorp.com/terraform/language/block/removed) · [lifecycle](https://developer.hashicorp.com/terraform/language/meta-arguments/lifecycle) · [sensitive data](https://developer.hashicorp.com/terraform/language/manage-sensitive-data) · [lock file](https://developer.hashicorp.com/terraform/language/files/dependency-lock) · [version constraints](https://developer.hashicorp.com/terraform/language/expressions/version-constraints) · [Terraform 1.10/1.11 changelogs](https://github.com/hashicorp/terraform/blob/main/CHANGELOG.md)

---

## Not verified (so I left it out or flagged it)
- GitHub's `cache-mode` setting (appears in docs source; may be feature-flagged).
- Exact Terraform version for `terraform state show -json`; exact version wording for `moved` blocks.
- OpenTofu's version that introduced `use_lockfile`.
