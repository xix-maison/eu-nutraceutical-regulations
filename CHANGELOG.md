# Changelog

All factual corrections and regulatory updates to these datasets are logged publicly with previous and revised values.
Verification methodology: https://xix.maison/en/dossiers/methodology

## [1.4.0] - 2026-12-27

### Added
- `data/eu-nutraceutical-pharmacopoeia.json` (v1.3.0): 4 technical substance monographs (`beta-NMN` CAS 1094-61-7, `astaxanthin` CAS 472-61-7, `L-ergothioneine` CAS 497-30-3, `PQQ disodium salt` CAS 122628-50-6) compiling Official Journal EU specifications, human clinical trial registries, COA metrology requirements, and cross-border regulatory status (EU, FR, DE, UK, CH, US).

### Changed
- `data/eu-novel-food-limits.json` synced to v1.3.0 (including Commission Implementing Regulation (EU) 2026/2732 for `beta-NMN`, entry into force January 4, 2027, five-year data protection through January 4, 2032).

## [1.3.0] - 2026-12-17

### Changed
- `data/eu-novel-food-limits.json`: beta-NMN (nicotinamide mononucleotide) moved from pending OJ publication to authorised under Implementing Regulation (EU) 2026/2732 of 14 December 2026 (OJ 15 December 2026, in force 4 January 2027): 300 mg/day for adults excluding pregnancy and lactation, purity >= 99%, water <= 1.0%, and five-year data protection granted exclusively to EffePharm (Shanghai) Ltd. until 4 January 2032 (only the authorised grade is lawful in the EU; third-party generics remain unauthorised). Added NR-HM as a separate `other` molecule (9 authorised / 5 other). UK FSA remains under assessment, US FDA lawful as a dietary supplement since 29 September 2025, Switzerland requires a separate authorisation.

## [1.3.0] - 2026-12-14

### Added
- `data/eu-novel-food-limits.json`: typed top-level `molecules` array consolidating 13 unique molecules (the former NR-HM and fermented L-ergothioneine records are mapped as grade variants of `nr-cl` and `l-ergothioneine`; pterostilbene remains its own entry). Each molecule carries adult caps, pregnancy status/caps, age-tier child caps, grade options, `data_protection`, `uk_fsa_status`, `ch_osav_status`, regulation reference, neutral names and labelling notes. Magnesium L-threonate records both `adult_max_mg_elemental` (250) and `adult_max_mg_compound` (3000); beta-NMN records draft pending fields and milestones; fisetin records the RASFF 2026.4880 signal. Added `interactive_tool_urls` for the Novel Food status checker. Existing keys and entry records are preserved.

## [1.2.0] - 2026-12-14

### Added
- `data/supplement-coa-limits.json`: machine-readable `calculator_thresholds` object (EU 2023/915, USP 2232, Prop 65, Health Canada numeric thresholds plus speciation flags) and `interactive_tool_urls` for the COA heavy metals calculator. Dataset metadata now carries `version` and `last_verified`.
- `data/eu-micronutrient-limits.json`: numeric `switzerland_vnem_binding` caps, `is_mineral_elemental` flags, `iu_per_unit` for vitamin D3 (40) and vitamin A (3.3333), BfR K1/K2 split for vitamin K; dataset bumped to `version` 1.2.0.
- `data/eu-novel-food-limits.json`: per-molecule `synonyms`, `population_caps_mg` (adults, pregnancy/lactation, astaxanthin age tiers 2.3 / 5.7 / 8 mg) and `grade_constraint_type`; dataset bumped to `version` 1.2.0.

## [1.1.0] - 2026-12-14

### Added
- `data/eu-micronutrient-limits.json`: 12 vitamins and minerals with EU NRV (Regulation (EU) 1169/2011), EFSA tolerable upper intake levels (Version 11, August 2025), French DGCCRF/DGAL sanitary recommendations, German BfR Opinion 006/2024 proposals, Luxembourg Grand-Ducal Regulation of 27 July 2026 binding caps, and Swiss VNem notes. Includes the EU harmonization status record (Directive 2002/46/EC Article 5, planning record updated 2026-11-30, target adoption Q1 2028).

## [1.0.0] - 2026-12-13

### Added
- `data/eu-novel-food-limits.json`: 14 nutraceutical actives verified against EUR-Lex (Regulation (EU) 2015/2283 and Implementing Regulation (EU) 2017/2470), including UK/Switzerland status and RASFF signals.
- `data/supplement-coa-limits.json`: Heavy metal caps, botanical PAHs/PAs, new MOAH caps under Regulation (EU) 2026/2695 (applicable from January 1, 2027), USP <2232>, California Prop 65, Health Canada NHP thresholds (including July 2026 draft consultation note), and microbiology benchmarks ((EC) 2073/2005, (EU) 2024/2895, Ph. Eur. 5.1.4 / 5.1.8).
