---
title: "Synthesis — Project Carbox Organization Ecosystem Map"
repo: "project-carbox/.github"
organization: "project-carbox"
type: synthesis
languages: [en, az]
tags: [llm-wiki, synthesis, ecosystem, project-carbox, carboxmol, obsidian]
created: 2026-12-20
updated: 2026-12-20
---

# Synthesis: Organization Ecosystem Map (`project-carbox`)

> Navigation: [Wiki Index](../index.md) | [Overview](../overview.md) | [Organization Profile Entity](../entities/organization-profile.md) | [Community & Governance](../concepts/community-and-governance.md) | [Raw Catalog](../raw/README.md)

## 🇬🇧 English

### 1. Paired Crystallography Architecture (`project-carbox` + `carboxmol`)
Synthesizing [README.md](../../README.md) and [profile/README.md](../../profile/README.md), **Project Carbox** provides the statistical and crystallographic validation backend paired with **CarboxMol** (`github.com/carboxmol`) as the 3D workbench frontend:

```text
project-carbox (GitHub Organization — Validation Engine)
├── .github (Public / Profile & Governance)
│   ├── profile/README.md + README.md
│   └── Bilingual LLM Wiki (wiki/) + Schema (AGENTS.md, CLAUDE.md)
├── project-carbox.github.io (Public Portal — 4-Stage Methodology, 3D Viewer, Benchmarks)
├── carbox-docs (Public — Sphinx -> project-carbox.readthedocs.io [en/az/he])
├── carbox (Private — Contact Mining, Tukey IQR, Fisher z-RSCC, pKa, 70-Metal Audit)
└── Companion Workbench -> carboxmol (3D WebGL Studio & REFMAC5/Servalcat Bridge)
```

### 2. `.github` as Public Scientific Specification & Obsidian Hub
- **Methodology Transparency:** While raw 7,230-PDB matrices and backend scripts stay private in `project-carbox/carbox`, `.github` publicly summarizes the four validation stages, quantitative thresholds (`3.20 A`, `2.55 A`, `Z_score >= -3.0`, `delta pKa >= +2.0`), and five benchmark PDB structures (`1KZK`, `1OEW`, `2DSX`, `1FKN`, `4ZM7`).
- **Obsidian Graph Hub:** All Layer 1 (`README.md`, `profile/README.md`), Layer 2 (`wiki/*`), and Layer 3 (`AGENTS.md`, `CLAUDE.md`) files are connected cleanly from [index.md](../index.md) with zero broken links or orphan pages.

---

## 🇦🇿 Azərbaycan dili

### 1. Qoşa Kristalloqrafiya Arxitekturası (`project-carbox` + `carboxmol`)
[README.md](../../README.md) və [profile/README.md](../../profile/README.md) sənədlərinin sintezinə əsasən **Project Carbox** statistik və kristalloqrafik doğrulama mühərriki kimi **CarboxMol** (`github.com/carboxmol`) 3D iş masası ilə birlikdə fəaliyyət göstərir:
- **`.github` (İctimai):** Təşkilat profili, məlumat siyasəti və bu ikidilli LLM Wiki.
- **`project-carbox.github.io` (İctimai):** 4-mərhələli doğrulama metodologiyası, 3D struktur görüntüləyicisi və etalon cədvəlləri.
- **`carbox-docs` (İctimai):** `en`, `az`, `he` dillərində Read the Docs (`project-carbox.readthedocs.io`) mənbəyi.
- **`carbox` (Məxfi):** Kontakt mədənçiliyi, Tukey IQR, Fisher z-RSCC, pKa və 70-metal auditi.
- **Yoldaş İş Masası (`carboxmol`):** 3D WebGL studiyası və REFMAC5/Servalcat inteqrasiyası.

### 2. `.github` Repozitoriyasının Elmi Spesifikasiya və Obsidian Qovşağı Rolu
- **Şəffaf Metodoloji İcmal:** 7,230-PDB matrisaları və arxa plan skriptləri məxfi saxlanılsa da, `.github` 4 doğrulama mərhələsini, kəmiyyət hədlərini və 5 PDB etalonunu ictimai təqdim edir.
- **Obsidian Qraf Qovşağı:** Bütün Qat 1, Qat 2 və Qat 3 sənədləri [index.md](../index.md) mərkəzindən qırıq keçidsiz və yetim səhifəsiz əlaqələndirilmişdir.
