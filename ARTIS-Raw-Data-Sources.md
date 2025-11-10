The ARTIS model relies on multiple external datasets. This page documents each data source ingested into the model.

## FAO [GLOBAL FISHERY PRODUCTION  (1950 - 2023)](https://www.fao.org/fishery/en/collection/global_production?lang=en)

**Description:**  
> Food and Agriculture Organization of the United Nations Global Fishery Production. "*This dataset covers annual series of total fishery and aquaculture production from 1950. Data cover fish, crustaceans, molluscs, aquatic mammals, other aquatic animals, residues and plants taken for commercial, industrial, recreational and subsistence purposes from inland, brackish and marine waters.*" (FAO Global Fishery production FIproduction_E.html metadata file)

**Cite As:**  
```
© FAO. 2025. Global Production. In: Fisheries and Aquaculture. [Cited Thursday, June 12th 2025]. 
```

**License:**  
`CC BY–NC–SA 3.0 IGO`

**Access**  
Download directly from public website.

**Included Files:**
```bash
GlobalProduction_2025.10/
├── CL_FI_COUNTRY_GROUPS.csv
├── CL_FI_PRODUCTION_SOURCE_DET.csv
├── CL_FI_SPECIES_GROUPS.csv
├── CL_FI_SYMBOL_SDMX.csv
├── CL_FI_WATERAREA_GROUPS.csv
├── CL_History.txt
├── CL_Index.txt
├── DSD_FI_PRODUCTION.xlsx
├── FIproduction_E.html
├── FIproduction_F.html
├── FIproduction_S.html
├── FSJ_UNIT.csv
├── Global_production_quantity.csv
├── ISSCAAP.pdf
├── MAP.jpg
├── NOTES_AQUACULTURE_COUNTRY_En.html
├── NOTES_AQUACULTURE_COUNTRY_Es.html
├── NOTES_AQUACULTURE_COUNTRY_Fr.html
├── NOTES_CAPTURE_COUNTRY_En.html
├── NOTES_CAPTURE_COUNTRY_Es.html
├── NOTES_CAPTURE_COUNTRY_Fr.html
└── ReadMe.txt
```

## [BACI International Bilateral Trade](https://www.cepii.fr/CEPII/en/bdd_modele/bdd_modele_item.asp?id=37)

**Description:**  
> BACI provides data on bilateral trade flows for 200 countries at the product level (5000 products). Products correspond to the "Harmonized System" nomenclature (6 digit code).

**Cite As:**  
```
Gaulier, Guillaume, and Soledad Zignago. "Baci: international trade database at the product-level (the 1994-2007 version)." (2010).
```

**Access**  
Download from public website.

