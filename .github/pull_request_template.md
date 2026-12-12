## Summary

<!-- What does this change do, and why? -->

## Related ticket

<!-- Link or name of the Planner task this PR addresses. -->

## Type of change

<!-- Delete what does not apply. -->

feat / fix / chore / docs / refactor / test / ci

## How was this tested?

<!-- Tests added or updated, endpoints exercised (request + expected response), anything checked by hand. -->

## Deployment notes

<!-- Delete if none. New environment variables (also added to backend/.env.example?), new migrations,
     new dependencies, or anything a teammate must do after pulling. -->

## Checklist

- [ ] Local `main` is current with `upstream/main`, and this branch is rebased onto local `main`
- [ ] Branch name follows `<type>/<name>`
- [ ] This PR targets `main` (promotion PRs: see below)
- [ ] `mise run lint` passes
- [ ] `mise run test` passes (new behaviour has tests)
- [ ] `mise run audit` passes
- [ ] Model changes include their migrations
- [ ] No secrets or local files committed (`.env`, `db.sqlite3`, `.venv/`)
- [ ] README / CONTRIBUTING / `.env.example` updated if setup or configuration changed

## Promotion PRs only

<!-- Delete this section for normal feature PRs. -->

- [ ] Promotion: `main` → `staging` / `staging` → `prod` <!-- delete one -->
- [ ] Opened by a collaborator with the `Maintain` role
- [ ] Will be merged with **"Create a merge commit"** (never squash or rebase)
- [ ] Summary lists the PRs / tickets included in this release
- [ ] `staging` → `prod` only: UAT on `staging` has passed
