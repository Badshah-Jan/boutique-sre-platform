# Boutique SRE Platform

![CI - Frontend Security Scan](https://github.com/Badshah-Jan/boutique-sre-platform/actions/workflows/ci-frontend.yml/badge.svg)

A hardened SRE/DevOps platform re-engineered on top of Google's open-source [Online Boutique (`microservices-demo`)](https://github.com/GoogleCloudPlatform/microservices-demo).

> **Note:** The core application source code originates from Google's `microservices-demo`. This repository focuses strictly on **container hardening, automated vulnerability scanning (CI), and least-privilege Kubernetes manifest design**.

---

## Completed Work

### 1. Container Hardening (`src/frontend/Dockerfile`)
* Switched final runtime stage to **`gcr.io/distroless/static:nonroot`** to eliminate shell/package-manager attack surface.
* Enforced non-root execution (`USER nonroot:nonroot`).
* Verified **0 HIGH/CRITICAL vulnerabilities** using **Trivy** (`debian 13.8` OS packages and Go binary `src/server`).

### 2. Automated CI Security Pipeline (`.github/workflows/ci-frontend.yml`)
* Runs automatically on `push` to `main` (scoped to `src/frontend/**` and workflow changes) and pull requests.
* Builds the hardened `frontend` Docker image on GitHub Actions.
* Executes **Trivy** vulnerability scanning and **fails the build** (`exit-code: '1'`) if any fixable `HIGH` or `CRITICAL` vulnerabilities are found.

### 3. Hardened Kubernetes Manifest (`k8s/base/frontend.yaml`)
* **Deployment (`replicas: 2`)** configured with:
  * `runAsNonRoot: true` and `seccompProfile: RuntimeDefault` at pod level.
  * `allowPrivilegeEscalation: false` and `capabilities.drop: ["ALL"]` at container level.
  * Explicit CPU/memory `requests` (`100m` / `128Mi`) and `limits` (`300m` / `256Mi`).
* **Service (`ClusterIP`)** exposing port `80` → `targetPort: 8080`.

---

## Roadmap
- [x] `frontend` — non-root distroless Dockerfile, Trivy 0 CVEs, CI scan, K8s manifest
- [ ] Harden remaining microservices (`productcatalogservice`, `cartservice`, etc.)
- [ ] Add Kubernetes network policies & readiness/liveness probes
- [ ] Deploy and validate on a local Kubernetes cluster (`kind` / `k3s`)

---

## Tech Stack
* **Containers:** Docker (multi-stage, distroless)
* **Security:** Trivy
* **CI/CD:** GitHub Actions
* **Orchestration:** Kubernetes (YAML manifests)
