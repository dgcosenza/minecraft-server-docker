# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

Maintained by **Daniel G. Cosenza from FNX Labs**.

## [Unreleased]

<!-- changelog:auto -->

## [2026.12.2] — 2027-01-01

### Automated Daily Build
- Verified components: Base OS `Debian 13.8 (trixie-slim)`, Java Runtime `Eclipse Temurin jdk-25.0.5.1+2 (JRE)`, itzg/docker-minecraft-server `2026.12.2`, itzg/mc-image-helper `1.85.0 (source-built, patched deps)`, itzg/mc-monitor `1.22.0 (source-built)`, itzg/mc-server-runner `1.18.2 (source-built)`, itzg/rcon-cli `1.10.0 (source-built)`, itzg/restify `1.7.23 (source-built)`.
- Architectures verified: `linux/amd64, linux/arm64` (native smoke tests + Dive efficiency gate).
- Upstream changes:
  - **itzg/docker-minecraft-server:** `2026.12.2` -> `2026.12.2` (commit `09075b1dd5e6`)
  - **Upstream version changed:** `no`
  - **Eclipse Temurin 25 JRE:** `jdk-25.0.5.1+2` (amd64 & arm64 verified via Adoptium API)
  - **Source-built helpers:** `mc-image-helper 1.85.0`, `mc-monitor 1.22.0`, `mc-server-runner 1.18.2`, `rcon-cli 1.10.0`, `restify 1.7.23`
  - **Java security overrides:** `micrometer-core 1.16.10`, `bcprov-jdk18on 1.87`, `scala-library 2.13.18`, `tools.jackson.core 3.1.10`, `logback 1.5.38`, `classgraph 4.8.202`, `kot...
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (30 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR + GitLab): `dgcosenza/minecraft-server@sha256:5a904fe486102bbac6d29bf47d91ec5e593539d80db1b6e5c53f08683844a580` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).

---

## [2026.12.2] — 2026-12-31

### Automated Daily Build
- Verified components: Base OS `Debian 13.8 (trixie-slim)`, Java Runtime `Eclipse Temurin jdk-25.0.5.1+2 (JRE)`, itzg/docker-minecraft-server `2026.12.2`, itzg/mc-image-helper `1.85.0 (source-built, patched deps)`, itzg/mc-monitor `1.22.0 (source-built)`, itzg/mc-server-runner `1.18.2 (source-built)`, itzg/rcon-cli `1.10.0 (source-built)`, itzg/restify `1.7.23 (source-built)`.
- Architectures verified: `linux/amd64, linux/arm64` (native smoke tests + Dive efficiency gate).
- Upstream changes:
  - **itzg/docker-minecraft-server:** `2026.12.2` -> `2026.12.2` (commit `09075b1dd5e6`)
  - **Upstream version changed:** `no`
  - **Eclipse Temurin 25 JRE:** `jdk-25.0.5.1+2` (amd64 & arm64 verified via Adoptium API)
  - **Source-built helpers:** `mc-image-helper 1.85.0`, `mc-monitor 1.22.0`, `mc-server-runner 1.18.2`, `rcon-cli 1.10.0`, `restify 1.7.23`
  - **Java security overrides:** `micrometer-core 1.16.10`, `bcprov-jdk18on 1.87`, `scala-library 2.13.18`, `tools.jackson.core 3.1.10`, `logback 1.5.38`, `classgraph 4.8.202`, `kot...
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (30 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR + GitLab): `dgcosenza/minecraft-server@sha256:c0cbe22dff3260a03c1ec2b29cb7f16e25904e84243e3a41a728762730d679b5` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).

---

## [2026.12.2] — 2026-12-30

### Automated Daily Build
- Verified components: Base OS `Debian 13.8 (trixie-slim)`, Java Runtime `Eclipse Temurin jdk-25.0.5.1+2 (JRE)`, itzg/docker-minecraft-server `2026.12.2`, itzg/mc-image-helper `1.84.1 (source-built, patched deps)`, itzg/mc-monitor `1.22.0 (source-built)`, itzg/mc-server-runner `1.18.2 (source-built)`, itzg/rcon-cli `1.10.0 (source-built)`, itzg/restify `1.7.23 (source-built)`.
- Architectures verified: `linux/amd64, linux/arm64` (native smoke tests + Dive efficiency gate).
- Upstream changes:
  - **itzg/docker-minecraft-server:** `2026.12.2` -> `2026.12.2` (commit `09075b1dd5e6`)
  - **Upstream version changed:** `no`
  - **Eclipse Temurin 25 JRE:** `jdk-25.0.5.1+2` (amd64 & arm64 verified via Adoptium API)
  - **Source-built helpers:** `mc-image-helper 1.84.1`, `mc-monitor 1.22.0`, `mc-server-runner 1.18.2`, `rcon-cli 1.10.0`, `restify 1.7.23`
  - **Java security overrides:** `micrometer-core 1.16.10`, `bcprov-jdk18on 1.87`, `scala-library 2.13.18`, `tools.jackson.core 3.1.10`, `logback 1.5.38`, `classgraph 4.8.202`, `kot...
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (30 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR + GitLab): `dgcosenza/minecraft-server@sha256:d117635cac1a0c309fea1e957ebf224a479a7bd7a467cfc2ebc4e499031180f1` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).

---

## [2026.12.2] — 2026-12-29

### Automated Daily Build
- Verified components: Base OS `Debian 13.8 (trixie-slim)`, Java Runtime `Eclipse Temurin jdk-25.0.5.1+2 (JRE)`, itzg/docker-minecraft-server `2026.12.2`, itzg/mc-image-helper `1.84.1 (source-built, patched deps)`, itzg/mc-monitor `1.22.0 (source-built)`, itzg/mc-server-runner `1.18.2 (source-built)`, itzg/rcon-cli `1.10.0 (source-built)`, itzg/restify `1.7.23 (source-built)`.
- Architectures verified: `linux/amd64, linux/arm64` (native smoke tests + Dive efficiency gate).
- Upstream changes:
  - **itzg/docker-minecraft-server:** `2026.12.1` -> `2026.12.2` (commit `09075b1dd5e6`)
  - **Upstream version changed:** `yes`
  - **Eclipse Temurin 25 JRE:** `jdk-25.0.5.1+2` (amd64 & arm64 verified via Adoptium API)
  - **Source-built helpers:** `mc-image-helper 1.84.1`, `mc-monitor 1.22.0`, `mc-server-runner 1.18.2`, `rcon-cli 1.10.0`, `restify 1.7.23`
  - **Java security overrides:** `micrometer-core 1.16.10`, `bcprov-jdk18on 1.87`, `scala-library 2.13.18`, `tools.jackson.core 3.1.10`, `logback 1.5.38`, `classgraph 4.8.202`, `kot...
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (29 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR + GitLab): `dgcosenza/minecraft-server@sha256:f9d2e5a48e7a9cca67ee70b9d3f3cb19ddb51466e68fb4d0c7ce492f55b07c4f` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).
---

## [2026.12.1] — 2026-12-27

