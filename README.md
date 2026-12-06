# DevSecOps Demo Application

[![Node.js](https://img.shields.io/badge/Node.js-24-339933?logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![Express](https://img.shields.io/badge/Express-API-000000?logo=express&logoColor=white)](https://expressjs.com/)
[![Docker](https://img.shields.io/badge/Docker-Container-2496ED?logo=docker&logoColor=white)](https://www.docker.com/)
[![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-CI-2088FF?logo=githubactions&logoColor=white)](https://github.com/features/actions)

A small Node.js/Express service used to demonstrate a secure software delivery pipeline.

## Application

The Express service exposes a simple status endpoint:

```http
GET /
```

Example response:

```json
{
  "message": "DevSecOps Demo Application",
  "status": "running"
}
```

## Delivery pipeline

The GitHub Actions workflow under `.github/workflows/ci.yml` is designed to demonstrate:

1. Dependency installation with `npm ci`
2. Automated tests using Jest and Supertest
3. Filesystem dependency/security scanning with Trivy
4. CycloneDX SBOM generation
5. Docker image build and image vulnerability scanning
6. Image publishing to GitHub Container Registry on the protected main branch

The reusable workflow provides a callable Node.js test job.

## Run locally

Prerequisites: Node.js 24 and npm.

```bash
npm ci
npm test
npm start
```

Open `http://localhost:3000`.

## Build the container

```bash
docker build -t devsecops-demo:local .
docker run --rm -p 3000:3000 devsecops-demo:local
```

## GitHub setup

For publishing to GHCR, the workflow uses the repository's `GITHUB_TOKEN`. Ensure the workflow has `packages: write` permission and the repository/package visibility is configured as intended. Azure credentials are not required for this sample because it does not deploy to Azure.

## Security practices

- Keep dependency lock files committed.
- Scan source dependencies and built container images.
- Generate an SBOM for traceability.
- Never store credentials in source files or Docker image layers.
- Publish images only from trusted branch pushes, not untrusted pull-request contexts.
- Pin third-party Actions to reviewed versions or immutable commit SHAs for hardened production pipelines.

## Current scope

This is a minimal demonstration service and pipeline. It is not a production API; authentication, authorization, rate limiting, observability and deployment controls must be added before production use.

## License

See repository license information.

## Image publishing

The default push and pull-request workflow tests, scans, builds the image and publishes the CycloneDX SBOM artifact. GHCR publishing is a separate manual opt-in: run the workflow manually with `publish_image=true` after confirming the repository has package-write permission and the GHCR package is accessible to this repository.
