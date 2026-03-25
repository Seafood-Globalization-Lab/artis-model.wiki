The ARTIS model outputs a series of tables that make up the ARTIS database. These tables are described below with column names and descriptions. 

**Database-wide Definitions:**
- *ISO3c* - The [ISO 3166 standard](https://en.wikipedia.org/wiki/ISO_3166) is maintained by the International Organization for Standardization ([ISO](https://en.wikipedia.org/wiki/International_Organization_for_Standardization)). The [ISO 3166-1 alpha-3](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-3) is the three letter version of this standard which is more easily for humans to associate with country names. 

- *HS* - Harmonized System (HS) classification version. Also referred to as the Harmonized Commodity Description and Coding System maintained by the World Customs Organization [World Customs Organization](https://en.wikipedia.org/wiki/World_Customs_Organization) (WCO) for standardized international identification of traded products and goods. 

- *BACI* - Dataset produced by CEPII (French center for researching the world economy). "Yearly data on bilateral trade flows at the product level" derived from UN Comtrade data. 

- *FAO* - The Food and Agriculture Organization of the United Nations.

## `trade` 
ARTIS trade flows (previously snet) 

[SQL table schema](https://github.com/Seafood-Globalization-Lab/artis-database/blob/92a07e5c266ed8c42f019be1f7039f8dc520af90/create_sql_tables/create_snet.sql) in `Seafood-Globalization-Lab/artis-database` repo 

| Column Name         | R Data Type | Database Data Type | Description / Values |
|--------------------|-------------|--------------------|----------------------|
| `year`              | `int`       | `INT`            | Year in which trade took place |
| `hs_version`               | `chr`      | `VARCHAR(4)`      | Harmonized System (HS) classification version |
| `source_country_iso3c` | `chr`       | `VARCHAR(7)`      | ISO3c code for the country that produced the specific product (i.e., fishing nation or aquaculture producer) |
| `exporter_iso3c`    | `chr`       | `VARCHAR(3)`      | ISO3c code for direct exporter country |
| `importer_iso3c`    | `chr`       | `VARCHAR(3)`      | ISO3c code for direct importer country |
| `hs6`               | `chr`       | `VARCHAR(6)`      | HS 6-digit code used to identify what product is being traded |
| `sciname`           | `chr`       | `VARCHAR(100)`    | Species/species group name traded under the specific HS product and 6-digit code |
| `habitat`           | `chr`       | `VARCHAR(100)`    | Habitat in which species/species group was produced: <br> * `marine` - marine organism <br> * `inland` - freshwater organism <br> * `unknown` - unknown habitat |
| `method`            | `chr`       | `VARCHAR(100)`    | Defines method of production: <br> * `aquaculture` - produced via aquaculture <br> * `capture` - wild caught <br> * `unknown` - unknown production method |
| `dom_source`        | `chr`       | `VARCHAR(100)`    | Identifies the source for the export: <br> * `domestic` - "domestic export" produced and exported from the same country <br> * `foreign` -  "foreign export" imported from one country and then exported to another country or back to the original exporting country <br> * `error` - "error export" An export that cannot be explained by domestic or foreign export records nor production records |
| `product_weight_t`  | `num`       | `FLOAT`          | Product weight of trade record, in tonnes |
| `live_weight_t`     | `num`       | `FLOAT`          | Live weight equivalent of trade record, in tonnes |



## `consumption`  
ARTIS consumption estimates from trade.

[SQL table schema](https://github.com/Seafood-Globalization-Lab/artis-database/blob/92a07e5c266ed8c42f019be1f7039f8dc520af90/create_sql_tables/create_complete_consumption.sql) in `Seafood-Globalization-Lab/artis-database` repo 

| Column Name                | R Data Type | Database Data Type | Description / Values |
|----------------------------|------------|--------------------|----------------------|
| `year`                     | `int`      | `INTEGER`         | Year in which the apparent consumption took place |
| `hs_version`               | `chr`      | `VARCHAR(4)`      | Harmonized System (HS) classification version |
| `source_country_iso3c`     | `chr`      | `VARCHAR(7)`      | ISO3c code for the country that produced the specific product (i.e., fishing nation or aquaculture producer) |
| `exporter_iso3c`           | `chr`      | `VARCHAR(3)`      | ISO3c code for the country that was the final exporter before it arrived at the consuming country |
| `consumer_iso3c`           | `chr`      | `VARCHAR(3)`      | ISO3c code for the country consuming the species/species group |
| `consumption_source`         | `chr`      | `VARCHAR(8)`      | Categorical variable describing the general sourcing path for an aquatic resource: <br> * `domestic` - a country produced and consumed the aquatic resource without exporting it <br> * `foreign step 1` - the consuming country imported the aquatic resource directly from the producing country <br> * `foreign step 2` - the consuming country imported the aquatic resource from an intermediate exporter |
| `sciname`                  | `chr`      | `VARCHAR(33)`     | Species/species group name |
| `sciname_hs_modified`      | `chr`      | `VARCHAR(33)`     | The most resolved version of the species/species group name based on the best taxonomic resolution of the underlying HS code that it was traded under |
| `habitat`                  | `chr`      | `VARCHAR(7)`      | Habitat in which species/species group was produced: <br> * `marine` - the species produced or caught is a marine organism <br> * `inland` - the species produced or caught is a freshwater organism <br> * `unknown` - the habitat of the species produced or caught is unknown |
| `method`                   | `chr`      | `VARCHAR(11)`     | Defines method of production: <br> * `aquaculture` - the organism was produced via aquaculture <br> * `capture` - the organism was wild caught <br> * `unknown` - the production method of the organism is unknown |
| `end_use`                  | `chr`      | `VARCHAR(24)`     | Final end-use classification of the product: <br> * `direct human consumption` <br> * `fishmeal` <br> * `other` |
| `consumption_live_t`            | `num`      | `FLOAT`           | Live weight equivalent, in tonnes, of species/species group being consumed |
| `consumption_live_t_capped`            | `num`      | `FLOAT`           | Live weight equivalent, in tonnes, of species/species group being consumed (per capita thresholded at 100 kg) |
| `consumption_percap_live_kg`            | `num`      | `FLOAT`           | Live weight equivalent, in kg, of species/species group being consumed per capita |
| `consumption_percap_live_kg_capped`            | `num`      | `FLOAT`           | Live weight equivalent, in kg, of species/species group being consumed per capita (per capita thresholded at 100 kg) |


## `production`

Cleaned and standardized FAO production records for all countries in ARTIS for 1996 - 2020.

[SQL table schema](https://github.com/Seafood-Globalization-Lab/artis-database/blob/92a07e5c266ed8c42f019be1f7039f8dc520af90/create_sql_tables/create_production.sql) in `Seafood-Globalization-Lab/artis-database` repo 

| Column Name      | R Data Type | Database Data Type | Description                                          |
|------------------|------------|--------------------|------------------------------------------------------|
| `iso3c`         | `chr`      | `VARCHAR(3)`      | ISO3 code for the producing country |
| `sciname`       | `chr`      | `VARCHAR(100)`    | Species produced (matches with `sciname` column in `sciname` table) |
| `method`        | `chr`      | `VARCHAR(12)`     | Defines method of production: <br> * `aquaculture` - produced via aquaculture <br> * `capture` - wild caught <br> * `unknown` - unknown production method |
| `habitat`       | `chr`      | `VARCHAR(6)`      | Habitat in which species/species group was produced: <br> * `marine` - marine organism <br> * `inland` - freshwater organism <br> * `unknown` - unknown habitat |
| `live_weight_t` | `num`      | `FLOAT`           | Live weight in tonnes |
| `year`          | `int`      | `INTEGER`         | Year species was produced |


## `production_sau` 
Cleaned and standardized SAU production records for all countries in ARTIS for 1996 - 2019. Note all production is marine capture.

[SQL table schema](https://github.com/Seafood-Globalization-Lab/artis-database/blob/92a07e5c266ed8c42f019be1f7039f8dc520af90/create_sql_tables/create_sau_production.sql) in `Seafood-Globalization-Lab/artis-database` repo 

| Column Name           | R Data Type | Database Data Type  | Description                                         |
|----------------------|------------|--------------------|-----------------------------------------------------|
| `country_name_en`     | `chr`      | `VARCHAR(32)`     | Producing country name in English                   |
| `country_iso3_alpha`  | `chr`      | `VARCHAR(3)`      | Producing country ISO3 3-letter code                |
| `country_iso3_numeric`| `int`      | `VARCHAR(3)`      | Producing country ISO3 numeric code                 |
| `eez`                | `chr`      | `VARCHAR(42)`     | Exclusive Economic Zone                            |
| `sector`             | `chr`      | `VARCHAR(12)`     | Economic sector                                    |
| `sciname`            | `chr`      | `VARCHAR(33)`     | Species produced (matches with `sciname` column in `sciname` table) |
| `year`               | `int`      | `INTEGER`         | Year species was produced                          |
| `live_weight_t`      | `num`      | `FLOAT`           | Live weight in tonnes                              |


## `baci` 
Cleaned and standardized BACI bilateral trade records for all countries in ARTIS for 1996 - 2020.

[SQL table schema](https://github.com/Seafood-Globalization-Lab/artis-database/blob/92a07e5c266ed8c42f019be1f7039f8dc520af90/create_sql_tables/create_baci.sql) in `Seafood-Globalization-Lab/artis-database` repo 

| Column Name        | R Data Type | Database Data Type  | Description                                              |
|-------------------|------------|--------------------|----------------------------------------------------------|
| `exporter_iso3c`   | `chr`      | `VARCHAR(3)`      | ISO3 3-letter code for direct ***exporter*** country     |
| `importer_iso3c`   | `chr`      | `VARCHAR(3)`      | ISO3 3-letter code for direct ***importer*** country     |
| `hs6`              | `chr`      | `VARCHAR(6)`      | HS 6-digit code used to identify what product is being traded |
| `product_weight_t` | `num`      | `FLOAT`           | Product weight in tonnes                                |
| `hs_version`       | `chr`      | `VARCHAR(4)`      | HS code version for the year used                       |
| `year`             | `int`      | `INTEGER`         | Year trade occurred                                     |


## `code_max_resolved_taxa`
This is a conversion table to resolve a scientific name from higher order taxa (family, order, class etc) to a more specific species based on the HS product and HS version used.

[SQL table schema](https://github.com/Seafood-Globalization-Lab/artis-database/blob/92a07e5c266ed8c42f019be1f7039f8dc520af90/create_sql_tables/create_code_max_resolved_taxa.sql) in `Seafood-Globalization-Lab/artis-database` repo 

| Column Name            | R Data Type | Database Data Type  | Description                                                      |
|------------------------|------------|--------------------|------------------------------------------------------------------|
| `hs_version`          | `chr`      | `VARCHAR(4)`      | HS code version for the year                                     |
| `hs6`                | `chr`      | `VARCHAR(6)`      | HS 6-digit code used to identify what product is being traded    |
| `sciname`            | `chr`      | `VARCHAR(100)`    | Original scientific name determined by production records        |
| `sciname_hs_modified` | `chr`      | `VARCHAR(100)`    | More specific/resolved scientific name given HS version and HS product |


## `countries` 
Attribute data about countries that contains key identifiers and classifications for each country.


[SQL table schema](https://github.com/Seafood-Globalization-Lab/artis-database/blob/92a07e5c266ed8c42f019be1f7039f8dc520af90/create_sql_tables/create_countries.sql) in `Seafood-Globalization-Lab/artis-database` repo 

| Column Name     | R Data Type | Database Data Type  | Description                                            |
|----------------|------------|--------------------|--------------------------------------------------------|
| `iso3c`        | `chr`      | `VARCHAR(3)`      | ISO3 3-letter code for country                          |
| `country_name` | `chr`      | `VARCHAR(100)`    | Country name in English                                |
| `owid_region`  | `chr`      | `VARCHAR(100)`    | Country's region as defined by Our World in Data       |
| `continent`    | `chr`      | `VARCHAR(100)`    | Country's continent as defined by R countrycode package |


## `products`  
Attribute data describing the characteristics of seafood products identified by their HS 6-digit codes. This table helps classify products based on their form, state, and description for use in the ARTIS database.

[SQL table schema](https://github.com/Seafood-Globalization-Lab/artis-database/blob/92a07e5c266ed8c42f019be1f7039f8dc520af90/create_sql_tables/create_products.sql) in `Seafood-Globalization-Lab/artis-database` repo 

| Column Name     | R Data Type | Database Data Type  | Description                                                                                   |
|---------------|------------|--------------------|-----------------------------------------------------------------------------------------------|
| `hs6`         | `chr`      | `VARCHAR(6) NOT NULL` | HS 6-digit product code representing the specific product category                            |
| `description` | `chr`      | `VARCHAR(255)`    | General description of the product                                                            |
| `parent`      | `chr`      | `VARCHAR(6)`      | Parent HS6 code used for hierarchical classification                                         |
| `hs_version`  | `chr`      | `VARCHAR(4)`      | HS code version for the year used                                                             |
| `presentation`| `chr`      | `VARCHAR(25)`     | Product form: <br> * `whole` <br> * `livers and roes` <br> * `fillet` <br> * `other meat` <br> * `flours, meals, pellets` <br> * `non-fish, non-fmp form` <br> * `fats and oils` <br> * `other body parts` |
| `state`       | `chr`      | `VARCHAR(20)`     | Product state: <br> * `live` <br> * `frozen` <br> * `preserved` <br> * `fresh` <br> * `not for humans` <br> * `reduced` |