### Automated Daily Build
- Verified components: Base OS `Debian 13.8 (trixie-slim)`, Java Runtime `Eclipse Temurin jdk-25.0.5.1+2 (JRE)`, itzg/docker-minecraft-server `2026.12.1`, itzg/mc-image-helper `1.84.0 (source-built, patched deps)`, itzg/mc-monitor `1.22.0 (source-built)`, itzg/mc-server-runner `1.18.2 (source-built)`, itzg/rcon-cli `1.10.0 (source-built)`, itzg/restify `1.7.23 (source-built)`.
- Architectures verified: `linux/amd64, linux/arm64` (native smoke tests + Dive efficiency gate).
- Upstream changes:
  - **itzg/docker-minecraft-server:** `2026.12.1` -> `2026.12.1` (commit `ffe97c2f2ec2`)
  - **Upstream version changed:** `no`
  - **Eclipse Temurin 25 JRE:** `jdk-25.0.5.1+2` (amd64 & arm64 verified via Adoptium API)
  - **Source-built helpers:** `mc-image-helper 1.84.0`, `mc-monitor 1.22.0`, `mc-server-runner 1.18.2`, `rcon-cli 1.10.0`, `restify 1.7.23`
  - **Java security overrides:** `micrometer-core 1.16.10`, `bcprov-jdk18on 1.87`, `scala-library 2.13.18`, `tools.jackson.core 3.1.10`, `logback 1.5.38`, `classgraph 4.8.202`, `kot...
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (29 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR + GitLab): `dgcosenza/minecraft-server@sha256:34444cd9a0136b4fcbbb13d1a8c39c6277395fe99f0958607bb8b43747ecb373` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).

---

## [2026.12.1] — 2026-12-26

### Automated Daily Build
- Verified components: Base OS `Debian 13.8 (trixie-slim)`, Java Runtime `Eclipse Temurin jdk-25.0.5.1+2 (JRE)`, itzg/docker-minecraft-server `2026.12.1`, itzg/mc-image-helper `1.84.0 (source-built, patched deps)`, itzg/mc-monitor `1.22.0 (source-built)`, itzg/mc-server-runner `1.18.2 (source-built)`, itzg/rcon-cli `1.10.0 (source-built)`, itzg/restify `1.7.23 (source-built)`.
- Architectures verified: `linux/amd64, linux/arm64` (native smoke tests + Dive efficiency gate).
- Upstream changes:
  - **itzg/docker-minecraft-server:** `2026.12.1` -> `2026.12.1` (commit `ffe97c2f2ec2`)
  - **Upstream version changed:** `no`
  - **Eclipse Temurin 25 JRE:** `jdk-25.0.5.1+2` (amd64 & arm64 verified via Adoptium API)
  - **Source-built helpers:** `mc-image-helper 1.84.0`, `mc-monitor 1.22.0`, `mc-server-runner 1.18.2`, `rcon-cli 1.10.0`, `restify 1.7.23`
  - **Java security overrides:** `micrometer-core 1.16.10`, `bcprov-jdk18on 1.87`, `scala-library 2.13.18`, `tools.jackson.core 3.1.10`, `logback 1.5.38`, `classgraph 4.8.202`, `kot...
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (29 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR + GitLab): `dgcosenza/minecraft-server@sha256:fdadff882cbd1a7220bff4244cc7bd94149bd270ef7aa56514e5bd3c6a43b05f` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).
---

## [2026.12.1] — 2026-12-25

### Automated Daily Build
- Verified components: Base OS `Debian 13.8 (trixie-slim)`, Java Runtime `Eclipse Temurin jdk-25.0.5.1+2 (JRE)`, itzg/docker-minecraft-server `2026.12.1`, itzg/mc-image-helper `1.84.0 (source-built, patched deps)`, itzg/mc-monitor `1.22.0 (source-built)`, itzg/mc-server-runner `1.18.2 (source-built)`, itzg/rcon-cli `1.10.0 (source-built)`, itzg/restify `1.7.23 (source-built)`.
- Architectures verified: `linux/amd64, linux/arm64` (native smoke tests + Dive efficiency gate).
- Upstream changes:
  - **itzg/docker-minecraft-server:** `2026.12.1` -> `2026.12.1` (commit `ffe97c2f2ec2`)
  - **Upstream version changed:** `no`
  - **Eclipse Temurin 25 JRE:** `jdk-25.0.5.1+2` (amd64 & arm64 verified via Adoptium API)
  - **Source-built helpers:** `mc-image-helper 1.84.0`, `mc-monitor 1.22.0`, `mc-server-runner 1.18.2`, `rcon-cli 1.10.0`, `restify 1.7.23`
  - **Java security overrides:** `micrometer-core 1.16.10`, `bcprov-jdk18on 1.87`, `scala-library 2.13.18`, `tools.jackson.core 3.1.10`, `logback 1.5.38`, `classgraph 4.8.201`, `kot...
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (29 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR + GitLab): `dgcosenza/minecraft-server@sha256:87af95172f86dec4064307bbfac8abe761679ad4aed440e8f7e653a8e06adc4d` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).
---

## [2026.12.1] — 2026-12-24

### Automated Daily Build
- Verified components: Base OS `Debian 13.8 (trixie-slim)`, Java Runtime `Eclipse Temurin jdk-25.0.5.1+2 (JRE)`, itzg/docker-minecraft-server `2026.12.1`, itzg/mc-image-helper `1.84.0 (source-built, patched deps)`, itzg/mc-monitor `1.22.0 (source-built)`, itzg/mc-server-runner `1.18.2 (source-built)`, itzg/rcon-cli `1.10.0 (source-built)`, itzg/restify `1.7.23 (source-built)`.
- Architectures verified: `linux/amd64, linux/arm64` (native smoke tests + Dive efficiency gate).
- Upstream changes:
  - **itzg/docker-minecraft-server:** `2026.12.1` -> `2026.12.1` (commit `ffe97c2f2ec2`)
  - **Upstream version changed:** `no`
  - **Eclipse Temurin 25 JRE:** `jdk-25.0.5.1+2` (amd64 & arm64 verified via Adoptium API)
  - **Source-built helpers:** `mc-image-helper 1.84.0`, `mc-monitor 1.22.0`, `mc-server-runner 1.18.2`, `rcon-cli 1.10.0`, `restify 1.7.23`
  - **Java security overrides:** `micrometer-core 1.16.10`, `bcprov-jdk18on 1.87`, `scala-library 2.13.18`, `tools.jackson.core 3.1.10`, `logback 1.5.38`, `classgraph 4.8.201`, `kot...
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (29 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR + GitLab): `dgcosenza/minecraft-server@sha256:eb917002ba86487898463a5df9f82101330e2e75364f03cf1a7ac8b5e68845ec` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).

---

## [2026.12.1] — 2026-12-23

