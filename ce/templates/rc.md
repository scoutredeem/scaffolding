## Agent skills

### Coding standards and patterns

Before generating or writing any code, look through `.flow/patterns/index.yml` to decide which area of the codebase the change would touch and read the referenced document.

### Changes

Each change is a Linear issue. Its change name is the issue's `gitBranchName` (`sco-3205-placement-api-catalogue`), which names both the git branch and the change folder `.flow/changes/<change-name>/`. `/flow-prep <issue id>` sets both up.

### Linear issues

Title every Linear issue you create or rename as a future **change name**: Linear slugs the title into the `gitBranchName`, and `/flow-prep` audits that slug. A title passes when it is:

- a noun phrase of 2–5 words naming what the change touches: `Placement API Catalogue`
- led by the thing itself, never by `Add`, `Update`, `Fix`, `New` or `Remove`
- in the domain terms of `CONTEXT.md`

The action, the reason and any ticket references go in the description.

### Commits

This project follows a commit message standard to steer version numbering. See `docs/agents/commits.md`.

### Domain docs

This is a single-context project. See `docs/agents/domain.md`.

### Health audit

`/health-audit` runs the periodic security and health audit configured in `docs/agents/audit.md`. Reports go to `.flow/audits/`.
