## Overview

Our model relies on multiple external datasets. This page documents each data source.


## Data Sources

### FAO [GLOBAL FISHERY PRODUCTION  (1950 - 2022)](https://www.fao.org/fishery/en/collection/global_production?lang=en)

**Description:** 
Food and Agriculture Organization of the United Nations Global Fishery Production. "*This dataset covers annual series of total fishery and aquaculture production from 1950. Data cover fish, crustaceans, molluscs, aquatic mammals, other aquatic animals, residues and plants taken for commercial, industrial, recreational and subsistence purposes from inland, brackish and marine waters.*" (FAO Global Fishery production FIproduction_E.html metadata file)

**Variable Descriptions:** 
- "Production of fish, crustaceans and molluscs is expressed in live weight, that is the nominal weight of the aquatic organisms at the time of capture:
- "The harvest of aquatic plants is given in wet weight"
- "Quantities are given in tonnes (=1000 kg)"
- "The value of aquaculture, converted from local currencies, is reported in thousands US dollars using appropriate exchange rates and is expressed in nominal terms"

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

**Licence**
CC BY–NC–SA 3.0 IGO