### Automated Daily Build
- Verified components: Base OS `Debian 13.8 (trixie-slim)`, Java Runtime `Eclipse Temurin jdk-25.0.5.1+2 (JRE)`, itzg/docker-minecraft-server `2026.12.1`, itzg/mc-image-helper `1.84.0 (source-built, patched deps)`, itzg/mc-monitor `1.22.0 (source-built)`, itzg/mc-server-runner `1.18.1 (source-built)`, itzg/rcon-cli `1.10.0 (source-built)`, itzg/restify `1.7.23 (source-built)`.
- Architectures verified: `linux/amd64, linux/arm64` (native smoke tests + Dive efficiency gate).
- Upstream changes:
  - **itzg/docker-minecraft-server:** `2026.12.1` -> `2026.12.1` (commit `ffe97c2f2ec2`)
  - **Upstream version changed:** `no`
  - **Eclipse Temurin 25 JRE:** `jdk-25.0.5.1+2` (amd64 & arm64 verified via Adoptium API)
  - **Source-built helpers:** `mc-image-helper 1.84.0`, `mc-monitor 1.22.0`, `mc-server-runner 1.18.1`, `rcon-cli 1.10.0`, `restify 1.7.23`
  - **Java security overrides:** `micrometer-core 1.16.10`, `bcprov-jdk18on 1.87`, `scala-library 2.13.18`, `tools.jackson.core 3.1.10`, `logback 1.5.38`, `classgraph 4.8.201`, `kot...
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (29 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR + GitLab): `dgcosenza/minecraft-server@sha256:c3c10fd64be5060193e21569c1d0540b1f43356c98b4029e358366177dbbff0f` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).
---

## [2026.12.1] — 2026-12-22

### Automated Daily Build
- Verified components: Base OS `Debian 13.8 (trixie-slim)`, Java Runtime `Eclipse Temurin jdk-25.0.5.1+2 (JRE)`, itzg/docker-minecraft-server `2026.12.1`, itzg/mc-image-helper `1.83.0 (source-built, patched deps)`, itzg/mc-monitor `1.22.0 (source-built)`, itzg/mc-server-runner `1.18.1 (source-built)`, itzg/rcon-cli `1.10.0 (source-built)`, itzg/restify `1.7.23 (source-built)`.
- Architectures verified: `linux/amd64, linux/arm64` (native smoke tests + Dive efficiency gate).
- Upstream changes:
  - **itzg/docker-minecraft-server:** `2026.12.0` -> `2026.12.1` (commit `ffe97c2f2ec2`)
  - **Upstream version changed:** `yes`
  - **Eclipse Temurin 25 JRE:** `jdk-25.0.5.1+2` (amd64 & arm64 verified via Adoptium API)
  - **Source-built helpers:** `mc-image-helper 1.83.0`, `mc-monitor 1.22.0`, `mc-server-runner 1.18.1`, `rcon-cli 1.10.0`, `restify 1.7.23`
  - **Java security overrides:** `micrometer-core 1.16.10`, `bcprov-jdk18on 1.87`, `scala-library 2.13.18`, `tools.jackson.core 3.1.10`, `logback 1.5.38`, `classgraph 4.8.201`, `kot...
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (28 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR + GitLab): `dgcosenza/minecraft-server@sha256:93a46a277fc0ba652712b882cef5a9dcb399d2d6f9cb14636a45a0a422b17036` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).
---

## [2026.12.0] — 2026-12-21

### Automated Daily Build
- Verified components: Base OS `Debian 13.8 (trixie-slim)`, Java Runtime `Eclipse Temurin jdk-25.0.5.1+2 (JRE)`, itzg/docker-minecraft-server `2026.12.0`, itzg/mc-image-helper `1.82.2 (source-built, patched deps)`, itzg/mc-monitor `1.22.0 (source-built)`, itzg/mc-server-runner `1.18.1 (source-built)`, itzg/rcon-cli `1.10.0 (source-built)`, itzg/restify `1.7.23 (source-built)`.
- Architectures verified: `linux/amd64, linux/arm64` (native smoke tests + Dive efficiency gate).
- Upstream changes:
  - **itzg/docker-minecraft-server:** `2026.12.0` -> `2026.12.0` (commit `2ad126f9cd9c`)
  - **Upstream version changed:** `no`
  - **Eclipse Temurin 25 JRE:** `jdk-25.0.5.1+2` (amd64 & arm64 verified via Adoptium API)
  - **Source-built helpers:** `mc-image-helper 1.82.2`, `mc-monitor 1.22.0`, `mc-server-runner 1.18.1`, `rcon-cli 1.10.0`, `restify 1.7.23`
  - **Java security overrides:** `micrometer-core 1.16.10`, `bcprov-jdk18on 1.87`, `scala-library 2.13.18`, `tools.jackson.core 3.1.10`, `logback 1.5.38`, `classgraph 4.8.201`, `kot...
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (26 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR + GitLab): `dgcosenza/minecraft-server@sha256:935a2b72bada035c4038cf5a03491abc755dccdfb27de6064c718db6d49edc03` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).
---

## [2026.12.0] — 2026-12-20

### Automated Daily Build
- Verified components: Base OS `Debian 13.8 (trixie-slim)`, Java Runtime `Eclipse Temurin jdk-25.0.5.1+2 (JRE)`, itzg/docker-minecraft-server `2026.12.0`, itzg/mc-image-helper `1.82.2 (source-built, patched deps)`, itzg/mc-monitor `1.22.0 (source-built)`, itzg/mc-server-runner `1.18.1 (source-built)`, itzg/rcon-cli `1.10.0 (source-built)`, itzg/restify `1.7.23 (source-built)`.
- Architectures verified: `linux/amd64, linux/arm64` (native smoke tests + Dive efficiency gate).
- Upstream changes:
  - **itzg/docker-minecraft-server:** `2026.12.0` -> `2026.12.0` (commit `2ad126f9cd9c`)
  - **Upstream version changed:** `no`
  - **Eclipse Temurin 25 JRE:** `jdk-25.0.5.1+2` (amd64 & arm64 verified via Adoptium API)
  - **Source-built helpers:** `mc-image-helper 1.82.2`, `mc-monitor 1.22.0`, `mc-server-runner 1.18.1`, `rcon-cli 1.10.0`, `restify 1.7.23`
  - **Java security overrides:** `micrometer-core 1.16.10`, `bcprov-jdk18on 1.87`, `scala-library 2.13.18`, `tools.jackson.core 3.1.10`, `logback 1.5.38`, `classgraph 4.8.201`, `kot...
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (26 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR + GitLab): `dgcosenza/minecraft-server@sha256:0c144c0ad72fe56496468cd40a8d329ed22da46adf56244820afef1c69143e67` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).

---

## [2026.12.0] — 2026-12-19

### Automated Daily Build
- Verified components: Base OS `Debian 13.8 (trixie-slim)`, Java Runtime `Eclipse Temurin jdk-25.0.5.1+2 (JRE)`, itzg/docker-minecraft-server `2026.12.0`, itzg/mc-image-helper `1.82.2 (source-built, patched deps)`, itzg/mc-monitor `1.22.0 (source-built)`, itzg/mc-server-runner `1.18.1 (source-built)`, itzg/rcon-cli `1.10.0 (source-built)`, itzg/restify `1.7.23 (source-built)`.
- Architectures verified: `linux/amd64, linux/arm64` (native smoke tests + Dive efficiency gate).
- Upstream changes:
  - **itzg/docker-minecraft-server:** `2026.12.0` -> `2026.12.0` (commit `2ad126f9cd9c`)
  - **Upstream version changed:** `no`
  - **Eclipse Temurin 25 JRE:** `jdk-25.0.5.1+2` (amd64 & arm64 verified via Adoptium API)
  - **Source-built helpers:** `mc-image-helper 1.82.2`, `mc-monitor 1.22.0`, `mc-server-runner 1.18.1`, `rcon-cli 1.10.0`, `restify 1.7.23`
  - **Java security overrides:** `micrometer-core 1.16.10`, `bcprov-jdk18on 1.87`, `scala-library 2.13.18`, `tools.jackson.core 3.1.10`, `logback 1.5.38`, `classgraph 4.8.201`, `kot...
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (26 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR + GitLab): `dgcosenza/minecraft-server@sha256:ac634a497ac3bcefbb9daf17c1fe765214e0ed5d0c657bfed274fd644049a556` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).

---

## [2026.12.0] — 2026-12-18

### Automated Daily Build
- Verified components: Base OS `Debian 13.8 (trixie-slim)`, Java Runtime `Eclipse Temurin jdk-25.0.5.1+2 (JRE)`, itzg/docker-minecraft-server `2026.12.0`, itzg/mc-image-helper `1.82.2 (source-built, patched deps)`, itzg/mc-monitor `1.22.0 (source-built)`, itzg/mc-server-runner `1.18.1 (source-built)`, itzg/rcon-cli `1.10.0 (source-built)`, itzg/restify `1.7.23 (source-built)`.
- Architectures verified: `linux/amd64, linux/arm64` (native smoke tests + Dive efficiency gate).
- Upstream changes:
  - **itzg/docker-minecraft-server:** `2026.12.0` -> `2026.12.0` (commit `2ad126f9cd9c`)
  - **Upstream version changed:** `no`
  - **Eclipse Temurin 25 JRE:** `jdk-25.0.5.1+2` (amd64 & arm64 verified via Adoptium API)
  - **Source-built helpers:** `mc-image-helper 1.82.2`, `mc-monitor 1.22.0`, `mc-server-runner 1.18.1`, `rcon-cli 1.10.0`, `restify 1.7.23`
  - **Java security overrides:** `micrometer-core 1.16.10`, `bcprov-jdk18on 1.87`, `scala-library 2.13.18`, `tools.jackson.core 3.1.10`, `logback 1.5.38`, `classgraph 4.8.201`, `kot...
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (24 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR + GitLab): `dgcosenza/minecraft-server@sha256:16a76e72214c06dc693c4e95ba50fdef4c8869f090359687c08de215a07441a1` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).

