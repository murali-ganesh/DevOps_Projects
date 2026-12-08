# Internal Base-Image Factory & Image Promotion SOP

[![OS](https://img.shields.io/badge/Base_OS-Ubuntu_26.04_LTS-E95420?logo=ubuntu&logoColor=white)](https://ubuntu.com/)
[![Docker](https://img.shields.io/badge/Container-Docker-2496ED?logo=docker&logoColor=white)](https://www.docker.com/)
[![Security](https://img.shields.io/badge/Security-Non--Root_UID_10001-2EA44F)](#security--hardening-standards)
[![SOP](https://img.shields.io/badge/SOP-PLT--SOP--006-blue)](#image-promotion-sop-build-once-promote-by-tag)

A standardized, security-hardened container base-image factory and immutable release promotion workflow (`PLT-SOP-006`). Built to eliminate image sprawl, enforce non-root execution (`UID 10001`), standardize OCI metadata for vulnerability traceability, and promote artifacts across `dev` → `staging` → `prod` via tag re-pointing without rebuilding.

---

## Table of Contents

- [Problem Statement](#problem-statement)
- [Architecture & Image Hierarchy](#architecture--image-hierarchy)
- [Repository Structure](#repository-structure)
- [Security & Hardening Standards](#security--hardening-standards)
- [Image Promotion SOP (Build Once, Promote by Tag)](#image-promotion-sop-build-once-promote-by-tag)
- [Quick Start & Build Instructions](#quick-start--build-instructions)
- [Verification & Inventory Auditing](#verification--inventory-auditing)
- [Patch Management & Rollback Strategy](#patch-management--rollback-strategy)

---

## Problem Statement

When engineering teams independently build from `FROM ubuntu:latest`, organizations face:
- **Inconsistent configurations:** Divergent timezones, locales, and duplicated system packages bloating images to 1 GB+.
- **Security exposure:** Containers running as `root` (`UID 0`) by default with unnecessary build tools left inside runtime layers.
- **Zero traceability:** Inability to quickly audit which downstream microservices inherit a vulnerable OS or runtime library during a CVE disclosure.
- **Configuration drift across environments:** Rebuilding images per environment (`dev`, `staging`, `prod`) invalidates QA verification by producing different binary artifacts.

**Solution:** A layered base-image factory maintained by Platform Engineering paired with a strict digest-preserving promotion SOP.

---

## Architecture & Image Hierarchy

All downstream application images inherit security controls, timezone configuration (`Asia/Kolkata`), CA certificates, and OCI lineage labels from a pinned upstream OS base.

```mermaid
flowchart TD
    U["ubuntu:26.04 (Upstream, Pinned)"] --> B["acme/base:1.x\n(Hardened, Non-Root UID 10001, CA Certs, TZ, OCI Labels)"]
    B --> R1["acme/python-runtime:1.x\n(Python 3 + Isolated Virtualenv)"]
    B --> R2["acme/java-runtime:1.x\n(JRE Runtime)"]
    R1 --> A1["team-a/orders-api:2.3.1\n(Healthchecked Microservice)"]
    R2 --> A2["team-b/billing:4.0.0"]
```

---

## Repository Structure

```text
image-factory/
├── base/
│   └── Dockerfile              # Hardened Ubuntu 26.04 org base image (acme/base)
├── python-runtime/
│   └── Dockerfile              # Python 3 runtime with pre-configured venv (acme/python-runtime)
├── sample-app/
│   ├── app.py                  # Lightweight HTTP service demonstrating inheritance
│   └── Dockerfile              # Non-root application image with HEALTHCHECK (team-a/orders-api)
├── docs/
│   ├── BASE-IMAGE-STANDARD.md  # Engineering standards & image size benchmarks
│   └── PROMOTION-SOP.md        # PLT-SOP-006 promotion gates & rollback runbook
└── README.md
```

---

## Security & Hardening Standards

Every image produced by the factory adheres to eight non-negotiable engineering rules:

| # | Standard | Implementation | Engineering Purpose |
| :--- | :--- | :--- | :--- |
| **1** | **Pinned Upstream Tag** | `FROM ubuntu:26.04` (never `:latest`) | Guarantees deterministic, reproducible builds. |
| **2** | **Non-Root Execution** | Fixed `appuser` (`UID 10001`) & `appgroup` (`GID 10001`) | Reduces container breakout blast radius and aligns host bind-mount permissions. |
| **3** | **Minimal Attack Surface** | `--no-install-recommends`, no compilers/shells in runtime | Minimizes CVE footprint and image size. |
| **4** | **OCI Metadata Labels** | `org.opencontainers.image.*` including `base.name` | Enables automated dependency graphing and CVE impact inventory. |
| **5** | **Single Cleaned `RUN` Layer** | Chained `apt-get` + `rm -rf /var/lib/apt/lists/*` | Prevents orphaned apt cache bloat in intermediate layers. |
| **6** | **Non-Interactive Builds** | `DEBIAN_FRONTEND=noninteractive` | Prevents build hangs on package configuration prompts. |
| **7** | **Zero Embedded Secrets** | No credentials, tokens, or keys in `ARG`/`ENV`/`COPY` | Eliminates secret persistence in immutable image layers. |
| **8** | **Monthly Patch Cadence** | Scheduled `--no-cache` rebuilds bumping patch version | Maintains continuous OS & CA certificate hygiene. |

---

## Image Promotion SOP (Build Once, Promote by Tag)

> **Reference:** `PLT-SOP-006` — *Base Image Build, Versioning, and Promotion*

An image is built **once** as a release candidate (`-rc1`) and promoted across environments strictly by re-tagging and pushing the **exact same image digest**.

| Stage | Tag | Promotion Gate |
| :--- | :--- | :--- |
| **Build** | `acme/base:1.0.0-rc1` | Automated build passes; image size within budget; non-root check passes. |
| **Development** | `acme/base:dev` | Container smoke tests (`id`, `TZ`, TLS/CA verification) succeed. |
| **Staging** | `acme/base:staging` | Downstream runtime and sample application images build and pass healthchecks. |
| **Production** | `acme/base:1.0.0` & `acme/base:prod` | Platform Engineering lead sign-off. |

---

## Quick Start & Build Instructions

### Prerequisites
- Ubuntu 26.04 LTS host with Docker Engine installed
- `jq` installed for JSON inspection (`sudo apt-get install -y jq`)
- Docker Hub or private OCI registry credentials

### 1. Build the Organization Base Image
```bash
cd base
docker build \
  --build-arg BUILD_DATE="$(date -u +%Y-%m-%dT%H:%M:%SZ)" \
  --build-arg BASE_VERSION=1.0.0 \
  -t acme/base:1.0.0-rc1 .
```

### 2. Build the Python Runtime Image
```bash
cd ../python-runtime
docker build -t acme/python-runtime:1.0.0-rc1 .
```

### 3. Build & Run the Sample Application
```bash
cd ../sample-app
docker build -t team-a/orders-api:2.3.1 .
docker run -d --name orders -p 8080:8080 team-a/orders-api:2.3.1

# Verify endpoint and container health status
curl -s http://localhost:8080
docker inspect --format '{{.State.Health.Status}}' orders
```

### 4. Promote Across Environments (Without Rebuilding)
```bash
export DH_USER="<your-dockerhub-username>"
docker login

docker tag acme/base:1.0.0-rc1 $DH_USER/acme-base:1.0.0-rc1
docker push $DH_USER/acme-base:1.0.0-rc1

# Promote through gates using identical digest
for stage in dev staging 1.0.0 prod; do
  docker tag $DH_USER/acme-base:1.0.0-rc1 $DH_USER/acme-base:$stage
  docker push $DH_USER/acme-base:$stage
done
```

---

## Verification & Inventory Auditing

### Hardening & Non-Root Checks
```bash
docker run --rm acme/base:1.0.0-rc1 id
# Expected: uid=10001(appuser) gid=10001(appgroup) groups=10001(appgroup)

docker run --rm acme/base:1.0.0-rc1 sh -c 'touch /etc/test 2>&1 || echo "Write correctly denied"'
docker exec orders id
# Expected: uid=10001(appuser) inherited down to the application runtime
```

### Digest Equality Proof
Confirm all promoted tags point to the exact same immutable artifact:
```bash
for tag in 1.0.0-rc1 dev staging 1.0.0 prod; do
  echo -n "$tag -> "
  docker inspect --format '{{.Id}}' $DH_USER/acme-base:$tag
done
```

### Lineage & CVE Impact Inventory
Query OCI labels across local images to identify every image built on top of `acme/base`:
```bash
docker images --format '{{.Repository}}:{{.Tag}}' | while read -r img; do
  base=$(docker inspect --format '{{index .Config.Labels "org.opencontainers.image.base.name"}}' "$img" 2>/dev/null)
  [ -n "$base" ] && [ "$base" != "<no value>" ] && echo "$img  <--  $base"
done
```

---

## Patch Management & Rollback Strategy

- **Routine Monthly Patching (`1.0.0` → `1.0.1`):** Rebuild `acme/base` with `--no-cache` to pull the latest Ubuntu security updates, rebuild dependent runtime/app images, validate in `staging`, and advance the `:prod` tag.
- **Emergency Rollback:** Re-tag `:prod` back to the last known good semantic version (e.g., `docker tag $DH_USER/acme-base:1.0.0 $DH_USER/acme-base:prod && docker push $DH_USER/acme-base:prod`) and notify downstream teams.
- **Breaking Changes (`2.0.0`):** Major OS upgrades or UID/package removals require a major version bump and a 30-day consumer migration window.
