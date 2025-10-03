The ARTIS model relies on multiple external datasets. This page documents each data source ingested into the model.

## FAO [GLOBAL FISHERY PRODUCTION  (1950 - 2023)](https://www.fao.org/fishery/en/collection/global_production?lang=en)

**Description:** 
> Food and Agriculture Organization of the United Nations Global Fishery Production. "*This dataset covers annual series of total fishery and aquaculture production from 1950. Data cover fish, crustaceans, molluscs, aquatic mammals, other aquatic animals, residues and plants taken for commercial, industrial, recreational and subsistence purposes from inland, brackish and marine waters.*" (FAO Global Fishery production FIproduction_E.html metadata file)

**Cite As:**
> © FAO. 2025. Global Production. In: Fisheries and Aquaculture. [Cited Thursday, June 12th 2025]. 

**License:** 
CC BY–NC–SA 3.0 IGO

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


**Data Schema and Descriptions:** 

| Column Name | Description |
| ----------- | ----------- |
| COUNTRY.UN_CODE | Country or territory |
| AREA.CODE | FAO major fishing area |
| PRODUCTION_SOURCE_DET.CODE | Production source |
| SPECIES.ALPHA_3_CODE | ASFIS species list |
| PERIOD | Year |
| MEASURE | Unit |
| VALUE | Quantity |
| STAUS | FAO SDMX statistical symbol |

## FAO [Population and Employment / Annual population (All Data)](https://www.fao.org/faostat/en/#data/OA)

**Description:** 
> The FAOSTAT Population module contains time series data on population, by sex and urban/rural. The series consist of both estimates and projections for different periods as available from the original sources, namely:
>1. Population data refers to the World Population Prospects: The 2019 Revision from the UN Population Division.
>2. Urban/rural population data refers to the World Urbanization Prospects: The 2018 Revision from the UN Population Division.

**Cite As:**

**License:** 
CC BY–NC–SA 3.0 IGO

**Data Schema and Descriptions:** 

## [Sea Around Us Marine Capture Production](https://www.seaaroundus.org/)

**Description:** 
> The Sea Around Us is a research initiative at the University of British Columbia and the University of Western Australia. By performing catch reconstructions, the program assesses the impact of fisheries on the marine ecosystems of the world and offers mitigating solutions to a range of stakeholders.

**Cite As:**
> Pauly D., Zeller D., Palomares M.L.D. (Editors), 2020. Sea Around Us Concepts, Design and Data (seaaroundus.org)

**License:** 
[CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/)

**Data Schema and Descriptions:** 

| Column Name | Description |
| ----------- | ----------- |

## [BACI International Bilateral Trade](https://www.cepii.fr/CEPII/en/bdd_modele/bdd_modele_item.asp?id=37)

**Description:** 
> BACI provides data on bilateral trade flows for 200 countries at the product level (5000 products). Products correspond to the "Harmonized System" nomenclature (6 digit code).

**Cite As:**
>Gaulier, Guillaume, and Soledad Zignago. "Baci: international trade database at the product-level (the 1994-2007 version)." (2010).

**License:** 
[Etalab 2.0](https://www.etalab.gouv.fr/wp-content/uploads/2018/11/open-licence.pdf)

**Attribute with:** 
>Ministry of xxx—Original data downloaded from http://www.data.gouv.fr/fr/
datasets/xxx/, updated on dd Month yyy.

**Data Schema and Descriptions:** 

| Column Name | Description |
| ----------- | ----------- |

## UN Commtrade

**Description:** 

**Cite As:**

**License:** 

**Data Schema and Descriptions:** 

| Column Name | Description |
| ----------- | ----------- |

## [FishBase](https://www.fishbase.org.au/v4)

**Description:** 
>FishBase is a global biodiversity information system on finfishes. From its initial goal to provide key facts on population dynamics for 200 major commercial species, FishBase has now grown to having a wide range of information on all species currently known in the world: taxonomy, biology, trophic ecology, life history, and uses, as well as historical data reaching back to 250 years.

**Cite As:**
>Froese, R. and D. Pauly. Editors. 2025. FishBase.
World Wide Web electronic publication.
www.fishbase.org, version (04/2025).

**License:** 
[CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/?ref=chooser-v1)

**Data Schema and Descriptions:** 

| Column Name | Description |
| ----------- | ----------- |

## SealifeBase

**Description:** 

**Cite As:**

**License:** 

**Data Schema and Descriptions:** 

| Column Name | Description |
| ----------- | ----------- |

## [WoRMS World Registry of Marine Species](https://www.marinespecies.org/)

**Description:** 
> The aim of a World Register of Marine Species (WoRMS) is to provide an authoritative and comprehensive list of names of marine organisms, including information on synonymy. While the highest priority goes to valid names, other names in use are included so that this register can serve as a guide to interpret taxonomic literature.
>
>The content of WoRMS is controlled by taxonomic and thematic experts, not by database managers. WoRMS has an editorial management system where each taxonomic group is represented by an expert who has the authority over the content, and is responsible for controlling the quality of the information. Each of these main taxonomic editors can invite several specialists of smaller groups within their area of responsibility to join them. 

**Cite As:**
>[WoRMS Editorial Board](https://www.marinespecies.org/aphia.php?p=popup&name=citation) (2025). World Register of Marine Species. Available from https://www.marinespecies.org at VLIZ. Accessed 2025-06-12. doi:10.14284/170

**License:** 
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

**Data Schema and Descriptions:** 

| Column Name | Description |
| ----------- | ----------- |

## EUMOFA - European Market Observatory for Fisheries and Aquaculture Products

**Description:** 

> The European Market Observatory for fisheries and aquaculture products (EUMOFA) is a market intelligence tool on the European Union fisheries and aquaculture sector, developed by the European Commission. It aims to increase market transparency and efficiency, analyses EU markets dynamics, and supports business decisions and policy-making.
>
>EUMOFA enables direct monitoring of volumes, values and prices of fisheries and aquaculture products, from the first sale to retail stage, including imports and exports. Data are collected from EU countries, the Faroe Islands, Iceland, Norway, the United Kingdom and from EU institutions

[Bulk download for "Yearly-Processing" Data](https://eumofa.eu/bulk-download)

Yearly processing data is compiled / appended to an ARTIS file `model_inputs_raw/EUMOFA_compiled.csv`. This is AM's best guess 2025-08, compilation script is unknown. v1.1.0 file version runs from 2001-2018. The latest download is 2010-2023. 

**Cite As:**

**License:** 

**Data Schema and Descriptions:** 

| Column Name | Description |
| ----------- | ----------- |