---

## [2026.12.0] — 2026-12-17

### Automated Daily Build
- Verified components: Base OS `Debian 13.8 (trixie-slim)`, Java Runtime `Eclipse Temurin jdk-25.0.5.1+2 (JRE)`, itzg/docker-minecraft-server `2026.12.0`, itzg/mc-image-helper `1.82.1 (source-built, patched deps)`, itzg/mc-monitor `1.22.0 (source-built)`, itzg/mc-server-runner `1.18.1 (source-built)`, itzg/rcon-cli `1.10.0 (source-built)`, itzg/restify `1.7.23 (source-built)`.
- Architectures verified: `linux/amd64, linux/arm64` (native smoke tests + Dive efficiency gate).
- Upstream changes:
  - **itzg/docker-minecraft-server:** `2026.12.0` -> `2026.12.0` (commit `2ad126f9cd9c`)
  - **Upstream version changed:** `no`
  - **Eclipse Temurin 25 JRE:** `jdk-25.0.5.1+2` (amd64 & arm64 verified via Adoptium API)
  - **Source-built helpers:** `mc-image-helper 1.82.1`, `mc-monitor 1.22.0`, `mc-server-runner 1.18.1`, `rcon-cli 1.10.0`, `restify 1.7.23`
  - **Java security overrides:** `micrometer-core 1.16.9`, `bcprov-jdk18on 1.87`, `scala-library 2.13.18`, `tools.jackson.core 3.1.10`, `logback 1.5.38`, `classgraph 4.8.201`, `kotl...
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (24 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR + GitLab): `dgcosenza/minecraft-server@sha256:7e62cf9b3eeb208930606178a50de8a1de00ef1580c9fa0c02c039bb3f242dba` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).

---

## [2026.12.0] — 2026-12-16

### Automated Daily Build
- Verified components: Base OS `Debian 13.8 (trixie-slim)`, Java Runtime `Eclipse Temurin jdk-25.0.5.1+2 (JRE)`, itzg/docker-minecraft-server `2026.12.0`, itzg/mc-image-helper `1.82.1 (source-built, patched deps)`, itzg/mc-monitor `1.22.0 (source-built)`, itzg/mc-server-runner `1.18.1 (source-built)`, itzg/rcon-cli `1.10.0 (source-built)`, itzg/restify `1.7.23 (source-built)`.
- Architectures verified: `linux/amd64, linux/arm64` (native smoke tests + Dive efficiency gate).
- Upstream changes:
  - **itzg/docker-minecraft-server:** `2026.12.0` -> `2026.12.0` (commit `2ad126f9cd9c`)
  - **Upstream version changed:** `no`
  - **Eclipse Temurin 25 JRE:** `jdk-25.0.5.1+2` (amd64 & arm64 verified via Adoptium API)
  - **Source-built helpers:** `mc-image-helper 1.82.1`, `mc-monitor 1.22.0`, `mc-server-runner 1.18.1`, `rcon-cli 1.10.0`, `restify 1.7.23`
  - **Java security overrides:** `micrometer-core 1.16.9`, `bcprov-jdk18on 1.87`, `scala-library 2.13.18`, `tools.jackson.core 3.1.10`, `logback 1.5.38`, `classgraph 4.8.201`, `kotl...
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (22 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR + GitLab): `dgcosenza/minecraft-server@sha256:d6cd89f3db2e03c89aa8c7b6af4d4418209f4cb9c377e0401f293098fe445804` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).
---

## [2026.12.0] — 2026-12-14

### Automated Daily Build
- Verified components: Base OS `Debian 13.8 (trixie-slim)`, Java Runtime `Eclipse Temurin jdk-25.0.5.1+2 (JRE)`, itzg/docker-minecraft-server `2026.12.0`, itzg/mc-image-helper `1.82.0 (source-built, patched deps)`, itzg/mc-monitor `1.22.0 (source-built)`, itzg/mc-server-runner `1.18.1 (source-built)`, itzg/rcon-cli `1.10.0 (source-built)`, itzg/restify `1.7.23 (source-built)`.
- Architectures verified: `linux/amd64, linux/arm64` (native smoke tests + Dive efficiency gate).
- Upstream changes:
  - **itzg/docker-minecraft-server:** `2026.12.0` -> `2026.12.0` (commit `2ad126f9cd9c`)
  - **Upstream version changed:** `no`
  - **Eclipse Temurin 25 JRE:** `jdk-25.0.5.1+2` (amd64 & arm64 verified via Adoptium API)
  - **Source-built helpers:** `mc-image-helper 1.82.0`, `mc-monitor 1.22.0`, `mc-server-runner 1.18.1`, `rcon-cli 1.10.0`, `restify 1.7.23`
  - **Java security overrides:** `micrometer-core 1.16.9`, `bcprov-jdk18on 1.87`, `scala-library 2.13.18`, `tools.jackson.core 3.1.10`, `logback 1.5.38`, `classgraph 4.8.201`, `kotl...
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (21 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR + GitLab): `dgcosenza/minecraft-server@sha256:eb6d71a0be714f6e2530a7a9b023cfa21691687bc23c17bb27443409d9e516bc` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).

---

## [2026.12.0] — 2026-12-13

### Automated Daily Build
- Verified components: Base OS `Debian 13.8 (trixie-slim)`, Java Runtime `Eclipse Temurin jdk-25.0.5.1+2 (JRE)`, itzg/docker-minecraft-server `2026.12.0`, itzg/mc-image-helper `1.81.1 (source-built, patched deps)`, itzg/mc-monitor `1.21.2 (source-built)`, itzg/mc-server-runner `1.18.1 (source-built)`, itzg/rcon-cli `1.10.0 (source-built)`, itzg/restify `1.7.23 (source-built)`.
- Architectures verified: `linux/amd64, linux/arm64` (native smoke tests + Dive efficiency gate).
- Upstream changes:
  - **itzg/docker-minecraft-server:** `2026.12.0` -> `2026.12.0` (commit `2ad126f9cd9c`)
  - **Upstream version changed:** `no`
  - **Eclipse Temurin 25 JRE:** `jdk-25.0.5.1+2` (amd64 & arm64 verified via Adoptium API)
  - **Source-built helpers:** `mc-image-helper 1.81.1`, `mc-monitor 1.21.2`, `mc-server-runner 1.18.1`, `rcon-cli 1.10.0`, `restify 1.7.23`
  - **Java security overrides:** `micrometer-core 1.16.9`, `bcprov-jdk18on 1.87`, `scala-library 2.13.18`, `tools.jackson.core 3.1.9`, `logback 1.5.38`, `classgraph 4.8.201`, `kotli...
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (21 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR + GitLab): `dgcosenza/minecraft-server@sha256:dd3000a1b4c2230e3d2e0559d8bff814b3b55bcc12c687f2d1f16fb0651d9c93` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).
---