**License:**  
[`Etalab 2.0`](https://www.etalab.gouv.fr/wp-content/uploads/2018/11/open-licence.pdf)

**Included Files:**  
```bash
baci_raw/
├── BACI_HS02_V202501/
│   ├── BACI_HS02_Y2002_V202501.csv
│   ├── BACI_HS02_Y2003_V202501.csv
│   ├── BACI_HS02_Y2004_V202501.csv
│   ├── BACI_HS02_Y2005_V202501.csv
│   ├── BACI_HS02_Y2006_V202501.csv
│   ├── BACI_HS02_Y2007_V202501.csv
│   ├── BACI_HS02_Y2008_V202501.csv
│   ├── BACI_HS02_Y2009_V202501.csv
│   ├── BACI_HS02_Y2010_V202501.csv
│   ├── BACI_HS02_Y2011_V202501.csv
│   ├── BACI_HS02_Y2012_V202501.csv
│   ├── BACI_HS02_Y2013_V202501.csv
│   ├── BACI_HS02_Y2014_V202501.csv
│   ├── BACI_HS02_Y2015_V202501.csv
│   ├── BACI_HS02_Y2016_V202501.csv
│   ├── BACI_HS02_Y2017_V202501.csv
│   ├── BACI_HS02_Y2018_V202501.csv
│   ├── BACI_HS02_Y2019_V202501.csv
│   ├── BACI_HS02_Y2020_V202501.csv
│   ├── BACI_HS02_Y2021_V202501.csv
│   ├── BACI_HS02_Y2022_V202501.csv
│   ├── BACI_HS02_Y2023_V202501.csv
│   ├── country_codes_V202501.csv
│   ├── product_codes_HS02_V202501.csv
│   └── Readme.txt
├── BACI_HS07_V202501/
│   └── [CSV files by year ...]
├── BACI_HS12_V202501/
│   └── [CSV files by year ...]
├── BACI_HS17_V202501/
│   └── [CSV files by year ...]
├── BACI_HS22_V202501/
│   └── [CSV files by year ...]
└── BACI_HS96_V202501/
    └── [CSV files by year ...]
```

## [Sea Around Us Marine Capture Production](https://www.seaaroundus.org/)

> [!NOTE]  
> SAU is only used in the "ARTIS SAU" version (default is "ARTIS FAO"). In the "ARTIS SAU" version SAU production replaced FAO marine capture data.

**Description:**  
> The Sea Around Us is a research initiative at the University of British Columbia and the University of Western Australia. By performing catch reconstructions, the program assesses the impact of fisheries on the marine ecosystems of the world and offers mitigating solutions to a range of stakeholders.

**Cite As:**  
```
Pauly D., Zeller D., Palomares M.L.D. (Editors), 2020. Sea Around Us Concepts, Design and Data (seaaroundus.org)
```

**License:**  
[`CC BY-NC 4.0`](https://creativecommons.org/licenses/by-nc/4.0/)

**Access**  
Request data from maintainers.

**Included Files:**  
```bash
SAU_Production_Data.csv
sau_species.csv
SAUProduction_Data.csv
```

## FAO [Population and Employment / Annual population (All Data)](https://www.fao.org/faostat/en/#data/OA)

**Description:**  
> The FAOSTAT Population module contains time series data on population, by sex and urban/rural. The series consist of both estimates and projections for different periods as available from the original sources, namely:  
>1. Population data refers to the World Population Prospects: The 2019 Revision from the UN Population Division.  
>2. Urban/rural population data refers to the World Urbanization Prospects: The 2018 Revision from the UN Population Division.  

**Cite As:**  
```
FAO. December 31, 2024. FAOSTAT: Annual Population. [Accessed on 25 August 2025]. https://www.fao.org/faostat/en/#data/QC. Licence: CC-BY-4.0.
```

**License:**  
`CC BY–NC–SA 3.0 IGO`

**Access**  
Download directly from public website.

**Included Files:**  
```bash
Population_E_ALL_data/
├── Population_E_All_Data_NOFLAG.csv
├── Population_E_All_Data.csv
├── Population_E_AreaCodes.csv
├── Population_E_Elements.csv
├── Population_E_Flags.csv
└── Population_E_ItemCodes.csv
```

## [FishBase](https://www.fishbase.org.au/v4) & [Sealifebase](https://sealifebase.se)

**Description:**  
> FishBase is a global biodiversity information system on finfishes. From its initial goal to provide key facts on population dynamics for 200 major commercial species, FishBase has now grown to having a wide range of information on all species currently known in the world: taxonomy, biology, trophic ecology, life history, and uses, as well as historical data reaching back to 250 years.

> The long-term goal of this project [Sealifebase] is to create and maintain a FishBase-like information system for all non-fish marine organisms, ca. 400,000 spp. Of these, marine organisms (about 240,000 spp) are the target of the current project phase. It will not provide yet another authority list of species, but rather, for each species included, make available the biological and ecological information necessary to conduct biodiversity and ecosystem studies, taking advantage of lists of species already available on paper and electronically, and using the scientific names as ‘hook’ to organize biodiversity information.  

**Cite As:**  
```
Froese, R. and D. Pauly. Editors. 2025. FishBase. World Wide Web electronic publication. www.fishbase.org, version (04/2025).
```

```
Palomares, M.L.D. and D. Pauly. Editors. 2025. SeaLifeBase. World Wide Web electronic publication. www.sealifebase.org, version (04/2025).
```

**License:**  
[`CC BY-NC 4.0`](https://creativecommons.org/licenses/by-nc/4.0/?ref=chooser-v1)

**Access**
Pull fishbase and sealifebase data tables through the R package [`rfishbase`](https://docs.ropensci.org/rfishbase/). Versions are frozen snapshots of the the database.

**Included Files:** 
```bash
fishbase_sealifebase_[yyyymmdd]/
├── connames.parquet
├── fb_aquarium.csv
├── fb_common_raw.csv
├── fb_common_to_sci.csv
├── fb_species_raw.csv
├── fb_synonyms_clean.csv
├── fb_synonyms_raw.csv
├── fb_taxa_info.csv
├── slb_aquarium.csv
├── slb_common_raw.csv
├── slb_common_to_sci.csv
├── slb_species_raw.csv
├── slb_synonyms_clean.csv
├── slb_synonyms_raw.csv
└── slb_taxa_info.csv
```

## EUMOFA - European Market Observatory for Fisheries and Aquaculture Products

**Description:**  
> The European Market Observatory for fisheries and aquaculture products (EUMOFA) is a market intelligence tool on the European Union fisheries and aquaculture sector, developed by the European Commission. It aims to increase market transparency and efficiency, analyses EU markets dynamics, and supports business decisions and policy-making.  
>  
> EUMOFA enables direct monitoring of volumes, values and prices of fisheries and aquaculture products, from the first sale to retail stage, including imports and exports. Data are collected from EU countries, the Faroe Islands, Iceland, Norway, the United Kingdom and from EU institutions  

[Bulk download for "Yearly-Processing" Data](https://eumofa.eu/bulk-download)  

Yearly processing data is compiled / appended to an ARTIS file `model_inputs_raw/EUMOFA_compiled.csv`. This is AM's best guess 2025-08, compilation script is unknown. v1.1.0 file version runs from 2001-2018. The latest download is 2010-2023. 

**Cite As:**  

**License:**  
[`CC BY 4.0`](https://creativecommons.org/licenses/by/4.0/)

**Included Files:**  
```bash
EUMOFA_Yearly_Processing.csv
```

>[NOTE!]
> This raw data file likely produces `EUMOFA_compiled.csv`

## UN Comtrade

**Description:**  
> The UN COMTRADE Database is maintained by the DESA/UN Statistics Division. It provides detailed import and export statistics for goods and services reported by the statistical authorities of nearly 200 countries and areas since 1962. With tens of billions of data points, it is regarded as the most comprehensive online trade database. Users can access information on imports and exports of goods and services. 

**Cite As:**  
```
United Nations Statistics Division (UNSD) of the Department of Economic and Social Affairs (UNDESA). (2024). UN Comtrade Database. https://comtradeplus.un.org/.
```

**License:**  
[License Agreement](https://comtrade.un.org/licenseagreement.html)  
- [Policy on use and re-dissemination](https://uncomtrade.org/docs/policy-on-use-and-re-dissemination/)

**Access:**  
[`Seafood-Globalization-Lab/UN_comtrade_data_pipeline`](https://github.com/Seafood-Globalization-Lab/UN_comtrade_data_pipeline) repository through the API with paid credentials.

**Included Files:**  
FIXIT: Verify this is true -AM 2025-10-03

```
ALL_HS_Codes.csv
```

## EU Council Regulations Annex 

## [WoRMS World Registry of Marine Species](https://www.marinespecies.org/)

> [!NOTE] 
> WoRMS is not currently used in ARTIS.

**Description:**  
> The aim of a World Register of Marine Species (WoRMS) is to provide an authoritative and comprehensive list of names of marine organisms, including information on synonymy. While the highest priority goes to valid names, other names in use are included so that this register can serve as a guide to interpret taxonomic literature.  
>  
> The content of WoRMS is controlled by taxonomic and thematic experts, not by database managers. WoRMS has an editorial management system where each taxonomic group is represented by an expert who has the authority over the content, and is responsible for controlling the quality of the information. Each of these main taxonomic editors can invite several specialists of smaller groups within their area of responsibility to join them.  

**Cite As:**  
```
[WoRMS Editorial Board](https://www.marinespecies.org/aphia.php?p=popup&name=citation) (2025). World Register of Marine Species. Available from https://www.marinespecies.org at VLIZ. Accessed 2025-06-12. doi:10.14284/170
```

**License:**  
[`CC BY 4.0`](https://creativecommons.org/licenses/by/4.0/)

# Need Source Verification

```
seafood_conversion_factors.csv
TaxonFunctionalCommercial_Clean.csv
```
