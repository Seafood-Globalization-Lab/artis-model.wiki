The ARTIS model outputs a series of tables that make up the ARTIS database. These tables are described below with column names and descriptions. 

### ARTIS Trade (aka snet)

| Column Name | Description / Values |
| ----------- | ----------- |
| `source_country_iso3c` | ISO3c code for the country that produced the specific product  (i.e., fishing nation or aquaculture producer)|
| `exporter_iso3c` | ISO3c code for direct exporter country |
| `importer_iso3c` | ISO3c code for direct importer country |
| `hs6` | HS 6-digit code used to identify what product is being traded |
| `sciname` | species/species group name traded under the specific HS product and 6-digit code|
| `habitat`| habitat in which species/species group was produced: <br> *  `marine`  - the species produced or caught is a marine organism <br> * `inland` - the species produced or caught is a freshwater organism <br> * `unknown`  - the habitat of the species produced or caught is a unknown |
| `method` | defines method of production: <br> * `aquaculture` - the organism was produced via aquaculture <br> * `capture` - the organism was wild caught <br> * `unknown` - the production method of the organism is unknown|
| `dom_source` | Identifies the source for the export: <br> * `domestic` - An export where the specific product was produced in the same country as it was exported from <br> * `foreign` - An export where a specific product is imported from a source country and then re-exported by another country <br> * `error` - An export that cannot be explained by domestic or foreign export records nor production records|
| `product_weight_t` | product weight of trade record, in tonnes |
| `live_weight_t` | live weight equivalent of trade record, in tonnes |
| `year` | year in which trade took place |

### ARTIS Consumption

| Column Name | Description / Values |
| ----------- | ----------- |
| `source_country_iso3c` | ISO3c code for the country that produced the specific product  (i.e., fishing nation or aquaculture producer) |
| `exporter_iso3c` | ISO3c code for the country that was the final exporter before it arrived at the consuming country |
| `consumer_iso3c` | ISO3c code for the country consuming the species/species group |
| `consumption_type` | indicator of whether the consumed product is domestic or foreign: <br> * `domestic` - the consuming country is the same as the producing country <br> * `foreign` - the consuming country is different than the producing country |
| `sciname` | species/species group name |
| `sciname_hs_modified` | the most resolved version of the species/species group name based on the best taxonomic resolution of the underlying HS code that it was traded under |
| `habitat`| habitat in which species/species group was produced: <br> *  `marine`  - the species produced or caught is a marine organism <br> * `inland` - the species produced or caught is a freshwater organism <br> * `unknown`  - the habitat of the species produced or caught is a unknown |
| `method` | defines method of production: <br> * `aquaculture` - the organism was produced via aquaculture <br> * `capture` - the organism was wild caught <br> * `unknown` - the production method of the organism is unknown|
| `dom_source` | Identifies the source for the export: <br> * `domestic` - An export where the specific product was produced in the same country as it was exported from <br> * `foreign` - An export where a specific product is imported from a source country and then re-exported by another country <br> * `error` - An export that cannot be explained by domestic or foreign export records nor production records |
| `consumption_live_t` | live weight equivalent, in tonnes, of species/species group being consumed (per capita thresholded at 100 kg) |
`original_consumption_live_t` | live weight equivalent, in tonnes, of species/species group being consumed (no per capita thresholded) |
| `year` | year in which the apparent consumption took place |




