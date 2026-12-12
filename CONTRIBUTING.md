# Contributing to redback-smartbike-mobile-backend

This project uses the **fork-and-branch** workflow. Read this document in full before opening
your first pull request.

## One-time setup

1. Fork `Redback-Operations/redback-smartbike-mobile-backend` on GitHub.
2. Clone **your fork** and add the original repository as `upstream`:

   ```bash
   git clone git@github.com:<your-username>/redback-smartbike-mobile-backend.git
   cd redback-smartbike-mobile-backend
   git remote add upstream git@github.com:Redback-Operations/redback-smartbike-mobile-backend.git
   ```

3. Set up the toolchain and environment as described in the [README](README.md#setup)
   (mise, `.env`, migrations).

## Branch model

| Branch | Purpose |
| --- | --- |
| `main` | Integration branch. **The only branch contributors open PRs against.** |
| `staging` | Release candidate under user acceptance testing (UAT). Maintainers only. |
| `prod` | Deployed code. Maintainers only. |
| `<type>/<name>` | Your work, in your fork. |

`main` in your fork is a **mirror of upstream**. Never commit to it directly, and never open a
PR against `staging` or `prod`. Those branches are updated only by promotion (see
[Releases and promotion](#releases-and-promotion)).

## Staying in sync

Before starting any work, fast-forward your local `main` to match upstream exactly:

```bash
git fetch upstream
git switch main
git merge --ff-only upstream/main
git push origin main
```

Use `--ff-only`. It is what keeps "identical to upstream" true: if your `main` has diverged, the
merge **fails loudly** instead of silently creating a merge commit. If it does fail, you have
local commits that do not belong on `main`. Move them to a feature branch, then reset:

```bash
git switch -c fix/my-stray-work        # rescue the commits first
git switch main
git reset --hard upstream/main
```

## Branch naming

Branches are named `<type>/<short-kebab-name>`:

| Type | Use for |
| --- | --- |
| `feat` | New functionality |
| `fix` | Bug fixes |
| `chore` | Tooling, dependencies, maintenance |
| `docs` | Documentation only |
| `refactor` | Behaviour-preserving restructuring |
| `test` | Tests only |
| `ci` | GitHub Actions and other CI configuration |

Examples: `feat/workout-history`, `fix/token-refresh`, `chore/update-deps`.

Commit messages follow the same types ([Conventional Commits](https://www.conventionalcommits.org/)),
e.g. `fix: reject duplicate emails on register`.

## Workflow

1. **Branch from an up-to-date `main`:**

   ```bash
   git switch main
   git switch -c feat/my-change
   ```

2. **Do the work.** Commit in logical units with clear messages.

3. **Update your local `main`, then rebase onto it.** Always rebase onto your local `main`, not
   onto `upstream/main` directly, which is why `main` must be kept identical to upstream:

   ```bash
   git fetch upstream
   git switch main
   git merge --ff-only upstream/main    # skip if already current
   git push origin main                 # keep your fork's main in step too
   ```

   Then rebase your feature branch onto it. Rebase, never merge `main` into your branch:

   ```bash
   git switch feat/my-change
   git rebase main
   ```

4. **Run the checks** (see [Before you push](#before-you-push)). Fix anything that fails.

5. **Push to your fork (`origin`):**

   ```bash
   git push -u origin feat/my-change
   ```

   Rebasing rewrites history, so a branch you have already pushed will be rejected on the next
   push. Force it, with the lease:

   ```bash
   git push --force-with-lease origin feat/my-change
   ```

   Use `--force-with-lease`, never a bare `--force`. The lease aborts the push if the remote
   moved since you last fetched, so you cannot silently destroy someone else's work.

6. **Open a pull request** from your fork's branch to the **`main`** branch of
   `Redback-Operations/redback-smartbike-mobile-backend`. Fill in the PR template; it doubles
   as the checklist reviewers use.

## After a PR is merged

Feature PRs are squash-merged, so each ticket lands on `main` as a single commit. **Whenever
another PR is merged, it is your responsibility to bring your open feature branches up to date**
before pushing again: repeat steps 3 to 5 of the [Workflow](#workflow) (sync `main`, rebase,
check, `--force-with-lease`). This keeps your branch reflecting the latest `main` before it is
reviewed and merged.

If your branch was built on top of someone else's branch that has since been squash-merged, a
plain rebase may try to replay commits that are already on `main`. Rebase only your own commits:

```bash
git rebase --onto main <their-branch> feat/my-change
```

## Before you push

Run these from the repository root (see the [README](README.md#tasks) for what each does):

```bash
mise run fmt      # auto-fix lint issues and format
mise run lint     # Ruff lint + format check
mise run test     # Django checks, missing-migration check, tests
mise run audit    # known vulnerabilities in dependencies
```

CI runs `lint`, `audit` and `test` on every PR. They are **required checks**: a PR cannot be
merged until all three pass.

## Review and merge

- At least one approval is required.
- CI must be green.
- Feature branches are **squash-merged** into `main`.
- `main` is protected: no direct pushes, no force pushes.

## Releases and promotion

After a sprint, or whenever `main` reaches a release candidate, it is promoted through the
environments:

```text
main ──PR──▶ staging (UAT) ──PR──▶ prod (deployed)
```

1. **`main` → `staging`:** a maintainer opens a PR from `main` to `staging`. The release
   candidate then undergoes user acceptance testing on `staging`.
2. **`staging` → `prod`:** once UAT passes, a maintainer opens a PR from `staging` to `prod`.
   Merging it deploys the release.

Rules for promotion:

- **Only collaborators with the `Maintain` role can merge into `staging` and `prod`** (enforced
  by the "Restrict promotions" ruleset). **The repository must always have at least one
  collaborator with the `Maintain` role**, otherwise no one can promote `main` to the higher
  environments.
- Promotion PRs still need passing checks and one approval, like any other PR.
- Promotion PRs are merged with **"Create a merge commit"**, never squash or rebase. A merge
  commit carries `main`'s exact commits forward, so `staging` and `prod` stay in sync with
  `main` and later promotions don't conflict.
- Never commit directly to `staging` or `prod`.

Be patient and be civil. Reviewers are fellow team members.
