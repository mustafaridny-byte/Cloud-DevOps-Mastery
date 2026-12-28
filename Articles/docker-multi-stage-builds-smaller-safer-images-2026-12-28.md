---
title: "Docker Multi-Stage Builds: Smaller, Safer Images"
tags: devops, docker, aws
published: true
canonical_url: https://dev.to/mustafaridny/docker-multi-stage-builds-smaller-safer-images-32ea
---

<!-- This article was published on DEV on 2026-12-28: https://dev.to/mustafaridny/docker-multi-stage-builds-smaller-safer-images-32ea -->

# Docker Multi-Stage Builds: Smaller, Safer Images

Most Docker images I review in production are far bigger than they need to be. They include build tools, source code, package caches, test dependencies, and sometimes credentials — none of which the running application needs.

Multi-stage builds fix this. You build the application in one stage and copy only the finished artifact into a small, clean runtime image.

## Why this matters

A smaller image is not just cosmetic:

- It pulls faster in CI/CD and at deploy time
- It has a smaller attack surface — fewer packages means fewer vulnerabilities
- It is easier to scan, store, and distribute
- It starts faster in Kubernetes

In production, these differences compound across every deploy, every node, and every pod restart.

## The problem with a single-stage build

```dockerfile
FROM node:20
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build
CMD ["node", "dist/index.js"]
```

This image ships with the full Node image, npm, the source code, and build tooling. The application only needs the compiled output and a Node runtime.

## A multi-stage version

```dockerfile
# Build stage
FROM node:20-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# Runtime stage
FROM node:20-alpine
WORKDIR /app
COPY --from=build /app/dist ./dist
COPY --from=build /app/package*.json ./
RUN npm ci --omit=dev
USER node
CMD ["node", "dist/index.js"]
```

The final image contains only the built application and its production dependencies. The build tools never leave the build stage.

## The same pattern for Python

```dockerfile
# Build stage
FROM python:3.12 AS build
WORKDIR /app
COPY requirements.txt .
RUN pip install --user -r requirements.txt

# Runtime stage
FROM python:3.12-slim
WORKDIR /app
COPY --from=build /root/.local /root/.local
COPY . .
ENV PATH=/root/.local/bin:$PATH
CMD ["python", "app.py"]
```

## A practical checklist

- Use a minimal base image for the runtime stage, such as Alpine or Slim variants
- Copy only the built artifact, not the source tree
- Install only production dependencies in the final stage
- Run as a non-root user
- Add a `.dockerignore` file so build context stays small
- Scan the final image with a tool like Trivy before pushing it

## The pattern I use most

Most of my production Dockerfiles follow the same pattern:

1. **Build stage**: install tools, compile, run tests
2. **Runtime stage**: copy the artifact, install only what it needs to run, use a non-root user
3. **Scan**: check the final image before it reaches a registry

This approach works well for Node, Python, Go, and Java applications, and it fits naturally into a CI/CD pipeline where image size and security scanning are enforced before deployment.

## Final thought

If your image is 1 GB for an application that needs 100 MB to run, the problem is usually not the application — it is the build. Multi-stage builds are a simple, well-supported way to keep production images small, fast, and safer.

---

*This article was originally published on [DEV](https://dev.to/mustafaridny/docker-multi-stage-builds-smaller-safer-images-32ea) on December 28, 2026.*
