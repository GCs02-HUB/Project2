# GC

GC is a task board built with React, TypeScript, and Vite. Tasks are stored in the browser's localStorage, so there is no backend server.

## Application details

| Item | Value |
|---|---|
| Framework | React 18 + TypeScript + Vite |
| Start command (dev) | `npm run dev` |
| Build command | `npm run build` (output in `dist/`) |
| Dev port | 5173 |
| Container port | 8080 (nginx serves the built files) |
| Host port (EC2) | 80 |
| Environment variables | None required |

## Run locally

Requires Node.js 22 or newer.

```bash
npm ci
npm run build
npm run dev        # open http://localhost:5173
```

## Run with Docker

```bash
docker build -t gc:local .
docker run -d --name gc-app -p 80:8080 gc:local
curl -i http://localhost
```

## CI/CD pipeline

The `Jenkinsfile` runs these stages on every push to GitHub:

1. Checkout source
2. Build Docker image, tagged `<build-number>-<git-sha>`
3. Security scan with Trivy
4. Push image to Docker Hub
5. Deploy to EC2 (replaces the running container)
6. Health check (Docker HEALTHCHECK plus a curl request)
7. On failure, roll back to the previous image

Docker Hub credentials are stored in Jenkins as `dockerhub-creds`. They are never written in code.

## Resource limits

The container is capped at `--memory=256m --cpus=0.5`. GC is static HTML, JavaScript, and CSS, so nginx needs only a few megabytes of memory. The limits keep the app from taking resources needed by Jenkins on the same instance.
