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
