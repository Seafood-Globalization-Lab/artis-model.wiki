The ARTIS model outputs a series of tables that make up the ARTIS database. These tables are described below with column names and descriptions. 

### ARTIS (aka trade or snet)

| Column Name | Description / Values |
| ----------- | ----------- |
| `source_country_iso3c` | ISO3c code for the country that produced the specific product  (i.e., fishing nation or aquaculture producer)|
| `exporter_iso3c` | ISO3c code for direct exporter country |
| `importer_iso3c` | ISO3c code for direct importer country |
| `hs6` | HS 6-digit code used to identify what product is being traded |
| `sciname` | species/species group name traded under the specific HS product and 6-digit code|
| `habitat`| habitat in which species/species group was produced <br> *  `marine`  - the species produced or caught is a marine organism <br> * `inland` - the species produced or caught is a freshwater organism <br> * `unknown`  - the habitat of the species produced or caught is a unknown |
| `method` | defines method of production <br> * `aquaculture` - the organism was produced via aquaculture <br> * `capture` - the organism was wild caught <br> * `unknown` - the production method of the organism is unknown|
