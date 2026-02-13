# Lightweight Pipeline — tex-pilot (Early Development)

Use this pipeline when you're still rapidly iterating and don't need full deployment automation yet. Zero cost. Upgrades to the full pipeline when ready.

---

## What This Covers

- Automated CI on every push (build + test)
- AI code review on every PR (free tools only)
- Local Docker builds for testing
- No deployment automation (deploy manually or add later)

---

## Stage 1: Planning

**Tool:** GitHub Projects (free) + Deep Trilogy (Claude Code plugin)

Use GitHub Projects as a lightweight kanban board for tracking epics/features. Use Deep Trilogy's `/deep-project` and `/deep-plan` commands to break features into structured implementation plans.

No Flow-Next setup required — add it later when you want autonomous overnight execution.

---

## Stage 2: Development

Same as full pipeline — Claude Code implements changes, creates branches, opens PRs.

---

## Stage 3: Code Review (Free Only)

### Option A: GitHub Copilot Code Review (if you have Copilot)
- Assign "Copilot" as a reviewer on your PR
- Free tier: 50 premium requests/month
- Shallow but instant — catches surface-level issues

### Option B: CodeRabbit (if repo is public)
- Install from GitHub Marketplace
- Full Pro features at $0 for open-source repos
- Deep interactive reviews

### Option C: Self-hosted Qodo PR-Agent (BYO API key)
- Open source: https://github.com/qodo-ai/pr-agent
- Use your own OpenAI/Claude API key
- Add as a GitHub Action:

```yaml
# .github/workflows/pr-agent.yml
name: PR Agent Review
on:
  pull_request:
    types: [opened, synchronize, reopened]
permissions:
  contents: read
  pull-requests: write
jobs:
  review:
    runs-on: ubuntu-latest
    steps:
      - uses: qodo-ai/pr-agent@main
        with:
          command: /review
        env:
          OPENAI_KEY: ${{ secrets.OPENAI_API_KEY }}
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

---

## Stage 4: CI (Same as Full Pipeline)

Use `ci.yml` from this directory. Build, type-check, lint, test on every push/PR. Completely free within GitHub Actions' 2,000 minutes/month.

---

## Stage 5: Deployment (Manual)

Run locally or build Docker locally:

```bash
# Local development
npm run dev

# Local Docker build + run
docker compose up --build

# Or just build the image
docker build -t tex-pilot .
docker run -p 3000:3000 -v $(pwd)/projects:/app/projects tex-pilot
```

When ready to automate deployment, add `deploy.yml` and set up Coolify/Railway.

---

## Cost

| Component | Monthly Cost |
|-----------|-------------|
| Everything | $0 |

The only cost is your Claude Code subscription and whatever LLM API costs you incur from PR-Agent (if using Option C).

---

## Upgrade Path

When you're ready for more automation:

1. **Add AI review** → Copy `ai-review.yml`, set `OPENAI_API_KEY` secret
2. **Add CodeRabbit** → Install from GitHub Marketplace, copy `.coderabbit.yaml`
3. **Add deployment** → Copy `deploy.yml`, set up Coolify or Railway
4. **Add Flow-Next** → Install plugin for structured epic/task management

Each piece is independent — add them incrementally.
