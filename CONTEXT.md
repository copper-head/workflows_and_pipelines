# Session Context — workflows_and_pipelines

## What This Repo Is
A collection of development pipeline definitions, CI/CD configs, and deployment templates. Currently focused on the **tex-pilot** project (Next.js LaTeX editor).

## What Was Done

### Research (4 parallel agents)
Comprehensive research across 4 categories:
1. **Planning/tracking** — Flow-Next, Deep Trilogy, Claude-Flow, Linear, GitHub Projects, Kiro, CrewAI, AutoGen, LangGraph
2. **Code review** — Codex GitHub Action, GitHub Copilot Review, CodeRabbit, Qodo Merge, Sourcery, Greptile, Graphite Agent, CodeAnt AI
3. **Deployment** — Docker, VPS (Hetzner/Vultr/DO/Linode), Railway, Render, Fly.io, Coolify, AWS/GCP/Azure, Vercel
4. **CI/CD** — GitHub Actions, GitLab CI, CircleCI, Dagger, Earthly (dead), Depot

### Pipeline Definitions Written
All files are in `development_pipeline/v1/`:
- **Two pipeline options:** full automation + lightweight ($0 cost)
- **Three GitHub Actions workflows:** CI, AI review (Codex), deployment
- **Docker configs:** multi-stage Dockerfile (Node.js + TeX Live), docker-compose
- **CodeRabbit config** for automated PR reviews
- **Setup checklist** with step-by-step activation guide

## Recommended Stack
| Stage | Tool | Cost |
|-------|------|------|
| Planning | Flow-Next (Claude Code plugin) | Free |
| Execution | Claude Agent Teams (parallel subagents) | Subscription |
| Code Review | CodeRabbit + OpenAI Codex Action | Free (OSS) + ~$0.10/review |
| CI | GitHub Actions | Free (2K min/mo) |
| Deployment | Coolify on Hetzner CX22 | ~$4-6/mo |

## Key Decisions
- **Agent teams over Ralph mode** — Claude's native parallel subagents are faster and more effective than Flow-Next's Ralph sequential re-launch approach. Flow-Next still handles planning/structuring; agent teams handle execution.
- **Coolify over Railway/Fly.io** — Best value at ~$4-6/mo with full Docker freedom and PaaS UX. Railway (~$5-7/mo) is the zero-ops alternative.
- **Vercel ruled out** — Cannot run pdflatex (250MB function limit, read-only filesystem, no system packages).
- **Earthly ruled out** — No longer maintained; company pivoted to Lunar.

## Next Steps
- Install Flow-Next plugin in Claude Code
- Copy pipeline configs into tex-pilot repo and activate
- Set up GitHub secrets (OPENAI_API_KEY, Docker Hub creds)
- Provision deployment target (Coolify + Hetzner or Railway)
- Continue tex-pilot feature development

## Related Repos
- **tex-pilot** — `C:\Users\Duncan\Documents\code\tex-pilot` — The LaTeX editor application
