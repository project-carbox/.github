---
title: "AGENTS — LLM Wiki Schema & Maintenance Rules"
repo: "project-carbox/.github"
organization: "project-carbox"
type: schema
languages: [en, az]
tags: [llm-wiki, schema, agents, karpathy-architecture, project-carbox]
created: 2026-12-20
updated: 2026-12-20
---

# AGENTS.md — LLM Wiki Schema (`project-carbox/.github`)

## 🇬🇧 English

### 1. Purpose & Three-Layer Karpathy LLM Wiki Architecture
This repository (`project-carbox/.github`) is the public GitHub organization profile and data governance repository for **Project Carbox**. It implements the three-layer Karpathy LLM Wiki architecture:

1. **Layer 1 — Raw Sources (Immutable):**
   - Existing files ([README.md](README.md) and [profile/README.md](profile/README.md)) MUST NOT be modified, moved, or deleted during wiki maintenance.
   - All immutable sources are cataloged in [wiki/raw/README.md](wiki/raw/README.md).
2. **Layer 2 — The Wiki (Compiled Knowledge Base):**
   - Located under `wiki/`: [wiki/index.md](wiki/index.md), [wiki/overview.md](wiki/overview.md), [wiki/log.md](wiki/log.md), [wiki/raw/README.md](wiki/raw/README.md), [wiki/entities/organization-profile.md](wiki/entities/organization-profile.md), [wiki/concepts/community-and-governance.md](wiki/concepts/community-and-governance.md), and [wiki/syntheses/org-ecosystem-map.md](wiki/syntheses/org-ecosystem-map.md).
3. **Layer 3 — The Schema (Governance & Rules):**
   - Defined in this file (`AGENTS.md`) and mirrored in [CLAUDE.md](CLAUDE.md).

### 2. Strict Grounding & Bilingual Rules
- **100% Grounded:** Cite only files, thresholds (`d(Oi, Oj) <= 3.20 A`, LBHB `<= 2.55 A`, `d(water) > 3.00 A`, `Z_score >= -3.0`, `delta pKa >= +2.0`), benchmark PDBs (`1KZK`, `1OEW`, `2DSX`, `1FKN`, `4ZM7`), and repositories verified on disk. Do not fabricate community templates or backend modules.
- **Bilingual Requirement:** Every `.md` file created must contain complete `🇬🇧 English` and `🇦🇿 Azərbaycan dili` sections.
- **Obsidian Graph Hygiene:** Connect every page from [wiki/index.md](wiki/index.md) using relative Markdown links (`wiki/overview.md`, `../profile/README.md`), keeping zero broken links and zero orphan pages.

---

## 🇦🇿 Azərbaycan dili

### 1. Məqsəd və Üçqatlı Karpathy LLM Wiki Arxitekturası
Bu repozitoriya (`project-carbox/.github`) **Project Carbox** təşkilatının ictimai GitHub profili və məlumat idarəetməsi repozitoriyasıdır və üçqatlı Karpathy LLM Wiki arxitekturası ilə qurulmuşdur:

1. **Qat 1 — Xam Mənbələr (Dəyişməz):** [README.md](README.md) və [profile/README.md](profile/README.md) faylları viki yeniləmələri zamanı dəyişdirilmir və [wiki/raw/README.md](wiki/raw/README.md) daxilində kataloqlaşdırılır.
2. **Qat 2 — Viki:** `wiki/` altındakı [wiki/index.md](wiki/index.md), [wiki/overview.md](wiki/overview.md), [wiki/log.md](wiki/log.md), [wiki/raw/README.md](wiki/raw/README.md), [wiki/entities/organization-profile.md](wiki/entities/organization-profile.md), [wiki/concepts/community-and-governance.md](wiki/concepts/community-and-governance.md) və [wiki/syntheses/org-ecosystem-map.md](wiki/syntheses/org-ecosystem-map.md).
3. **Qat 3 — Sxem:** Bu fayl (`AGENTS.md`) və [CLAUDE.md](CLAUDE.md).

### 2. Dəqiqlik və İkidillilik Qaydaları
- **100% Faktlara Əsaslanma:** Yalnız diskdə mövcud sənədlərdə təsdiqlənmiş 4-mərhələli metodologiya parametrlərini, etalon PDB strukturlarını (`1KZK`, `1OEW`, `2DSX`, `1FKN`, `4ZM7`) və repozitoriyaları qeyd edin.
- **İkidilli Məzmun və Obsidian Keçidləri:** Hər faylda `🇬🇧 English` və `🇦🇿 Azərbaycan dili` bölmələri tam olmalı, qırıq keçid və yetim səhifə olmamalıdır.
