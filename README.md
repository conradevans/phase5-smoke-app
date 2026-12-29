# phase5-smoke-app

Minimal, self-contained static website for ReactorLab Phase 5 deployment and rollback acceptance testing.

## Endpoints

- `/` — Static HTML/CSS status page displaying `ReactorLab Deployment Successful` and `Version: v1.0.0`.
- `/healthz` — HTTP `200 ok` health check endpoint.

## Deployment Contract

Configured via `minideploy.json` (`containerPort: 80`, `healthPath: "/healthz"`, `requiredEnvironmentVariables: []`) and a pinned `nginx:stable-alpine` `Dockerfile` with zero external runtime dependencies, secrets, or databases.
