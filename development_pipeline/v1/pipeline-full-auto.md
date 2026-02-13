# Full Automation Pipeline — tex-pilot

## Overview

This pipeline automates the entire development lifecycle with minimal human intervention. Each stage triggers the next automatically.

---

## Stage 1: Planning & Task Management

**Tool:** Flow-Next (Claude Code plugin)

**Setup:**
```bash
# Install Flow-Next plugin
/plugin marketplace add https://github.com/gmickel/gmickel-claude-marketplace
/plugin install flow-next
```

**Workflow:**
1. Define an epic using `/flow-next epic create "Feature: <description>"`
2. Flow-Next runs 7 research scouts in parallel to analyze the codebase
3. Epic is decomposed into dependency-ordered tasks with acceptance criteria
4. Each task gets a re-anchoring spec (prevents context drift during implementation)

**Automation level:** Semi-automatic. You describe the feature; Flow-Next structures the work.

**Optional supplement:** Use Deep Trilogy (`/deep-project`, `/deep-plan`) for greenfield feature ideation before feeding into Flow-Next.

---

## Stage 2: Development (Claude Agent Teams)

**Tool:** Claude Code (Opus 4.6) with parallel agent teams

**Why agent teams over Ralph mode:** Ralph mode re-launches Claude sequentially with file-based context handoff. Agent teams run multiple subagents concurrently within the same session, sharing context natively. This is significantly faster and more effective — independent tasks execute in parallel, and dependent tasks chain naturally.

**Workflow:**
1. Flow-Next provides the structured task list with dependency ordering
2. Claude Code spawns parallel agent teams to execute independent tasks simultaneously:
   - **Example:** Tasks 1, 2, 3 have no dependencies → 3 agents run in parallel
   - **Example:** Task 4 depends on Task 1 → waits, then executes after Task 1 completes
3. Each agent re-anchors to its task spec before starting (reads epic context, task requirements, current git state)
4. Agents create branches, implement changes with TDD, and commit
5. Receipt-based gating still applies: a review receipt must exist before advancing

**Agent team patterns:**
- **Fan-out:** Spawn N agents for N independent tasks (e.g., API route + UI component + tests)
- **Pipeline:** Chain dependent tasks sequentially (e.g., schema change → API update → UI update)
- **Fan-out/fan-in:** Parallel work converges at an integration point (e.g., build 3 features → integration test agent)

**Automation level:** Very high. Multiple tasks execute concurrently. Human reviews output at PR stage.

**Branch naming convention:** `feat/<epic-id>/<task-id>-<short-description>`

---

## Stage 3: Code Review (Automated)

**Tools:** CodeRabbit + OpenAI Codex GitHub Action

When a PR is opened, two automated reviews trigger in parallel:

### 3a. CodeRabbit (always-on bot)
- Installed via GitHub Marketplace
- Posts structured review: summary, file walkthrough, inline comments
- Interactive: respond with `@coderabbitai explain this` for follow-ups
- Configuration: `.coderabbit.yaml` in repo root
- **Cost:** Free for open-source repos; $12/user/month for private

### 3b. OpenAI Codex Review (GitHub Action)
- Triggers on `pull_request` events via `ai-review.yml` workflow
- Uses `gpt-5.2-codex` model (recommended by OpenAI for review accuracy)
- Posts review as PR comment with inline suggestions
- Focuses on: bugs, security issues, TypeScript anti-patterns
- **Cost:** ~$0.05-0.30 per review (API token costs)

### 3c. Human Review (final gate)
- Both AI reviews complete before human is notified
- Human reviewer focuses on architecture and business logic (AI handles the tedious stuff)
- Branch protection rule requires 1 human approval to merge

**Automation level:** ~80%. AI handles most review feedback. Human does final approval.

---

## Stage 4: CI/CD (Fully Automated)

**Tool:** GitHub Actions

### On every push / PR (`ci.yml`):
1. **Install dependencies** — `npm ci` with dependency caching
2. **Type check** — `npx tsc --noEmit`
3. **Lint** — `npx next lint`
4. **Build** — `npx next build`
5. **Test** — Playwright tests with browser caching
6. **Upload test artifacts** — on failure, attach screenshots/traces

### On merge to main (`deploy.yml`):
1. **Build Docker image** — multi-stage build (Node.js + TeX Live)
2. **Push to registry** — Docker Hub or GitHub Container Registry
3. **Deploy** — SSH to VPS and pull new image, or trigger Coolify/Railway webhook

**Automation level:** 100%. No manual steps.

---

## Stage 5: Deployment

**Recommended:** Coolify on Hetzner VPS (~$4-6/month total)

### Infrastructure Setup (one-time):
1. Provision Hetzner CX22 (2 GB RAM, 20 GB disk, ~$3.50/month)
2. Install Coolify: `curl -fsSL https://cdn.coollabs.io/coolify/install.sh | bash`
3. Connect GitHub repo in Coolify dashboard
4. Set environment variables (API keys, etc.)
5. Configure custom domain + automatic SSL via Let's Encrypt

### Deployment Flow:
```
merge to main → GitHub Action builds Docker image → pushes to registry
                                                          ↓
                                              Coolify webhook triggers
                                                          ↓
                                              Coolify pulls new image
                                                          ↓
                                              Zero-downtime deploy
```

### Alternative: Railway (~$5-7/month)
- Even simpler: connect repo, Railway auto-detects Dockerfile, deploys on push
- No server management at all
- Trade-off: less control, slightly more expensive

---

## End-to-End Example

```
1. You say: "Add bibliography support with BibTeX"

2. Flow-Next:
   → Creates epic with 5 tasks
   → Task 1: Add bibtex compile step to API
   → Task 2: Add .bib file support to file explorer
   → Task 3: Update MCP server with bibtex tools
   → Task 4: Add bibliography panel to UI
   → Task 5: Write tests

3. Claude Agent Teams:
   → Tasks 1, 2, 3 are independent → 3 agents spawn in parallel
   → Task 4 depends on 1 → queued, runs after Task 1 completes
   → Task 5 (tests) depends on all → runs last
   → Each agent creates branch + opens PR

4. Automated Review:
   → CodeRabbit posts walkthrough + inline comments (30 seconds)
   → Codex Action posts security/bug analysis (60 seconds)

5. You review:
   → Skim AI feedback (most issues already caught)
   → Approve PR
   → Merge

6. CI/CD:
   → GitHub Actions: build, lint, test (3-5 minutes)
   → Docker image built and pushed
   → Coolify deploys to production

7. Live in ~8 minutes from merge.
```

---

## Tools Summary

| Stage | Tool | Cost | Automation |
|-------|------|------|------------|
| Planning | Flow-Next | Free | Semi-auto |
| Development | Claude Agent Teams | Subscription | Very High |
| Code Review | CodeRabbit | Free (OSS) | Auto |
| Code Review | Codex Action | ~$0.10/review | Auto |
| CI | GitHub Actions | Free (2K min/mo) | 100% |
| Deployment | Coolify + Hetzner | ~$4-6/mo | Auto |