## [2026.12.0] — 2026-12-12

### Automated Daily Build
- Verified components: Base OS `Debian 13.8 (trixie-slim)`, Java Runtime `Eclipse Temurin jdk-25.0.5.1+2 (JRE)`, itzg/docker-minecraft-server `2026.12.0`, itzg/mc-image-helper `1.81.1 (source-built, patched deps)`, itzg/mc-monitor `1.21.1 (source-built)`, itzg/mc-server-runner `1.18.1 (source-built)`, itzg/rcon-cli `1.10.0 (source-built)`, itzg/restify `1.7.23 (source-built)`.
- Architectures verified: `linux/amd64, linux/arm64` (native smoke tests + Dive efficiency gate).
- Upstream changes:
  - **itzg/docker-minecraft-server:** `2026.12.0` -> `2026.12.0` (commit `2ad126f9cd9c`)
  - **Upstream version changed:** `no`
  - **Eclipse Temurin 25 JRE:** `jdk-25.0.5.1+2` (amd64 & arm64 verified via Adoptium API)
  - **Source-built helpers:** `mc-image-helper 1.81.1`, `mc-monitor 1.21.1`, `mc-server-runner 1.18.1`, `rcon-cli 1.10.0`, `restify 1.7.23`
  - **Java security overrides:** `micrometer-core 1.16.9`, `bcprov-jdk18on 1.87`, `scala-library 2.13.18`, `tools.jackson.core 3.1.9`, `logback 1.5.38`, `classgraph 4.8.201`, `kotli...
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (21 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR + GitLab): `dgcosenza/minecraft-server@sha256:178705a924209cf724277ad92a5a134d9265880c22881008451b1aa3064f8f60` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).

---

## [2026.12.0] — 2026-12-11

### Automated Daily Build
- Verified components: Base OS `Debian 13.8 (trixie-slim)`, Java Runtime `Eclipse Temurin jdk-25.0.5.1+2 (JRE)`, itzg/docker-minecraft-server `2026.12.0`, itzg/mc-image-helper `1.81.1 (source-built, patched deps)`, itzg/mc-monitor `1.21.1 (source-built)`, itzg/mc-server-runner `1.18.1 (source-built)`, itzg/rcon-cli `1.10.0 (source-built)`, itzg/restify `1.7.23 (source-built)`.
- Architectures verified: `linux/amd64, linux/arm64` (native smoke tests + Dive efficiency gate).
- Upstream changes:
  - **itzg/docker-minecraft-server:** `2026.12.0` -> `2026.12.0` (commit `2ad126f9cd9c`)
  - **Upstream version changed:** `no`
  - **Eclipse Temurin 25 JRE:** `jdk-25.0.5.1+2` (amd64 & arm64 verified via Adoptium API)
  - **Source-built helpers:** `mc-image-helper 1.81.1`, `mc-monitor 1.21.1`, `mc-server-runner 1.18.1`, `rcon-cli 1.10.0`, `restify 1.7.23`
  - **Java security overrides:** `micrometer-core 1.16.9`, `bcprov-jdk18on 1.87`, `scala-library 2.13.18`, `tools.jackson.core 3.1.9`, `logback 1.5.38`, `classgraph 4.8.201`, `kotli...
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (21 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR + GitLab): `dgcosenza/minecraft-server@sha256:e7b44d228bd4ef06a9ff5ab25c5da12cbfbad99049c38ad801488f945ec955fc` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).

---

## [2026.12.0] — 2026-12-10

### Automated Daily Build
- Verified components: Base OS `Debian 13.8 (trixie-slim)`, Java Runtime `Eclipse Temurin jdk-25.0.5.1+2 (JRE)`, itzg/docker-minecraft-server `2026.12.0`, itzg/mc-image-helper `1.81.1 (source-built, patched deps)`, itzg/mc-monitor `1.21.1 (source-built)`, itzg/mc-server-runner `1.18.0 (source-built)`, itzg/rcon-cli `1.10.0 (source-built)`, itzg/restify `1.7.23 (source-built)`.
- Architectures verified: `linux/amd64, linux/arm64` (native smoke tests + Dive efficiency gate).
- Upstream changes:
  - **itzg/docker-minecraft-server:** `2026.12.0` -> `2026.12.0` (commit `2ad126f9cd9c`)
  - **Upstream version changed:** `no`
  - **Eclipse Temurin 25 JRE:** `jdk-25.0.5.1+2` (amd64 & arm64 verified via Adoptium API)
  - **Source-built helpers:** `mc-image-helper 1.81.1`, `mc-monitor 1.21.1`, `mc-server-runner 1.18.0`, `rcon-cli 1.10.0`, `restify 1.7.23`
  - **Java security overrides:** `micrometer-core 1.16.9`, `bcprov-jdk18on 1.87`, `scala-library 2.13.18`, `tools.jackson.core 3.1.9`, `logback 1.5.38`, `classgraph 4.8.201`, `kotli...
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (21 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR + GitLab): `dgcosenza/minecraft-server@sha256:2749599bc211db16ff06b6898efb8762eace018aed15f189487924ce0fc0ec01` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).

---

## [2026.12.0] — 2026-12-08

### Automated Daily Build
- Verified components: Base OS `Debian 13.8 (trixie-slim)`, Java Runtime `Eclipse Temurin jdk-25.0.5.1+2 (JRE)`, itzg/docker-minecraft-server `2026.12.0`, itzg/mc-image-helper `1.81.1 (source-built, patched deps)`, itzg/mc-monitor `1.21.1 (source-built)`, itzg/mc-server-runner `1.18.0 (source-built)`, itzg/rcon-cli `1.10.0 (source-built)`, itzg/restify `1.7.22 (source-built)`.
- Architectures verified: `linux/amd64, linux/arm64` (native smoke tests + Dive efficiency gate).
- Upstream changes:
  - **itzg/docker-minecraft-server:** `2026.12.0` -> `2026.12.0` (commit `2ad126f9cd9c`)
  - **Upstream version changed:** `no`
  - **Eclipse Temurin 25 JRE:** `jdk-25.0.5.1+2` (amd64 & arm64 verified via Adoptium API)
  - **Source-built helpers:** `mc-image-helper 1.81.1`, `mc-monitor 1.21.1`, `mc-server-runner 1.18.0`, `rcon-cli 1.10.0`, `restify 1.7.22`
  - **Java security overrides:** `micrometer-core 1.16.9`, `bcprov-jdk18on 1.87`, `scala-library 2.13.18`, `tools.jackson.core 3.1.9`, `logback 1.5.38`, `classgraph 4.8.201`, `kotli...
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (21 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR + GitLab): `dgcosenza/minecraft-server@sha256:37b0a4aa77ff2fd6ab49b03c62fdb4438c83d11567e6d2958fa6e3f3f2f94648` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).

