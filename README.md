# EU Nutraceutical Regulatory and Technical Pharmacopoeia Datasets (Open Data)

Structured, source-verified JSON datasets maintained by **XIX** ([xix.maison](https://xix.maison)), a French nutraceutical house rooted in Corrèze (department 19, France).

Current release: **v1.4.0** (2026-12-27). Contact: `contact@xix.maison`.

Every threshold is verified directly against primary texts (EUR-Lex Official Journal acts, ISO/IEC 17025, European Pharmacopoeia EDQM, USP <2232>, OEHHA California Prop 65, Health Canada).

## Datasets Included

| File | Scope | Last Verified | Reference (EN / FR / DE) |
| :--- | :--- | :--- | :--- |
| `data/eu-novel-food-limits.json` | 14 entry records mapped to 14 unique molecules (9 authorised, 5 other) (typed `molecules` array) under EU Novel Food Regulation (EU) 2015/2283 & Union List (EU) 2017/2470, with adult/pregnancy/child caps, grade variants, data protection, RASFF signals and UK/CH status | 2026-12-17 | [EN](https://xix.maison/en/dossiers/eu-novel-food-limits) · [FR](https://xix.maison/fr/dossiers/plafonds-novel-food-europe) · [DE](https://xix.maison/de/dossiers/eu-novel-food-hoechstmengen) |
| `data/supplement-coa-limits.json` | Heavy metals (EU 2023/915 vs. USP <2232>, Prop 65, Health Canada), PAHs/PAs, MOAH 2027 caps (EU 2026/2695), and microbiology | 2026-12-14 | [EN](https://xix.maison/en/dossiers/supplement-coa-iso-17025-heavy-metals) · [FR](https://xix.maison/fr/dossiers/certificat-analyse-coa-metaux-lourds) · [DE](https://xix.maison/de/dossiers/analysezertifikat-coa-schwermetalle-eu) |
| `data/eu-micronutrient-limits.json` | 12 vitamins and minerals: EU NRV, EFSA tolerable upper intake levels (v11, August 2025), French DGCCRF/DGAL recommendations, German BfR Opinion 006/2024, Luxembourg 2026 binding caps, Swiss VNem notes | 2026-12-14 | [EN](https://xix.maison/en/dossiers/eu-vitamin-mineral-maximum-levels) · [FR](https://xix.maison/fr/dossiers/doses-maximales-vitamines-mineraux-europe) · [DE](https://xix.maison/de/dossiers/hoechstmengen-vitamine-mineralstoffe-eu) |
| `data/eu-nutraceutical-pharmacopoeia.json` | 4 technical substance monographs (`beta-NMN` CAS 1094-61-7, `astaxanthin` CAS 472-61-7, `L-ergothioneine` CAS 497-30-3, `PQQ disodium salt` CAS 122628-50-6): Official Journal EU specifications, human clinical trial registries, COA metrology requirements, and cross-border regulatory status (EU, FR, DE, UK, CH, US) | 2026-12-27 | [EN](https://xix.maison/en/pharmacopoeia) · [FR](https://xix.maison/fr/pharmacopee) · [DE](https://xix.maison/de/pharmakopoe) |

Live canonical JSON endpoints served with CORS enabled (`Access-Control-Allow-Origin: *`):
- `https://xix.maison/data/eu-novel-food-limits.json`
- `https://xix.maison/data/supplement-coa-limits.json`
- `https://xix.maison/data/eu-micronutrient-limits.json`
- `https://xix.maison/data/eu-nutraceutical-pharmacopoeia.json`

## Technical Pharmacopoeia and Public Resources

- **4 pilot technical monographs** (β-NMN, astaxanthin, L-ergothioneine, PQQ disodium): https://xix.maison/en/pharmacopoeia
- **30-term technical glossary** (FR / EN / DE): https://xix.maison/en/glossary
- **Dossier 07: fasted lipophilics and INFOGEST 2.0**: https://xix.maison/en/dossiers/lipophilic-fasted-infogest
- **Three free interactive calculators** (COA heavy metals, vitamin and mineral limits, Novel Food status): https://xix.maison/en/tools
- **Methodology and correction policy**: https://xix.maison/en/dossiers/methodology

## Mirrors and Archive

- Zenodo (concept DOI, all versions): https://doi.org/10.5281/zenodo.25227988
- Zenodo (version 1.3.0 DOI): https://doi.org/10.5281/zenodo.25227989
- Hugging Face dataset: https://huggingface.co/datasets/xix-maison/eu-nutraceutical-regulations
- Kaggle dataset: https://www.kaggle.com/datasets/xixmaison/eu-nutraceutical-regulatory-datasets
- data.gouv.fr (organisation Maison XIX): https://www.data.gouv.fr/organizations/maison-xix

## Methodology, Conflict Disclosure, and Corrections

- **Verification protocol:** https://xix.maison/en/dossiers/methodology ([FR](https://xix.maison/fr/dossiers/methode) · [DE](https://xix.maison/de/dossiers/methodik))
- **Conflict-of-interest disclosure:** XIX is a commercial nutraceutical house in pre-launch and is not a public agency or legal advisory firm. These datasets include molecules absent from the XIX formula and link directly to primary regulatory texts so any figure can be audited independently.
- **Report an error or Official Journal update:** open an issue in this repository or email `contact@xix.maison` with a link to the primary official source. No figure is altered silently; all changes are recorded in `CHANGELOG.md` and in the public revision log on `xix.maison`.

## Interactive Open-Data Calculators

Free, tracker-free tools that run directly from these datasets (no sign-up, calculations in the browser):

- Hub: https://xix.maison/en/tools (FR: /fr/outils, DE: /de/rechner)
- COA Heavy Metals Calculator (ppm to µg/day): https://xix.maison/en/tools/coa-heavy-metals-calculator
- EU Vitamin & Mineral Limit Checker (NRV %, EFSA UL, BfR, Luxembourg, Switzerland): https://xix.maison/en/tools/eu-vitamin-mineral-limit-checker
- EU, UK & Swiss Novel Food Status Checker (14 molecules, population caps, grade rules, 5-year data protection): https://xix.maison/en/tools/eu-novel-food-status-checker

## License

Released under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). Attribution: `XIX (https://xix.maison)`.
