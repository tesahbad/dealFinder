# DealFinder — Agent Operating Manual

This file tells every agent how to work with this repository.
**Tesah is the only person who merges code into `main`. Agents open PRs. They never push directly.**

---

## Branch Protection Rules

- `main` is locked — direct pushes are blocked
- All changes must go through a Pull Request
- PRs require 1 approval (Tesah)
- CI/CD runs automatically on every PR (tests must pass before merge)

---

## Branch Naming Convention

| Agent | Branch pattern | Example |
|-------|---------------|---------|
| Ingestion Agent | `agent/ingestion-<description>` | `agent/ingestion-gsa-retry-fix` |
| QA Agent | `agent/qa-<description>` | `agent/qa-add-price-validation` |
| Feature Agent | `agent/feature-<description>` | `agent/feature-deal-scoring-v2` |
| DevOps Agent | `agent/devops-<description>` | `agent/devops-update-deploy-workflow` |
| Manual (Tesah) | `feature/<description>` | `feature/add-ebay-api` |
| Urgent fix | `hotfix/<description>` | `hotfix/fix-health-endpoint-crash` |

---

## How Agents Open a Pull Request

### Step 1 — Create a branch and commit
```bash
git checkout -b agent/ingestion-gsa-retry-fix
# make your changes
git add .
git commit -m "[Agent: Ingestion] Fix GSA API null pointer on empty response"
git push origin agent/ingestion-gsa-retry-fix
```

### Step 2 — Open a PR via GitHub API
```bash
curl -X POST \
  -H "Authorization: Bearer $GITHUB_TOKEN" \
  -H "Accept: application/vnd.github.v3+json" \
  https://api.github.com/repos/tesahbad/dealFinder/pulls \
  -d '{
    "title": "[Agent: Ingestion] Fix GSA API null pointer on empty response",
    "body": "## What changed\nAdded null check on GSA API response body before parsing.\n\n## Why\nGSA occasionally returns an empty body on 200 responses, causing a NullPointerException in GovDealsIngestionService.\n\n## Tested\n- Added unit test for empty response case\n- Verified ingestion still processes valid responses correctly",
    "head": "agent/ingestion-gsa-retry-fix",
    "base": "main",
    "labels": ["agent-pr", "needs-review"]
  }'
```

### Step 3 — Write to agent_log
After the PR is opened, write an entry to the `agent_log` table:
```sql
INSERT INTO agent_log (agent_name, event_type, message, metadata, created_at)
VALUES ('ingestion', 'PR_OPENED', 'PR #N opened for GSA null pointer fix',
        '{"pr_url": "https://github.com/tesahbad/dealFinder/pull/N"}',
        NOW());
```

The PM Agent reads `agent_log` at 8am daily and will surface the PR link to Tesah.

---

## PR Body Template

Every agent PR must include these three sections:

```markdown
## What changed
[1-3 sentences describing the code change]

## Why
[Why this change was needed — error encountered, data issue, performance problem, etc.]

## Tested
[What was verified — unit test added, manual run, API response checked, etc.]
```

---

## Environment Variables

All secrets live in `backend/.env` — never hardcoded in source files.

| Variable | Used by | Purpose |
|----------|---------|---------|
| `GITHUB_TOKEN` | All agents | Open PRs, push branches |
| `GITHUB_REPO_OWNER` | All agents | `tesahbad` |
| `GITHUB_REPO_NAME` | All agents | `dealFinder` |
| `DB_URL` | Backend | PostgreSQL connection |
| `REDIS_URL` | Backend | Redis connection |
| `RAILWAY_TOKEN` | DevOps Agent / GitHub Actions | Deploy trigger |

---

## What Agents Must Never Do

- Push directly to `main`
- Commit `.env` or any file containing credentials
- Merge their own PRs
- Delete branches that have open PRs
- Change billing, account settings, or external API keys

---

## CI/CD Pipeline (DevOps Agent)

Defined in `.github/workflows/deploy.yml`. Runs automatically on every PR and push to `main`:

1. **On PR open/update** → runs `mvn test` (must pass for PR to be mergeable)
2. **On merge to main** → runs tests → deploys backend + frontend to Railway → verifies `/health`

Tesah does not need to trigger deploys manually. Merging a PR IS the deploy.