---

## [2026.12.0] — 2026-12-07

### Automated Daily Build
- Verified components: Base OS `Debian 13.8 (trixie-slim)`, Java Runtime `Eclipse Temurin jdk-25.0.5.1+2 (JRE)`, itzg/docker-minecraft-server `2026.12.0`, itzg/mc-image-helper `1.81.1 (source-built, patched deps)`, itzg/mc-monitor `1.21.1 (source-built)`, itzg/mc-server-runner `1.18.0 (source-built)`, itzg/rcon-cli `1.10.0 (source-built)`, itzg/restify `1.7.22 (source-built)`.
- Architectures verified: `linux/amd64, linux/arm64` (native smoke tests + Dive efficiency gate).
- Upstream changes:
  - **itzg/docker-minecraft-server:** `2026.11.1` -> `2026.12.0` (commit `2ad126f9cd9c`)
  - **Upstream version changed:** `yes`
  - **Eclipse Temurin 25 JRE:** `jdk-25.0.5.1+2` (amd64 & arm64 verified via Adoptium API)
  - **Source-built helpers:** `mc-image-helper 1.81.1`, `mc-monitor 1.21.1`, `mc-server-runner 1.18.0`, `rcon-cli 1.10.0`, `restify 1.7.22`
  - **Java security overrides:** `micrometer-core 1.16.9`, `bcprov-jdk18on 1.87`, `scala-library 2.13.18`, `tools.jackson.core 3.1.9`, `logback 1.5.38`, `classgraph 4.8.201`, `kotli...
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (21 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR + GitLab): `dgcosenza/minecraft-server@sha256:3a94a9d1980e10ac9087455da442576407e210f849c257c4a1c17e7d733623f1` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).

---

## [2026.11.1] — 2026-12-06

### Automated Daily Build
- Verified components: Base OS `Debian 13.8 (trixie-slim)`, Java Runtime `Eclipse Temurin jdk-25.0.5.1+2 (JRE)`, itzg/docker-minecraft-server `2026.11.1`, itzg/mc-image-helper `1.81.1 (source-built, patched deps)`, itzg/mc-monitor `1.21.1 (source-built)`, itzg/mc-server-runner `1.18.0 (source-built)`, itzg/rcon-cli `1.10.0 (source-built)`, itzg/restify `1.7.22 (source-built)`.
- Architectures verified: `linux/amd64, linux/arm64` (native smoke tests + Dive efficiency gate).
- Upstream changes:
  - **itzg/docker-minecraft-server:** `2026.11.1` -> `2026.11.1` (commit `0699bd8497cb`)
  - **Upstream version changed:** `no`
  - **Eclipse Temurin 25 JRE:** `jdk-25.0.5.1+2` (amd64 & arm64 verified via Adoptium API)
  - **Source-built helpers:** `mc-image-helper 1.81.1`, `mc-monitor 1.21.1`, `mc-server-runner 1.18.0`, `rcon-cli 1.10.0`, `restify 1.7.22`
  - **Java security overrides:** `micrometer-core 1.16.9`, `bcprov-jdk18on 1.87`, `scala-library 2.13.18`, `tools.jackson.core 3.1.9`, `logback 1.5.38`, `classgraph 4.8.201`, `kotli...
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (21 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR + GitLab): `dgcosenza/minecraft-server@sha256:2a74c814d644e8d71c83c69aa3a79808c4aa7c430d8c53ae11f9ef2066d90323` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).

---

## [2026.11.1] — 2026-12-05

### Automated Daily Build
- Verified components: Base OS `Debian 13.8 (trixie-slim)`, Java Runtime `Eclipse Temurin jdk-25.0.5.1+2 (JRE)`, itzg/docker-minecraft-server `2026.11.1`, itzg/mc-image-helper `1.81.1 (source-built, patched deps)`, itzg/mc-monitor `1.21.1 (source-built)`, itzg/mc-server-runner `1.18.0 (source-built)`, itzg/rcon-cli `1.10.0 (source-built)`, itzg/restify `1.7.22 (source-built)`.
- Architectures verified: `linux/amd64, linux/arm64` (native smoke tests + Dive efficiency gate).
- Upstream changes:
  - **itzg/docker-minecraft-server:** `2026.11.1` -> `2026.11.1` (commit `0699bd8497cb`)
  - **Upstream version changed:** `no`
  - **Eclipse Temurin 25 JRE:** `jdk-25.0.5.1+2` (amd64 & arm64 verified via Adoptium API)
  - **Source-built helpers:** `mc-image-helper 1.81.1`, `mc-monitor 1.21.1`, `mc-server-runner 1.18.0`, `rcon-cli 1.10.0`, `restify 1.7.22`
  - **Java security overrides:** `micrometer-core 1.16.9`, `bcprov-jdk18on 1.87`, `scala-library 2.13.18`, `tools.jackson.core 3.1.9`, `logback 1.5.38`, `classgraph 4.8.201`, `kotli...
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (21 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR + GitLab): `dgcosenza/minecraft-server@sha256:4bf4e76c1a5d72b50b99efdfcb90723a62660bf575230f6670afd114ef450a58` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).

---

## [2026.11.1] — 2026-12-04

### Automated Daily Build
- Verified components: Base OS `Debian 13.8 (trixie-slim)`, Java Runtime `Eclipse Temurin jdk-25.0.5.1+2 (JRE)`, itzg/docker-minecraft-server `2026.11.1`, itzg/mc-image-helper `1.81.1 (source-built, patched deps)`, itzg/mc-monitor `1.21.1 (source-built)`, itzg/mc-server-runner `1.18.0 (source-built)`, itzg/rcon-cli `1.10.0 (source-built)`, itzg/restify `1.7.22 (source-built)`.
- Architectures verified: `linux/amd64, linux/arm64` (native smoke tests + Dive efficiency gate).
- Upstream changes:
  - **itzg/docker-minecraft-server:** `2026.11.1` -> `2026.11.1` (commit `0699bd8497cb`)
  - **Upstream version changed:** `no`
  - **Eclipse Temurin 25 JRE:** `jdk-25.0.5.1+2` (amd64 & arm64 verified via Adoptium API)
  - **Source-built helpers:** `mc-image-helper 1.81.1`, `mc-monitor 1.21.1`, `mc-server-runner 1.18.0`, `rcon-cli 1.10.0`, `restify 1.7.22`
  - **Java security overrides:** `micrometer-core 1.16.9`, `bcprov-jdk18on 1.87`, `scala-library 2.13.18`, `tools.jackson.core 3.1.9`, `logback 1.5.38`, `classgraph 4.8.201`, `kotli...
- CVEs resolved since previous scan: `CVE-2026-107494`, `CVE-2026-124709`.
- Published multi-arch digest (Docker Hub + GHCR + GitLab): `dgcosenza/minecraft-server@sha256:430082cb674270d616893f958405284cc220ba9044dafba987134c0af214e8b5` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).

---

## [2026.11.1] — 2026-12-03

