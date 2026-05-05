- Update Wiki pages
  - Data dictionary
  - GitHub Repo tag mapping for each version (`artis-model`, `artis-hpc`, `artis-eml-knb-submit`)
- Model Version announcement card
  - GitHub Discussions Post
  - Email to collaborators
- Add DOI to artis-model Release notes
- Add DOI to artis-manual

Anything else?

## Draft Model Release Announcements

### Email 

Subject: 🐟 New ARTIS v1.2 Database Release: Now Available on KNB

```
╔═════════════════════════════════════════════╗
║                                             ║
║  ██████╗  ██████╗  ████████╗██╗  ██████╗    ║
║  ██╔══██╗ ██╔══██╗    ██╔╝  ██║ ██╔════╝    ║
║  ███████║ ██████╔╝    ██║   ██║ ╚██████╗    ║
║  ██╔══██║ ██╔══██╗    ██║   ██║  ╚═══███╗   ║
║  ██║  ██║ ██║  ██║    ██║   ██║  ██████╔╝   ║
║  ╚═╝  ╚═╝ ╚═╝  ╚═╝    ╚═╝   ╚═╝  ╚═════╝    ║
╚═════════════════════════════════════════════╝
```
Hi everyone,

🎉 We're excited to announce that ARTIS v1.2 is now publicly available on KNB (Knowledge Network for Biocomplexity) data repository.

ARTIS (Aquatic Resource Trade In Species) reconstructs global seafood supply chains by tracing trade flows and production data to provide per-country, per-species estimates of seafood trade and consumption.

—— What v1.2 Covers ——

- HS versions: HS96, HS02, HS07, HS12, HS17
- Years: 1996-2020
- Production type: FAO
- Taxa represented: 2,774 
- Data tables: 
  - trade
  - consumption
  - reference tables (x6)

—— What's New in v1.2 ——

1) This release includes an updated fishmeal preference species list, informed by industry reports and grey literature [(Clawson et al. 2026)](https://github.com/Seafood-Globalization-Lab/artis-model/blob/v1.2.0/10.1088/2976-601X/ae38e4). This change affects how species are prioritized for allocation to fishmeal and fish oil codes, and may produce differences in consumption estimates relative to v1.0.
2) Significant updates to the calculation of the consumption table; adds viability to multi-step trade flows through major logic changes that refine how domestic and foreign consumption are calculated, per-capita limits are applied, and fishmeal allocations are made.
3) The ARTIS database has undergone some structural changes that may impact your existing code. We thought deeply on the best way to organize, describe, and name our data moving forward. See the ARTIS v1.2 release notes for details https://github.com/Seafood-Globalization-Lab/artis-model/releases/tag/v1.2.0

—— Access the Data ——

🐟 KNB data repository --> https://doi.org/10.5063/F1ZS2V05

—— Companion Resources ——

- **Database Dictionary & Wiki**: https://github.com/Seafood-Globalization-Lab/artis-model/wiki/ARTIS-Database-Dictonary-v1.2
- **Questions or issues? Post in GitHub Discussions**: https://github.com/orgs/Seafood-Globalization-Lab/discussions
- **ARTIS Manual (methods, data access, FAQs)**: https://seafood-globalization-lab.github.io/artis-manual/
  - *Please note this is not fully up-to-date with the ARTIS v1.2* We are diligently working on updating all of our documentation. 

—— Please Cite Data as ——

Jessica Gephart, & Althea Marks. (2026). Aquatic Resource Trade in Species (ARTIS) Database v1.2 FAO 1996-2020. Knowledge Network for Biocomplexity. https://doi.org/10.5063/F1ZS2V05.

Best,
[YOUR NAME]
Seafood Globalization Lab


