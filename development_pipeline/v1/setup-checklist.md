# Setup Checklist

Step-by-step instructions to activate the full automation pipeline for tex-pilot.

---

## Prerequisites

- [x] tex-pilot repo on GitHub
- [ ] Node.js 20+ installed locally
- [ ] Docker Desktop installed (for local testing)
- [ ] OpenAI API key (for Codex reviews)
- [ ] Docker Hub account (free, for image hosting)

---

## 1. Next.js Standalone Output

The Dockerfile requires Next.js standalone output. Add to `next.config.ts`:

```typescript
const nextConfig = {
  output: "standalone",
  // ... existing config
};
```

---

## 2. Copy Pipeline Files

```bash
cd tex-pilot

# GitHub Actions workflows
mkdir -p .github/workflows
cp ../workflows_and_pipelines/development_pipeline/v1/ci.yml .github/workflows/
cp ../workflows_and_pipelines/development_pipeline/v1/ai-review.yml .github/workflows/
cp ../workflows_and_pipelines/development_pipeline/v1/deploy.yml .github/workflows/

# Docker
cp ../workflows_and_pipelines/development_pipeline/v1/Dockerfile .
cp ../workflows_and_pipelines/development_pipeline/v1/docker-compose.yml .

# CodeRabbit config
cp ../workflows_and_pipelines/development_pipeline/v1/.coderabbit.yaml .
```

---

## 3. Add .dockerignore

Create `tex-pilot/.dockerignore`:

```
node_modules
.next
.git
test-results
playwright-report
mcp-server/node_modules
mcp-server/dist
projects/**/*.pdf
projects/**/*.aux
projects/**/*.log
projects/**/*.out
projects/**/*.synctex.gz
```

---

## 4. Set GitHub Secrets

Go to: GitHub repo → Settings → Secrets and variables → Actions

| Secret | Value | Required For |
|--------|-------|-------------|
| `OPENAI_API_KEY` | Your OpenAI API key | AI review |
| `DOCKERHUB_USERNAME` | Your Docker Hub username | Deployment |
| `DOCKERHUB_TOKEN` | Docker Hub access token | Deployment |
| `DEPLOY_WEBHOOK_URL` | Coolify webhook URL | Deployment (Option A) |
| `DEPLOY_HOST` | VPS IP address | Deployment (Option B) |
| `DEPLOY_SSH_KEY` | SSH private key | Deployment (Option B) |

Set the repository variable `DEPLOY_METHOD` to either `coolify` or `ssh`.

---

## 5. Install CodeRabbit

1. Go to https://github.com/marketplace/coderabbitai
2. Click "Install" → select tex-pilot repo
3. CodeRabbit will automatically review all future PRs
4. The `.coderabbit.yaml` file controls its behavior

---

## 6. Install Flow-Next (Claude Code Plugin)

```bash
# In Claude Code:
/plugin marketplace add https://github.com/gmickel/gmickel-claude-marketplace
/plugin install flow-next
```

Test it:
```bash
/flow-next status
```

---

## 7. Set Up Deployment Target

### Option A: Coolify on Hetzner (~$4-6/month)

1. Create a Hetzner Cloud account → provision CX22 server
2. SSH in: `ssh root@<server-ip>`
3. Install Coolify:
   ```bash
   curl -fsSL https://cdn.coollabs.io/coolify/install.sh | bash
   ```
4. Open `http://<server-ip>:8000` → complete Coolify setup
5. Add GitHub repo as a new application
6. Set build pack to "Dockerfile"
7. Copy the webhook URL → add as `DEPLOY_WEBHOOK_URL` GitHub secret

### Option B: Railway (~$5-7/month)

1. Sign up at https://railway.app
2. New Project → Deploy from GitHub repo
3. Railway auto-detects the Dockerfile
4. Set environment variables in Railway dashboard
5. Every push to main auto-deploys (no webhook needed, remove deploy.yml)

---

## 8. Test the Pipeline

1. Create a feature branch:
   ```bash
   git checkout -b test/pipeline-validation
   ```

2. Make a small change and push:
   ```bash
   echo "// test" >> src/app/page.tsx
   git add src/app/page.tsx
   git commit -m "test: validate CI pipeline"
   git push -u origin test/pipeline-validation
   ```

3. Open a PR on GitHub → verify:
   - [ ] CI workflow runs (build, lint, test)
   - [ ] CodeRabbit posts a review
   - [ ] Codex Action posts a review

4. Merge to main → verify:
   - [ ] Deploy workflow runs
   - [ ] Docker image pushed to registry
   - [ ] Application deployed and accessible

5. Clean up:
   ```bash
   git checkout main
   git branch -d test/pipeline-validation
   ```

---

## Done

Your pipeline is fully automated. The only manual step in the entire workflow is clicking "Approve" on PRs.