### Automated Daily Build
- Verified components: Base OS `Debian 13.8 (trixie-slim)`, Java Runtime `Eclipse Temurin jdk-25.0.5.1+2 (JRE)`, itzg/docker-minecraft-server `2026.11.1`, itzg/mc-image-helper `1.81.1 (source-built, patched deps)`, itzg/mc-monitor `1.21.1 (source-built)`, itzg/mc-server-runner `1.18.0 (source-built)`, itzg/rcon-cli `1.10.0 (source-built)`, itzg/restify `1.7.22 (source-built)`.
- Architectures verified: `linux/amd64, linux/arm64` (native smoke tests + Dive efficiency gate).
- Upstream changes:
  - **itzg/docker-minecraft-server:** `2026.11.1` -> `2026.11.1` (commit `0699bd8497cb`)
  - **Upstream version changed:** `no`
  - **Eclipse Temurin 25 JRE:** `jdk-25.0.5.1+2` (amd64 & arm64 verified via Adoptium API)
  - **Source-built helpers:** `mc-image-helper 1.81.1`, `mc-monitor 1.21.1`, `mc-server-runner 1.18.0`, `rcon-cli 1.10.0`, `restify 1.7.22`
  - **Java security overrides:** `micrometer-core 1.16.9`, `bcprov-jdk18on 1.87`, `scala-library 2.13.18`, `tools.jackson.core 3.1.9`, `logback 1.5.38`, `classgraph 4.8.200`, `kotli...
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (23 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR + GitLab): `dgcosenza/minecraft-server@sha256:ce1eadb24650aa4224d7e6b189d59a8c4cc655b06a64f6d3d0a457d911c2066a` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).

---

## [2026.11.1] — 2026-12-01

### Automated Daily Build
- Verified components: Base OS `Debian 13.8 (trixie-slim)`, Java Runtime `Eclipse Temurin jdk-25.0.5.1+2 (JRE)`, itzg/docker-minecraft-server `2026.11.1`, itzg/mc-image-helper `1.81.1 (source-built, patched deps)`, itzg/mc-monitor `1.21.1 (source-built)`, itzg/mc-server-runner `1.18.0 (source-built)`, itzg/rcon-cli `1.10.0 (source-built)`, itzg/restify `1.7.22 (source-built)`.
- Architectures verified: `linux/amd64, linux/arm64` (native smoke tests + Dive efficiency gate).
- Upstream changes:
  - **itzg/docker-minecraft-server:** `2026.11.1` -> `2026.11.1` (commit `0699bd8497cb`)
  - **Upstream version changed:** `no`
  - **Eclipse Temurin 25 JRE:** `jdk-25.0.5.1+2` (amd64 & arm64 verified via Adoptium API)
  - **Source-built helpers:** `mc-image-helper 1.81.1`, `mc-monitor 1.21.1`, `mc-server-runner 1.18.0`, `rcon-cli 1.10.0`, `restify 1.7.22`
  - **Java security overrides:** `micrometer-core 1.16.9`, `bcprov-jdk18on 1.87`, `scala-library 2.13.18`, `tools.jackson.core 3.1.9`, `logback 1.5.38`, `classgraph 4.8.200`, `kotli...
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (22 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR + GitLab): `dgcosenza/minecraft-server@sha256:fb72d21d39f50cb42bfe44c312eab44fdff42ba457c445a9e92c5e8a2bc21f03` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).
---

## [2026.11.1] — 2026-11-30

### Automated Daily Build
- Verified components: Base OS `Debian 13.8 (trixie-slim)`, Java Runtime `Eclipse Temurin jdk-25.0.5.1+2 (JRE)`, itzg/docker-minecraft-server `2026.11.1`, itzg/mc-image-helper `1.80.0 (source-built, patched deps)`, itzg/mc-monitor `1.21.1 (source-built)`, itzg/mc-server-runner `1.18.0 (source-built)`, itzg/rcon-cli `1.10.0 (source-built)`, itzg/restify `1.7.22 (source-built)`.
- Architectures verified: `linux/amd64, linux/arm64` (native smoke tests + Dive efficiency gate).
- Upstream changes:
  - **itzg/docker-minecraft-server:** `2026.11.1` -> `2026.11.1` (commit `0699bd8497cb`)
  - **Upstream version changed:** `no`
  - **Eclipse Temurin 25 JRE:** `jdk-25.0.5.1+2` (amd64 & arm64 verified via Adoptium API)
  - **Source-built helpers:** `mc-image-helper 1.80.0`, `mc-monitor 1.21.1`, `mc-server-runner 1.18.0`, `rcon-cli 1.10.0`, `restify 1.7.22`
  - **Java security overrides:** `micrometer-core 1.16.9`, `bcprov-jdk18on 1.87`, `scala-library 2.13.18`, `tools.jackson.core 3.1.9`, `logback 1.5.38`, `classgraph 4.8.200`, `kotli...
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (22 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR): `dgcosenza/minecraft-server@sha256:321dd67f69edc1510c94ccce7f2333d630fd118d9964683f33db8e0359c2c22b` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).

---

## [2026.11.1] — 2026-11-29

### Automated Daily Build
- Verified components: Base OS `Debian 13.8 (trixie-slim)`, Java Runtime `Eclipse Temurin jdk-25.0.5.1+2 (JRE)`, itzg/docker-minecraft-server `2026.11.1`, itzg/mc-image-helper `1.80.0 (source-built, patched deps)`, itzg/mc-monitor `1.21.1 (source-built)`, itzg/mc-server-runner `1.18.0 (source-built)`, itzg/rcon-cli `1.10.0 (source-built)`, itzg/restify `1.7.22 (source-built)`.
- Architectures verified: `linux/amd64, linux/arm64` (native smoke tests + Dive efficiency gate).
- Upstream changes:
  - **itzg/docker-minecraft-server:** `2026.11.1` -> `2026.11.1` (commit `0699bd8497cb`)
  - **Upstream version changed:** `no`
  - **Eclipse Temurin 25 JRE:** `jdk-25.0.5.1+2` (amd64 & arm64 verified via Adoptium API)
  - **Source-built helpers:** `mc-image-helper 1.80.0`, `mc-monitor 1.21.1`, `mc-server-runner 1.18.0`, `rcon-cli 1.10.0`, `restify 1.7.22`
  - **Java security overrides:** `micrometer-core 1.16.9`, `bcprov-jdk18on 1.87`, `scala-library 2.13.18`, `tools.jackson.core 3.1.9`, `logback 1.5.38`, `classgraph 4.8.200`, `kotli...
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (22 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR): `dgcosenza/minecraft-server@sha256:f34a42ae95b310b381b7cf88f880036f8780e6226db686ccffded8efa40cbbd7` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).

---

## [2026.11.1] — 2026-11-28

