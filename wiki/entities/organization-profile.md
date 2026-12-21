---
title: "Entity — Organization Profile, Repositories & 4-Stage Methodology"
repo: "project-carbox/.github"
organization: "project-carbox"
type: entity
languages: [en, az]
tags: [llm-wiki, entity, organization-profile, project-carbox, benchmarks]
created: 2026-12-20
updated: 2026-12-20
---

# Entity: Organization Profile (`project-carbox/.github`)

> Navigation: [Wiki Index](../index.md) | [Overview](../overview.md) | [Community & Governance](../concepts/community-and-governance.md) | [Ecosystem Map](../syntheses/org-ecosystem-map.md) | [Raw Catalog](../raw/README.md)

## 🇬🇧 English

### 1. Files on Disk
Direct inspection confirms two Markdown files: [README.md](../../README.md) and [profile/README.md](../../profile/README.md).

### 2. Documented Organization Repositories (`profile/README.md`)
| Repository | Visibility | Documented Purpose |
| :--- | :--- | :--- |
| `carbox` | Private (By Request) | Euclidean contact mining (`d(O...O) <= 3.20 A`), Tukey IQR B-factor filter, Fisher z-transformed RSCC validation, empirical pKa solver, and 70-cation metal coordination audit. |
| `carbox-docs` | Public | Sphinx documentation sources and multilingual crystallographic validation manuals for Read the Docs (`en`, `az`, `he`). |
| `project-carbox.github.io` | Public | Web portal presenting the 4-stage validation methodology, interactive 3D structure viewer, and benchmark tables. |

*(Plus this `.github` repository serving the public organization profile and governance notice.)*

### 3. Four-Stage Validation Methodology & Reference PDB Benchmarks
1. **Stage 1 — Geometric Contact Mining and Solvent Burial:** Extracts inter-residue Asp/Glu oxygen pairs with `d(Oi, Oj) <= 3.20 A` (short LBHB regime `<= 2.55 A`) and evaluates dielectric shielding via nearest water exclusion (`d(water) > 3.00 A`, `epsilon ~ 2-4`).
2. **Stage 2 — Non-Parametric B-Factor and Electron Density Filtering:** Excludes thermally disordered residues using Tukey IQR fences (`B > Q3 + alpha * IQR`), verifies experimental density via Fisher z-transformed RSCC (`Z_score >= -3.0`), and runs a 70-metal coordination screen.
3. **Stage 3 — Biochemical Protonation Verification:** Evaluates proton retention at physiological pH via upward pKa shifts (`delta pKa >= +2.0`, local `pKa >= 6.5-10.2`).
4. **Stage 4 — Benchmark Calibration:** Validated against five reference atomic-resolution crystal structures: `1KZK` (HIV-1 Protease), `1OEW` (Endothiapepsin), `2DSX` (Rubredoxin), `1FKN` (BACE-1), and `4ZM7` (Aminopeptidase).

---

## 🇦🇿 Azərbaycan dili

### 1. Diskdəki Fayllar
Birbaşa yoxlama iki Markdown faylının mövcudluğunu təsdiqləyir: [README.md](../../README.md) və [profile/README.md](../../profile/README.md).

### 2. Sənədləşdirilmiş Təşkilat Repozitoriyaları (`profile/README.md`)
- **`carbox` (Private):** Evklid kontakt mədənçiliyi (`d(O...O) <= 3.20 A`), Tukey IQR B-faktor filtri, Fisher z-RSCC doğrulaması, empirik pKa həlledicisi və 70-kation metal koordinasiyası auditi.
- **`carbox-docs` (Public):** Read the Docs üçün Sphinx sənəd mənbələri və çoxdilli təlimatlar (`en`, `az`, `he`).
- **`project-carbox.github.io` (Public):** 4-mərhələli doğrulama metodologiyası, interaktiv 3D struktur görüntüləyicisi və etalon cədvəllərini təqdim edən veb portal.

### 3. Dörd-Mərhələli Doğrulama Metodologiyası və Etalon PDB Strukturları
1. **Mərhələ 1 — Həndəsi Kontakt Mədənçiliyi və Həlledicidən İzolyasiya:** `d(Oi, Oj) <= 3.20 A` (qısa LBHB `<= 2.55 A`), `d(water) > 3.00 A`, `epsilon ~ 2-4`.
2. **Mərhələ 2 — Qeyri-Parametrik B-Faktor və Elektron Sıxlığı Filtrasiyası:** Tukey IQR (`B > Q3 + alpha * IQR`), Fisher z-RSCC (`Z_score >= -3.0`) və 70-metal skrininqi.
3. **Mərhələ 3 — Biokimyəvi Protonlaşma Doğrulaması:** `delta pKa >= +2.0`, lokal `pKa >= 6.5-10.2`.
4. **Mərhələ 4 — Etalon Kalibrasiyası:** Beş atomik dəqiqlikli kristal struktur üzrə yoxlama: `1KZK` (HIV-1 Protease), `1OEW` (Endothiapepsin), `2DSX` (Rubredoxin), `1FKN` (BACE-1) və `4ZM7` (Aminopeptidase).
