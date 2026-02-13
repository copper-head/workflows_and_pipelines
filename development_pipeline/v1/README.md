# Development Pipeline v1 — tex-pilot

This directory contains ready-to-use pipeline configurations for the tex-pilot LaTeX editor project. The goal is **nearly total automation** from planning through deployment.

## Pipeline Architecture

```
Planning          →  Development      →  Code Review      →  CI/CD           →  Deployment
(Flow-Next)          (Claude Code)       (CodeRabbit +       (GitHub Actions)    (Docker +
                                          Codex Action)                          Coolify/Railway)
```

## Directory Contents

| File | Purpose |
|------|---------|
| `pipeline-full-auto.md` | Complete pipeline specification — how all pieces fit together |
| `pipeline-lightweight.md` | Lighter alternative for early development ($0 cost) |
| `setup-checklist.md` | Step-by-step activation guide with verification steps |
| `ci.yml` | GitHub Actions workflow: build, lint, test on every push/PR |
| `ai-review.yml` | GitHub Actions workflow: AI code review via OpenAI Codex |
| `deploy.yml` | GitHub Actions workflow: Docker build + push on main merge |
| `Dockerfile` | Multi-stage Dockerfile for tex-pilot (Node.js + TeX Live) |
| `docker-compose.yml` | Docker Compose for local dev and self-hosted deployment |
| `.coderabbit.yaml` | CodeRabbit AI review bot configuration |

## Quick Start

1. **Copy GitHub Actions workflows** to `tex-pilot/.github/workflows/`
2. **Copy Dockerfile and docker-compose.yml** to `tex-pilot/`
3. **Copy .coderabbit.yaml** to `tex-pilot/`
4. **Install CodeRabbit** from GitHub Marketplace (free for open-source repos)
5. **Set GitHub Secrets:**
   - `OPENAI_API_KEY` — for Codex review action
   - `DOCKERHUB_USERNAME` / `DOCKERHUB_TOKEN` — for Docker image push
   - `DEPLOY_HOST` / `DEPLOY_SSH_KEY` — for deployment (if using VPS/Coolify)

## Cost Estimates (Solo Developer)

| Component | Monthly Cost |
|-----------|-------------|
| GitHub Actions (2,000 free min/month) | $0 |
| CodeRabbit (open-source repos) | $0 |
| OpenAI Codex reviews (~50 PRs) | ~$5-15 |
| Hosting (Coolify + Hetzner CX22) | ~$4-6 |
| **Total** | **~$9-21/month** |