### Automated Daily Build
- Verified components: Base OS `Debian 13.8 (trixie-slim)`, Java Runtime `Eclipse Temurin jdk-25.0.5.1+2 (JRE)`, itzg/docker-minecraft-server `2026.11.1`, itzg/mc-image-helper `1.80.0 (source-built, patched deps)`, itzg/mc-monitor `1.21.1 (source-built)`, itzg/mc-server-runner `1.18.0 (source-built)`, itzg/rcon-cli `1.10.0 (source-built)`, itzg/restify `1.7.22 (source-built)`.
- Architectures verified: `linux/amd64, linux/arm64` (native smoke tests + Dive efficiency gate).
- Upstream changes:
  - **itzg/docker-minecraft-server:** `2026.11.1` -> `2026.11.1` (commit `0699bd8497cb`)
  - **Upstream version changed:** `no`
  - **Eclipse Temurin 25 JRE:** `jdk-25.0.5.1+2` (amd64 & arm64 verified via Adoptium API)
  - **Source-built helpers:** `mc-image-helper 1.80.0`, `mc-monitor 1.21.1`, `mc-server-runner 1.18.0`, `rcon-cli 1.10.0`, `restify 1.7.22`
  - **Java security overrides:** `micrometer-core 1.16.9`, `bcprov-jdk18on 1.87`, `scala-library 2.13.18`, `tools.jackson.core 3.1.9`, `logback 1.5.38`, `classgraph 4.8.200`, `kotli...
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (22 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR): `dgcosenza/minecraft-server@sha256:86bb0081b1328cb70c398d25bc389e4ac4142d60aa180f77682e5345840cf491` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).

---

## [2026.11.1] — 2026-11-27

### Automated Daily Build
- Verified components: Base OS `Debian 13.8 (trixie-slim)`, Java Runtime `Eclipse Temurin jdk-25.0.5.1+2 (JRE)`, itzg/docker-minecraft-server `2026.11.1`, itzg/mc-image-helper `1.80.0 (source-built, patched deps)`, itzg/mc-monitor `1.21.1 (source-built)`, itzg/mc-server-runner `1.18.0 (source-built)`, itzg/rcon-cli `1.10.0 (source-built)`, itzg/restify `1.7.22 (source-built)`.
- Architectures verified: `linux/amd64, linux/arm64` (native smoke tests + Dive efficiency gate).
- Upstream changes:
  - **itzg/docker-minecraft-server:** `2026.11.1` -> `2026.11.1` (commit `0699bd8497cb`)
  - **Upstream version changed:** `no`
  - **Eclipse Temurin 25 JRE:** `jdk-25.0.5.1+2` (amd64 & arm64 verified via Adoptium API)
  - **Source-built helpers:** `mc-image-helper 1.80.0`, `mc-monitor 1.21.1`, `mc-server-runner 1.18.0`, `rcon-cli 1.10.0`, `restify 1.7.22`
  - **Java security overrides:** `micrometer-core 1.16.9`, `bcprov-jdk18on 1.87`, `scala-library 2.13.18`, `tools.jackson.core 3.1.9`, `logback 1.5.38`, `classgraph 4.8.200`, `kotli...
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (22 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR): `dgcosenza/minecraft-server@sha256:e104db16d7ccd7e58e67455485d15e2421d762a44ce969652f7a2599f9a13cd6` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).
---

## [2026.11.1] — 2026-11-26

### Automated Daily Build
- Verified components: Base OS `Debian 13.8 (trixie-slim)`, Java Runtime `Eclipse Temurin jdk-25.0.5.1+2 (JRE)`, itzg/docker-minecraft-server `2026.11.1`, itzg/mc-image-helper `1.80.0 (source-built, patched deps)`, itzg/mc-monitor `1.21.1 (source-built)`, itzg/mc-server-runner `1.18.0 (source-built)`, itzg/rcon-cli `1.9.0 (source-built)`, itzg/restify `1.7.22 (source-built)`.
- Architectures verified: `linux/amd64, linux/arm64` (native smoke tests + Dive efficiency gate).
- Upstream changes:
  - **itzg/docker-minecraft-server:** `2026.11.1` -> `2026.11.1` (commit `0699bd8497cb`)
  - **Upstream version changed:** `no`
  - **Eclipse Temurin 25 JRE:** `jdk-25.0.5.1+2` (amd64 & arm64 verified via Adoptium API)
  - **Source-built helpers:** `mc-image-helper 1.80.0`, `mc-monitor 1.21.1`, `mc-server-runner 1.18.0`, `rcon-cli 1.9.0`, `restify 1.7.22`
  - **Java security overrides:** `micrometer-core 1.16.9`, `bcprov-jdk18on 1.87`, `scala-library 2.13.18`, `tools.jackson.core 3.1.9`, `logback 1.5.38`, `classgraph 4.8.200`, `kotli...
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (22 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR): `dgcosenza/minecraft-server@sha256:fc9ebc96c02cf623c08f04abdca6cc7694fd1520f5e82594b5631edea7ce4c22` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).
---

## [2026.11.1] — 2026-11-25

### Automated Daily Build
- Verified components: Base OS `Debian 13.8 (trixie-slim)`, Java Runtime `Eclipse Temurin jdk-25.0.5.1+2 (JRE)`, itzg/docker-minecraft-server `2026.11.1`, itzg/mc-image-helper `1.80.0 (source-built, patched deps)`, itzg/mc-monitor `1.21.0 (source-built)`, itzg/mc-server-runner `1.17.0 (source-built)`, itzg/rcon-cli `1.9.0 (source-built)`, itzg/restify `1.7.22 (source-built)`.
- Architectures verified: `linux/amd64, linux/arm64` (native smoke tests + Dive efficiency gate).
- Upstream changes:
  - **itzg/docker-minecraft-server:** `2026.11.1` -> `2026.11.1` (commit `0699bd8497cb`)
  - **Upstream version changed:** `no`
  - **Eclipse Temurin 25 JRE:** `jdk-25.0.5.1+2` (amd64 & arm64 verified via Adoptium API)
  - **Source-built helpers:** `mc-image-helper 1.80.0`, `mc-monitor 1.21.0`, `mc-server-runner 1.17.0`, `rcon-cli 1.9.0`, `restify 1.7.22`
  - **Java security overrides:** `micrometer-core 1.16.9`, `bcprov-jdk18on 1.87`, `scala-library 2.13.18`, `tools.jackson.core 3.1.9`
- Vulnerability gate: **0 fixable Critical/High** in Trivy and Grype (SBOM scan) (22 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR): `dgcosenza/minecraft-server@sha256:7481fe3e29a08c1c157c358a6f52629ff34538cbc1eded7f3fb99970010fc6bb` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).
---

---

## [2026.11.1] — 2026-11-25

### Added
- Initial hardened, multi-arch (`linux/amd64`, `linux/arm64`) **Debian 13 (`trixie-slim`)** + **Eclipse Temurin 25 JRE** container image for Minecraft Java Edition servers, drop-in compatible with `itzg/minecraft-server`.
- Multi-stage source builds of `itzg/mc-monitor`, `itzg/mc-server-runner`, `itzg/rcon-cli`, and `itzg/restify` using patched Go 1.27 (`golang:1.27-trixie`) and updated `golang.org/x/*` dependencies.
- Multi-stage source build of `itzg/mc-image-helper` with Gradle dependency security overrides (`micrometer-core`, `bcprov-jdk18on`, `scala-library 2.13.x`, `tools.jackson.core`).
- Rootless-by-default execution (`USER 1000:1000`, `minecraft`), `tini` PID 1 supervisor, zero-Go `setpriv`-based `/usr/local/bin/gosu` compatibility shim, and read-only rootfs compatibility.
- Automated 7-step daily CI pipeline with Hadolint, Gitleaks, Dive efficiency gate, Syft SPDX/CycloneDX SBOMs, Trivy + Grype hard gates, native `amd64`/`arm64` smoke tests, dual-registry publishing (GHCR + Docker Hub), Cosign keyless OIDC signing/attestations, SLSA Build L3 provenance, and signed GitHub Releases.

### Security
- Eliminated 41 fixable Critical/High vulnerabilities present in upstream `itzg/minecraft-server:latest` (26 in prebuilt `gosu`, 13 in `mc-image-helper` Java libraries, 1 in `mc-monitor`, 1 in `rcon-cli`); verified 0 fixable Critical/High in Trivy and Grype.
- Verified zero Mojang server JARs are bundled in published image layers (strict EULA compliance).
