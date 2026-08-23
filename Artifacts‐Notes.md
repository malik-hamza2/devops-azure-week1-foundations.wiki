# 📦 Artifacts Awareness — Notes

*Documenting how artifacts (packages) are used in this project, based on 
real-world GitHub Packages / GHCR usage.*

---

## 🧠 What is an Artifact?

An artifact is a **packaged output** produced by a build process — such as a 
compiled application, a library, or a Docker image — that can be **stored, 
versioned, and reused** without rebuilding from source every time.

## 📦 What is a Package Feed?

A Package Feed (or registry) is a **central storage location** where artifacts 
are published and pulled from. Examples: npm registry, NuGet, Docker Hub, and 
**GitHub Container Registry (GHCR)** — which is what I actively use in my own 
Docker projects.

**Azure DevOps equivalent:** Azure Artifacts  
**GitHub equivalent:** GitHub Packages (used here)

---

## 🔍 Real Examples From My Own GitHub Packages

| Package | Registry | Pull Command | Versions |
|---|---|---|---|
| `two-tier-flask` | GHCR | `docker pull ghcr.io/malik-hamza2/two-tier-flask:v1` | v1 |
| `three-tier-app-backend` | GHCR | `docker pull ghcr.io/malik-hamza2/three-tier-app-backend:3` | 1, 2, 3 |
| `three-tier-app-frontend` | GHCR | `docker pull ghcr.io/malik-hamza2/three-tier-app-frontend:3` | 1, 2, 3 |

These were published as part of my earlier Docker mastery training (multi-stage 
builds, container security hardening, and Docker Compose projects).

---

## 🔢 Versioning — Semantic Versioning (SemVer)

Format: **MAJOR.MINOR.PATCH** (e.g., `2.1.4`)

| Part | Meaning | Example |
|---|---|---|
| MAJOR | Breaking change | `1.0.0` → `2.0.0` |
| MINOR | New feature (backward-compatible) | `1.0.0` → `1.1.0` |
| PATCH | Bug fix only | `1.0.0` → `1.0.1` |

### Observation on my own packages:
Currently, my images use **simple incremental tags** (`1`, `2`, `3`) or partial 
tags (`v1`) rather than full SemVer. This is a common beginner pattern.

### ✅ Improvement Plan:
Going forward, I will tag images using full SemVer, e.g.:

This makes it clear to anyone pulling the image **how significant** the change is, 
without needing to read commit history.

---

## 🛡️ Release Discipline

Release discipline means new versions are published in a **controlled, tested, 
and documented** way rather than randomly. Key principles:

1. Every release should have a clear version number (SemVer)
2. Test before publishing — never push an untested image as a new version
3. Keep a changelog of what changed between versions
4. Don't silently overwrite old tags — always increment

**Azure DevOps equivalent:** Release Pipelines  
**GitHub equivalent:** GitHub Releases (tags + release notes)

---

## 🔗 Mapping Summary

| Azure DevOps | GitHub Equivalent | Used in this project? |
|---|---|---|
| Azure Artifacts | GitHub Packages / GHCR | ✅ Yes (3 packages) |
| Package Feed | GHCR namespace | ✅ Yes |
| Versioning (SemVer) | Docker tags | ⚠️ Partial (needs SemVer adoption) |
| Release Pipeline | GitHub Releases | 🔲 Not yet implemented |

---

*Last updated: Aug 23, 2026*