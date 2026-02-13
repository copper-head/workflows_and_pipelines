# Multi-stage Dockerfile for tex-pilot
# Copy to: tex-pilot/Dockerfile
#
# Stage 1: Install dependencies
# Stage 2: Build Next.js (standalone output)
# Stage 3: Runtime with Node.js + TeX Live
#
# Final image size: ~800 MB - 1.2 GB (depending on TeX Live packages)

# ── Stage 1: Dependencies ──
FROM node:20-slim AS deps
WORKDIR /app

COPY package.json package-lock.json ./
RUN npm ci --omit=dev

# ── Stage 2: Build ──
FROM node:20-slim AS builder
WORKDIR /app

COPY package.json package-lock.json ./
RUN npm ci

COPY . .

# next.config must have: output: "standalone"
RUN npx next build

# ── Stage 3: Runtime ──
FROM node:20-slim AS runner
WORKDIR /app

ENV NODE_ENV=production
ENV NEXT_TELEMETRY_DISABLED=1

# Install TeX Live (scheme-small covers most use cases, ~500 MB)
RUN apt-get update && apt-get install -y --no-install-recommends \
    texlive-latex-base \
    texlive-latex-extra \
    texlive-latex-recommended \
    texlive-fonts-recommended \
    texlive-fonts-extra \
    texlive-science \
    texlive-bibtex-extra \
    biber \
    latexmk \
    && rm -rf /var/lib/apt/lists/*

# Verify pdflatex is available
RUN pdflatex --version

# Copy Next.js standalone output
COPY --from=builder /app/.next/standalone ./
COPY --from=builder /app/.next/static ./.next/static
COPY --from=builder /app/public ./public

# Create projects directory for LaTeX files
RUN mkdir -p /app/projects

# Non-root user for security
RUN addgroup --system --gid 1001 nodejs && \
    adduser --system --uid 1001 nextjs && \
    chown -R nextjs:nodejs /app/projects

USER nextjs

EXPOSE 3000
ENV PORT=3000
ENV HOSTNAME="0.0.0.0"

CMD ["node", "server.js"]
