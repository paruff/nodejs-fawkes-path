# nodejs-fawkes-path



## Overview

This is a Node.js Express microservice following the Fawkes Golden Path. It includes:

- ✅ REST API with health, ready, and info endpoints
- ✅ Prometheus metrics
- ✅ Container image built with Cloud Native Buildpacks
- ✅ Kubernetes manifests
- ✅ CI/CD pipeline via Tekton
- ✅ Unit tests with Jest and BDD tests with Cucumber
- ✅ Security scanning with SonarQube and Trivy

## Prerequisites

- Node.js 24
- npm
- Docker and the `pack` CLI (only to build the image locally)
- kubectl (for deployment)

## Local Development

### Install

```bash
npm install
```

### Run

```bash
# Run in development mode with auto-reload
npm run dev

# Or run in production mode
npm start
```

The service will start on `http://localhost:3000`

### Test

```bash
# Run unit tests
npm test

# Run tests in watch mode
npm run test:watch

# Run BDD tests
npm run test:bdd

# Lint code
npm run lint
npm run lint:fix
```

## API Endpoints

- `GET /` - Root endpoint with service info
- `GET /health` - Health check endpoint
- `GET /ready` - Readiness check endpoint
- `GET /info` - Service information
- `GET /metrics` - Prometheus metrics

## Container Image

The golden path pipeline builds the image with Cloud Native Buildpacks (Paketo), so the repo has no
Dockerfile. The buildpacks start the service from the `start` script in `package.json` (`node src/index.js`).

### Build Image

```bash
pack build nodejs-fawkes-path:dev \
  --builder paketobuildpacks/ubuntu-noble-builder:0.0.249 \
  --env BP_NODE_VERSION='24.*'
```

### Run Container

```bash
docker run -p 3000:3000 nodejs-fawkes-path:dev
```

## Deployment

This service is deployed via GitOps using ArgoCD.

### Deploy to Kubernetes

```bash
# Apply manifests
kubectl apply -f k8s/

# Check deployment status
kubectl get deployment nodejs-fawkes-path
kubectl get pods -l app=nodejs-fawkes-path
```

### ArgoCD

```bash
# Sync with ArgoCD
argocd app sync nodejs-fawkes-path

# Check status
argocd app get nodejs-fawkes-path
```

## Monitoring

- **Metrics**: https://grafana.fawkes.idp/d/nodejs-fawkes-path
- **Logs**: https://grafana.fawkes.idp/explore?ds=loki
- **Traces**: https://grafana.fawkes.idp/explore?ds=tempo
- **Health**: https://nodejs-fawkes-path.fawkes.idp/health

## CI/CD Pipeline

The Tekton golden-path pipeline runs on every commit to `main`:

1. **Build**: Install dependencies
2. **Test**: Run unit and BDD tests
3. **Scan**: SonarQube SAST and Trivy container scan
4. **Package**: Build the image with Cloud Native Buildpacks
5. **Publish**: Push to Harbor registry
5. **Promote**: Open a PR against the GitOps repo

## Project Structure

```
.
├── src/
│   └── index.js            # Main application
├── tests/
│   ├── unit/
│   │   └── index.test.js   # Unit tests
│   └── bdd/
│       ├── features/
│       │   └── health.feature
│       └── step_definitions/
│           └── health_steps.js
├── k8s/
│   ├── deployment.yaml
│   ├── service.yaml
│   └── ingress.yaml
├── tekton-pipeline.yaml
├── package.json
├── jest.config.js
└── catalog-info.yaml
```

## Support

- **Mattermost**: #platform-support
- **Documentation**: https://fawkes.idp/docs
- **Issues**: https://github.com/paruff/fawkes/issues
