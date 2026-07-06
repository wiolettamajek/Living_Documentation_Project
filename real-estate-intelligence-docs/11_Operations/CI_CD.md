# CI/CD

> Status: 📋 Planned · Backlog: T-09 in [Technical Backlog](../09_Product_Backlog/Technical_Backlog.md) · Addresses TD-09

Continuous Integration and Delivery for REIP: automated linting, testing, image builds, and deployments so changes ship safely and repeatably.

---

## Pipeline overview

```mermaid
flowchart LR
    PR[Pull request] --> LINT[Lint + format check]
    LINT --> TEST[Unit + parser fixture tests]
    TEST --> DOCS[Docs checks: markdownlint + links]
    DOCS --> BUILD[Build Docker image]
    BUILD --> SCAN[Image vuln scan]
    SCAN --> MERGE{Merge to main?}
    MERGE -->|Yes| PUSH[Push image]
    PUSH --> DEPLOY[Deploy to env]
    DEPLOY --> SMOKE[Smoke test]
```

---

## CI stages (on every PR)

| Stage | Tool (candidate) | Gate |
|-------|------------------|------|
| Format | `black`/`ruff format` | must pass |
| Lint | `ruff`/`flake8` | must pass |
| Type check | `mypy` (optional) | warn→gate |
| Tests | `pytest` (incl. fixtures) | must pass |
| Coverage | `pytest --cov` | threshold |
| Docs | markdownlint + link check | must pass |
| Build | Docker build | must pass |
| Scan | image vulnerability scan | no criticals |

Testing details in [Testing Standards](../12_Developer_Guide/Testing_Standards.md); parser fixture tests are the key defense against silent drift (TD-03).

---

## CD stages (on merge to main)

1. Build + tag image (semver or commit SHA).
2. Push to registry ([Docker Strategy](Docker_Strategy.md)).
3. Deploy to target environment ([Deployment](Deployment.md)).
4. Run DB migrations (backward-compatible; [Database Schema](../03_Data_Model/Database_Schema.md)).
5. Smoke test; auto-rollback on failure.

---

## Branching & flow

```mermaid
flowchart LR
    F[feature branch] --> PRc[PR + CI]
    PRc --> RV[Review]
    RV --> MN[main]
    MN --> CD[CD to staging]
    CD --> PROD[Promote to prod]
```

See [Contribution Guide](../12_Developer_Guide/Contribution_Guide.md) for branch/PR conventions.

---

## Secrets in CI/CD

- Store credentials in the CI secret store / Key Vault, never in the repo (TD-08).
- Least-privilege deploy credentials.
- Never echo secrets in logs ([Logging](../07_Data_Engineering/Logging.md)).

---

## Quality gates

A PR merges only if:
- [ ] Lint/format pass.
- [ ] All tests pass (incl. fixtures).
- [ ] Coverage threshold met.
- [ ] Docs checks pass.
- [ ] Image builds and scans clean.
- [ ] Review approved.

---

## Docs-first enforcement

Because REIP is documentation-first (ADR-010), CI includes **docs checks** (markdownlint + link validation). Broken cross-links or malformed markdown fail the build — keeping this knowledge base trustworthy ([Documentation Prompts](../08_AI_Prompts/Documentation_Prompts.md)).

---

## Rollback & safety

- Versioned images → redeploy previous tag.
- Migrations reversible or additive.
- Smoke test gates promotion ([Deployment](Deployment.md)).

---

## Related documents

- [Deployment](Deployment.md)
- [Docker Strategy](Docker_Strategy.md)
- [Testing Standards](../12_Developer_Guide/Testing_Standards.md)
- [Contribution Guide](../12_Developer_Guide/Contribution_Guide.md)

> **TODO:** Choose the CI platform (e.g., GitHub Actions) and commit the workflow files once the code repo exists.
