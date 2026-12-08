# Internal Base-Image Factory & Promotion SOP (`PLT-SOP-006`)

A standardized, security-hardened container base-image factory on **Ubuntu 26.04 LTS** with an immutable **build-once, promote-by-tag** release workflow (`dev` → `staging` → `prod`).

## 1. Overview & Architecture

To eliminate root containers, bloated images, and untracked dependencies across teams, Platform Engineering maintains a layered image hierarchy where downstream apps inherit hardening, CA certificates, `Asia/Kolkata` timezone, fixed non-root `UID 10001`, and OCI lineage labels.

```mermaid
flowchart LR
    U["ubuntu:26.04 (Pinned)"] --> B["acme/base:1.x (Non-Root UID 10001)"]
    B --> R["acme/python-runtime:1.x"]
    R --> A["team-a/orders-api:2.3.1"]
```

### Repository Structure

```text
image-factory/
├── base/Dockerfile            # Hardened org base image (acme/base)
├── python-runtime/Dockerfile  # Python 3 + isolated venv (acme/python-runtime)
├── sample-app/                # Sample microservice proving inheritance + HEALTHCHECK
└── docs/                      # BASE-IMAGE-STANDARD.md & PROMOTION-SOP.md
```

---

## 2. Core Engineering Standards

| Rule | Implementation | Purpose |
| :--- | :--- | :--- |
| **Pinned Upstream** | `FROM ubuntu:26.04` (never `:latest`) | Reproducible builds |
| **Non-Root User** | Fixed `appuser` (`UID 10001` / `GID 10001`) | Reduced blast radius & predictable host mounts |
| **Clean Single Layer** | Chained `apt-get` + `--no-install-recommends` + cache wipe | Minimal image size & attack surface |
| **OCI Labels** | `org.opencontainers.image.base.name`, `version`, `created` | Instant CVE blast-radius auditing |
| **Zero Secrets** | No credentials in `ARG`, `ENV`, or `COPY` | Prevents secret leakage in image layers |
| **Monthly Hygiene** | Monthly `--no-cache` patch rebuilds (`1.0.0` → `1.0.1`) | Continuous OS & CA cert updates |

---

## 3. Image Promotion SOP (Build Once, Promote by Tag)

Images are built **once** (`-rc1`) and promoted across stages strictly via `docker tag` + `docker push`—preserving the **exact same image digest** from test to production.

| Stage | Tag | Gate |
| :--- | :--- | :--- |
| **Build** | `acme/base:1.0.0-rc1` | Build succeeds, size budget met |
| **Dev** | `acme/base:dev` | Smoke tests (`id`, `TZ`, TLS) pass |
| **Staging** | `acme/base:staging` | Child runtime & app builds + healthchecks pass |
| **Prod** | `acme/base:1.0.0` & `acme/base:prod` | Platform lead approval |

---

## 4. Quick Start & Verification

### Build the Chain
```bash
# 1. Org Base
docker build --build-arg BUILD_DATE="$(date -u +%Y-%m-%dT%H:%M:%SZ)" \
  -t acme/base:1.0.0-rc1 ./base

# 2. Python Runtime & Sample App
docker build -t acme/python-runtime:1.0.0-rc1 ./python-runtime
docker build -t team-a/orders-api:2.3.1 ./sample-app
```

### Promote Without Rebuilding
```bash
export DH_USER="<dockerhub-user>"
docker tag acme/base:1.0.0-rc1 $DH_USER/acme-base:1.0.0-rc1
docker push $DH_USER/acme-base:1.0.0-rc1

for tag in dev staging 1.0.0 prod; do
  docker tag $DH_USER/acme-base:1.0.0-rc1 $DH_USER/acme-base:$tag
  docker push $DH_USER/acme-base:$tag
done
```

### Audit Hardening, Digest Equality & Lineage
```bash
# Verify non-root execution (must return uid=10001)
docker run --rm acme/base:1.0.0-rc1 id

# Verify all promoted tags share one identical Image ID
for t in 1.0.0-rc1 dev staging 1.0.0 prod; do
  echo "$t -> $(docker inspect --format '{{.Id}}' $DH_USER/acme-base:$t)"
done

# Trace all local images built on acme/base
docker images --format '{{.Repository}}:{{.Tag}}' | while read -r img; do
  base=$(docker inspect --format '{{index .Config.Labels "org.opencontainers.image.base.name"}}' "$img" 2>/dev/null)
  [ -n "$base" ] && [ "$base" != "<no value>" ] && echo "$img <-- $base"
done
```

### Rollback Policy
Repoint `:prod` to the previous known-good semantic version (`docker tag $DH_USER/acme-base:1.0.0 $DH_USER/acme-base:prod && docker push $DH_USER/acme-base:prod`) and notify consuming teams.
