# Content Verification Note — Giới & Hạnh (BR-32)

**Verified on:** 2026-12-06  
**Branch:** `content/gioi-hanh-mvp` (in `babyskill/suttacentral`, folder `gioi-hanh/`)

## 1. 13 Hạnh Đầu Đà (`dhutanga.json`)
Source: *Visuddhimagga* (Thanh Tịnh Đạo), Chapter II (*Dhutaṅganiddesa*).

| # | ID | Pali Name (Visuddhimagga Ch. II) | Lay Level |
|---|---|---|---|
| 1 | `dhutanga-01-y-phan-tao` | Paṃsukūlikāṅga | `practice` |
| 2 | `dhutanga-02-ba-y` | Tecīvarikāṅga | `practice` |
| 3 | `dhutanga-03-khat-thuc` | Piṇḍapātikāṅga | `practice` |
| 4 | `dhutanga-04-khat-thuc-tung-nha` | Sapadānikāṅga | `practice` |
| 5 | `dhutanga-05-mot-bua` | Ekāsanikāṅga | `practice` |
| 6 | `dhutanga-06-an-trong-bat` | Pattapiṇḍikāṅga | `practice` |
| 7 | `dhutanga-07-khong-an-them` | Khalupacchābhattikāṅga | `practice` |
| 8 | `dhutanga-08-o-rung` | Āraññikāṅga | `practice` |
| 9 | `dhutanga-09-ngoi-goc-cay` | Rukkhamūlikāṅga | `practice` |
| 10 | `dhutanga-10-o-ngoai-troi` | Abbhokāsikāṅga | `study-only` |
| 11 | `dhutanga-11-o-nghia-dia` | Susānikāṅga | `study-only` |
| 12 | `dhutanga-12-tuy-cho-o` | Yathāsantatikāṅga | `practice` |
| 13 | `dhutanga-13-chi-ngoi-khong-nam` | Nesajjikāṅga | `study-only` |

Count verified: 13 total, exactly 3 `study-only` (`dhutanga-10-o-ngoai-troi`, `dhutanga-11-o-nghia-dia`, `dhutanga-13-chi-ngoi-khong-nam`).

## 2. 227 Cụ Túc Giới (`precepts.json` → `cu-tuc-gioi`)
Source: Theravāda Bhikkhu Pāṭimokkha / Bhikkhu Vibhaṅga (`pli-tv-bu-vb-*` in `suttacentral_vi.db`, Bhikkhu Indacanda Vietnamese translation).

| Section | Pali Prefix | Count |
|---|---|---|
| Pārājika (Bất cộng trụ) | `pli-tv-bu-vb-pj1..4` | 4 |
| Saṅghādisesa (Tăng tàng) | `pli-tv-bu-vb-ss1..13` | 13 |
| Aniyata (Bất định) | `pli-tv-bu-vb-ay1..2` | 2 |
| Nissaggiya Pācittiya (Ưng xả đối trị) | `pli-tv-bu-vb-np1..30` | 30 |
| Pācittiya (Ưng đối trị) | `pli-tv-bu-vb-pc1..92` | 92 |
| Pāṭidesanīya (Ưng phát lộ) | `pli-tv-bu-vb-pd1..4` | 4 |
| Sekhiya (Ưng học pháp) | `pli-tv-bu-vb-sk1..75` | 75 |
| Adhikaraṇasamatha (Pháp dàn xếp tranh tụng) | `pli-tv-bu-vb-as1-7` | 7 |
| **Total** | | **227** |

Note: `cu-tuc-gioi` is reference depth; `meaningEn` is omitted where `suttacentral_en.db` lacks individual rule summaries (app falls back to VI per BR-08). `noteForLaypeople` uses the exact Gate 2.1 §10 approved wording.

## 3. Ngũ giới, Bát giới, Thập giới (`precepts.json`)
- **Ngũ giới (`ngu-gioi`, 5 precepts):** Standard Theravāda Pañcasīla formula (`Pāṇātipātā veramaṇī sikkhāpadaṃ samādiyāmi` ... `Surā-meraya-majja-pamādaṭṭhānā...`).
- **Bát giới (`bat-gioi`, 8 precepts):** Standard Theravāda Aṭṭhaṅga-sīla / Uposatha-sīla formula (3rd precept `Abrahmacariyā`, 6th `Vikālabhojanā`, 7th `Nacca-gīta-...`, 8th `Uccāsayana-mahāsayanā`).
- **Thập giới (`thap-gioi`, 10 precepts):** Standard Theravāda Dasa-sikkhāpada for Sāmaṇera (splitting 7th/8th of Bát giới into 7th & 8th, 9th `Uccāsayana`, 10th `Jātarūpa-rajata-paṭiggahaṇā`).

## 4. 311 Cụ Túc Giới Tỳ-kheo-ni (`precepts.json` → `cu-tuc-gioi-ni`)
Source:
- Enumeration and canonical Pāṭimokkha order: `pli-tv-bi-pm` (*Bhikkhunīpāṭimokkhapāḷi*) in `suttacentral_en.db`.
- Nuns-specific Vietnamese rules (130 rules): `pli-tv-bi-vb-*` in `suttacentral_vi.db` (Bhikkhu Indacanda Vietnamese translation: `pj5..8`, `ss1..6`, `ss10..13`, `np1..12`, `pc1..96` including `pc91-93`, `pd1`, `pd2-8`).
- Shared (*sādhāraṇa*) rules (181 rules): cross-referenced from `pli-tv-bu-vb-*` / `cu-tuc-gioi` (`pj1..4`, `ss7..9` & `14..17`, `np13..30`, `pc97..166`, `sk1..75`, `as1..7`), with gender/sangha terms adapted for Bhikkhunīs (`tỳ khưu ni`, `chư đại đức ni`, etc.).
- English meanings (`meaningEn`): extracted from `pli-tv-bi-pm` in `suttacentral_en.db` for all 311 rules.

| Section | Pali Prefix | Count |
|---|---|---|
| Pārājika (Bất cộng trụ) | `pli-tv-bi-vb-pj5..8` + shared `bu-vb-pj1..4` | 8 |
| Saṅghādisesa (Tăng tàng) | `pli-tv-bi-vb-ss1..6, 10..13` + shared `bu-vb-ss5, 8..13` | 17 |
| Nissaggiya Pācittiya (Ưng xả đối trị) | `pli-tv-bi-vb-np1..12` + shared `bu-vb-np1..3, 6..10, 18..20, 22..23, 25..28, 30` | 30 |
| Pācittiya (Ưng đối trị) | `pli-tv-bi-vb-pc1..96` + shared `bu-vb-pc` (70 rules) | 166 |
| Pāṭidesanīya (Ưng phát lộ) | `pli-tv-bi-vb-pd1`, `pli-tv-bi-vb-pd2-8` | 8 |
| Sekhiya (Ưng học pháp) | `pli-tv-bi-vb-sk1` / shared `bu-vb-sk1..75` | 75 |
| Adhikaraṇasamatha (Pháp dàn xếp tranh tụng) | `pli-tv-bi-vb-as1-7` / shared `bu-vb-as1-7` | 7 |
| **Total** | | **311** |

- **Authored-from-Pali rule IDs (0 rules):** None — all 311 rules have Vietnamese text sourced from Bhikkhu Indacanda's `pli-tv-bi-vb-*` (130 rules) or adapted from `pli-tv-bu-vb-*` / `cu-tuc-gioi` (181 shared rules).
- **Note:** `noteForLaypeople` and `noteForLaypeopleEn` use the exact approved Bhikkhunī notice wording. `manifest.json` bumped to `versionCode: 2`.
