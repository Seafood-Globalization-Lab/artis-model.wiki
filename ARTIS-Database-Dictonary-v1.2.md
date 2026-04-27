The ARTIS model outputs a series of tables that make up the ARTIS database. These tables are described below with column names and descriptions. 
 
**Database-wide Definitions:**
- *ISO3c* - The [ISO 3166 standard](https://en.wikipedia.org/wiki/ISO_3166) is maintained by the International Organization for Standardization ([ISO](https://en.wikipedia.org/wiki/International_Organization_for_Standardization)). The [ISO 3166-1 alpha-3](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-3) is the three letter version of this standard which is more easily for humans to associate with country names. 
- *HS* - Harmonized System (HS) classification version. Also referred to as the Harmonized Commodity Description and Coding System maintained by the [World Customs Organization](https://en.wikipedia.org/wiki/World_Customs_Organization) (WCO) for standardized international identification of traded products and goods. 
- *BACI* - Dataset produced by CEPII (French center for researching the world economy). "Yearly data on bilateral trade flows at the product level" derived from UN Comtrade data. 
- *FAO* - The Food and Agriculture Organization of the United Nations.
## `trade` 
ARTIS trade flows.
 
| Column Name             | R Data Type | Database Data Type | Description / Values |
|------------------------|-------------|--------------------|----------------------|
| `year`                  | `int`       | `INT`              | Year in which trade took place |
| `hs_version`            | `chr`       | `VARCHAR(4)`       | Harmonized System (HS) classification version |
| `prod_country_iso3c`    | `chr`       | `VARCHAR(7)`       | ISO3c code for the country that produced the specific product (i.e., fishing nation or aquaculture producer) |
| `exporter_iso3c`        | `chr`       | `VARCHAR(3)`       | ISO3c code for the direct exporter country |
| `importer_iso3c`        | `chr`       | `VARCHAR(3)`       | ISO3c code for the direct importer country |
| `export_type`           | `chr`       | `VARCHAR(100)`     | Identifies the origin of the exported product, distinguishing whether it was produced domestically or re-exported after being imported from another country: <br> * `domestic` - The product was produced and exported from the same country <br> * `foreign` - The product was imported from one country and subsequently re-exported to another country, or back to the original exporting country <br> * `error` - An export that cannot be explained by domestic or foreign export records nor production records |
| `hs6`                   | `chr`       | `VARCHAR(6)`       | HS 6-digit code used to identify what product is being traded |
| `sciname`               | `chr`       | `VARCHAR(100)`     | Species/species group scientific name |
| `habitat`               | `chr`       | `VARCHAR(100)`     | The aquatic environment in which the species/species group was produced: <br> * `marine` - Species originating from saltwater environments, includes brackish environments <br> * `inland` - Species originating from freshwater environments <br> * `unknown` - Habitat not determined or not recorded |
| `method`                | `chr`       | `VARCHAR(100)`     | The production method used to obtain the species/species group: <br> * `aquaculture` - Farmed through controlled cultivation of aquatic organisms <br> * `capture` - Wild-caught through fishing activities <br> * `unknown` - Production method not recorded |
| `product_weight_t`      | `num`       | `FLOAT`            | The weight of the traded product in its reported form, in tonnes |
| `live_weight_t`         | `num`       | `FLOAT`            | Live weight equivalent of trade record, in tonnes |
 
 
 
## `consumption`  
ARTIS consumption estimates from trade.
 
| Column Name                       | R Data Type | Database Data Type | Description / Values |
|----------------------------------|------------|--------------------|----------------------|
| `year`                            | `int`      | `INTEGER`          | Year in which the apparent consumption took place |
| `hs_version`                      | `chr`      | `VARCHAR(4)`       | Harmonized System (HS) classification version |
| `prod_country_iso3c`              | `chr`      | `VARCHAR(7)`       | ISO3c code for the country that produced the specific product (i.e., fishing nation or aquaculture producer) |
| `exporter_iso3c`                  | `chr`      | `VARCHAR(3)`       | ISO3c code for the country that was the final exporter before it arrived at the consuming country |
| `consumer_iso3c`                  | `chr`      | `VARCHAR(3)`       | ISO3c code for the country consuming the species/species group |
| `consumption_type`                | `chr`      | `VARCHAR(8)`       | Categorical variable describing the general sourcing path for an aquatic resource: <br> * `domestic` - The aquatic resource was produced and consumed within the same country, without being exported <br> * `foreign step 1` - The consuming country imported the aquatic resource directly from the producing country <br> * `foreign step 2` - The consuming country imported the aquatic resource from an intermediate exporter, meaning at least one re-export occurred between the producing and consuming country |
| `sciname`                         | `chr`      | `VARCHAR(33)`      | Species/species group scientific name |
| `sciname_hs6_modified`            | `chr`      | `VARCHAR(33)`      | The most resolved version of the species/species group name based on the best taxonomic resolution of the underlying HS code that it was traded under |
| `habitat`                         | `chr`      | `VARCHAR(7)`       | The aquatic environment in which the species/species group was produced: <br> * `marine` - Species originating from saltwater environments, includes brackish environments <br> * `inland` - Species originating from freshwater environments <br> * `unknown` - Habitat not determined or not recorded |
| `method`                          | `chr`      | `VARCHAR(11)`      | The production method used to obtain the species/species group: <br> * `aquaculture` - Farmed through controlled cultivation of aquatic organisms <br> * `capture` - Wild-caught through fishing activities <br> * `unknown` - Production method not recorded |
| `end_use`                         | `chr`      | `VARCHAR(24)`      | Categorical variable describing the intended final use of the traded product, determined by its HS 6-digit code: <br> * `direct human consumption` - Product is intended for human consumption (default classification for all HS 6-digit codes not otherwise specified) <br> * `fishmeal` - Product is intended for reduction into fishmeal or fish oil (hs6 code 230120) <br> * `other` - Product is not intended for direct human consumption or fishmeal production, including live fish and other non-food uses |
| `consumption_live_t`              | `num`      | `FLOAT`            | Live weight equivalent, in tonnes, of species/species group being consumed |
| `consumption_live_t_capped`       | `num`      | `FLOAT`            | Live weight equivalent, in tonnes, of species/species group being consumed (per capita thresholded at 100 kg) |
| `consumption_percap_live_kg`      | `num`      | `FLOAT`            | Live weight equivalent, in kg, of species/species group being consumed per capita |
| `consumption_percap_live_kg_capped` | `num`    | `FLOAT`            | Live weight equivalent, in kg, of species/species group being consumed per capita (per capita thresholded at 100 kg) |
 
 
 
## `reference_production`
 
Cleaned and standardized FAO production records for all countries in ARTIS.
 
| Column Name           | R Data Type | Database Data Type | Description |
|----------------------|------------|--------------------|-------------|
| `year`               | `int`      | `INTEGER`          | Year in which production took place |
| `prod_country_iso3c` | `chr`      | `VARCHAR(3)`       | ISO3c code for the producing country |
| `sciname`            | `chr`      | `VARCHAR(100)`     | Species/species group scientific name |
| `method`             | `chr`      | `VARCHAR(12)`      | The production method used to obtain the species/species group: <br> * `aquaculture` - Farmed through controlled cultivation of aquatic organisms <br> * `capture` - Wild-caught through fishing activities |
| `habitat`            | `chr`      | `VARCHAR(6)`       | The aquatic environment in which the species/species group was produced: <br> * `marine` - Species originating from saltwater environments, includes brackish environments <br> * `inland` - Species originating from freshwater environments |
| `live_weight_t`      | `num`      | `FLOAT`            | Live weight in tonnes |
 
 
 
## `reference_trade_baci` 
Cleaned and standardized BACI bilateral trade records for all countries in ARTIS.
 
| Column Name          | R Data Type | Database Data Type | Description |
|--------------------|------------|--------------------|-------------|
| `year`              | `int`      | `INTEGER`          | Year in which the trade took place |
| `hs_version`        | `chr`      | `VARCHAR(4)`       | Harmonized System (HS) classification version |
| `exporter_iso3c`    | `chr`      | `VARCHAR(3)`       | ISO3c code for the direct exporter country |
| `importer_iso3c`    | `chr`      | `VARCHAR(3)`       | ISO3c code for the direct importer country |
| `hs6`               | `chr`      | `VARCHAR(6)`       | HS 6-digit code used to identify what product is being traded. Only HS codes in section one "Live Animals; Animal Products" |
| `product_weight_t`  | `num`      | `FLOAT`            | Weight in tonnes of the traded HS code product |
 
 
 
## `reference_countries` 
Attribute data about countries that contains key identifiers and classifications for each country.
 
| Column Name      | R Data Type | Database Data Type | Description |
|----------------|------------|--------------------|-------------|
| `country_iso3c` | `chr`      | `VARCHAR(3)`       | ISO3c code for the country |
| `country_name`  | `chr`      | `VARCHAR(100)`     | Country name in English |
| `owid_region`   | `chr`      | `VARCHAR(100)`     | Country's region as defined by Our World in Data |
| `continent`     | `chr`      | `VARCHAR(100)`     | Country's continent as defined by R countrycode package |
 
 
 
## `reference_hs6_taxa_resolution`
Conversion table linking HS product codes to their best resolved taxonomic name, given HS version and product code.
 
| Column Name              | R Data Type | Database Data Type | Description |
|-------------------------|------------|--------------------|-------------|
| `hs_version`             | `chr`      | `VARCHAR(4)`       | Harmonized System (HS) classification version |
| `hs6`                    | `chr`      | `VARCHAR(6)`       | HS 6-digit code used to identify what product is being traded |
| `sciname`                | `chr`      | `VARCHAR(100)`     | Species/species group scientific name determined by production records |
| `sciname_hs6_modified`   | `chr`      | `VARCHAR(100)`     | More specific/resolved scientific name given HS version and HS product |
| `match_category`         | `chr`      | `VARCHAR(100)`     | Method by which a production taxon was linked to an HS6 code, ranging from a direct name match in the HS6 description to broad fallback assignments: <br> * `explicit_taxa_match` <br> * `NEC_by_taxa_match` <br> * `NEC_match` <br> * `aquarium_trade_match` <br> * `broad_commodity_match` <br> * `broad_taxa_match` <br> * `fmfo_match` |
| `hs6_description`        | `chr`      | `VARCHAR(255)`     | Modified text description of the product or commodity corresponding to the HS6 code for a particular HS version |
| `modification`           | `chr`      | `VARCHAR(255)`     | Text used to modify `hs6_description`, generated from the ARTIS model |
| `hs6_clade`              | `chr`      | `VARCHAR(100)`     | Broad taxonomic grouping associated with an HS6 code, used to apply the correct live weight conversion factors |
| `hs6_taxa_level`         | `chr`      | `VARCHAR(50)`      | Taxonomic classification level of the HS product code description (e.g., Kingdom, Phylum, Class, Order, Family, Genus, Species) |
| `prod_taxa_level`        | `chr`      | `VARCHAR(50)`      | Taxonomic classification level of the original production data (e.g., Kingdom, Phylum, Class, Order, Family, Genus, Species) |
| `hs6_taxa_level_numeric` | `num`      | `FLOAT`            | Numeric coding of `hs6_taxa_level` values (1 = Species through 9 = Kingdom) |
 
 
 
## `reference_hs6`  
Attribute data describing the characteristics of seafood products identified by their HS 6-digit codes.
 
| Column Name          | R Data Type | Database Data Type    | Description |
|--------------------|------------|----------------------|-------------|
| `hs_version`         | `chr`      | `VARCHAR(4)`         | Harmonized System (HS) classification version |
| `hs6`                | `chr`      | `VARCHAR(6) NOT NULL` | HS 6-digit product code. Only HS codes in section one "Live Animals; Animal Products" |
| `hs6_description`    | `chr`      | `VARCHAR(255)`       | Text description of the product or commodity corresponding to the HS6 code for a particular HS version |
| `hs6_parent`         | `chr`      | `VARCHAR(6)`         | HS6 code of the immediate parent product category in the HS hierarchy |
| `hs6_presentation`   | `chr`      | `VARCHAR(25)`        | The physical form or anatomical part of the product: <br> * `whole` - Complete, intact animal or product with no anatomical separation <br> * `fillet` - Flesh cut from the sides of the animal, typically boneless <br> * `other meat` - Flesh-based portions that do not qualify as fillets <br> * `livers and roes` - Specific internal organs or reproductive products traded separately <br> * `other body parts` - Non-flesh edible anatomical components not classified elsewhere, including shark fins, fish heads, tails, and maws <br> * `flours, meals, pellets` - Highly processed solid forms, typically ground or compressed <br> * `fats and oils` - Lipid extracts rendered or pressed from aquatic animals <br> * `non-fish, non-fmp form` - Whole or portioned crustaceans, molluscs, and other aquatic invertebrates that are not fish and not fishmeal or feed products |
| `hs6_state`          | `chr`      | `VARCHAR(20)`        | The preservation or processing condition of the product: <br> * `live` - Animal is alive at the time of trade <br> * `fresh` - Minimally processed and not frozen or preserved; typically fresh or chilled with a short shelf life <br> * `frozen` - Preserved by freezing, whether or not previously cooked <br> * `preserved` - Treated by non-freezing preservation methods including drying, salting, brining, or smoking <br> * `reduced` - Processed into extracted fats, oils, or their fractions, whether or not refined, but not chemically modified <br> * `not for humans` - Product is derived from aquatic animals but is unfit or not intended for human consumption |
| `hs_version_numeric` | `chr`      | `VARCHAR(10)`        | Numeric coding of `hs_version` values |
 
 
 
## `reference_sciname`
Taxonomic and ecological attribute data for all species and species groups present in ARTIS.
 
| Column Name      | R Data Type | Database Data Type | Description |
|----------------|------------|--------------------|-------------|
| `sciname`        | `chr`      | `VARCHAR(100)`     | Species/species group scientific name |
| `common_name`    | `chr`      | `VARCHAR(100)`     | Species/species group common name |
| `genus`          | `chr`      | `VARCHAR(100)`     | Genus name associated with the `sciname` value |
| `subfamily`      | `chr`      | `VARCHAR(100)`     | Subfamily name associated with the `sciname` value |
| `family`         | `chr`      | `VARCHAR(100)`     | Family name associated with the `sciname` value |
| `order`          | `chr`      | `VARCHAR(100)`     | Order name associated with the `sciname` value |
| `class`          | `chr`      | `VARCHAR(100)`     | Class name associated with the `sciname` value |
| `superclass`     | `chr`      | `VARCHAR(100)`     | Superclass name associated with the `sciname` value |
| `phylum`         | `chr`      | `VARCHAR(100)`     | Phylum name associated with the `sciname` value |
| `kingdom`        | `chr`      | `VARCHAR(100)`     | Kingdom name associated with the `sciname` value |
| `aquarium`       | `chr`      | `VARCHAR(50)`      | Indicates the degree to which the taxa is traded or kept in the aquarium industry: <br> * `commercial` - Regularly traded as an aquarium species in the commercial ornamental fish market <br> * `highly commercial` - Widely and frequently traded as an aquarium species, representing a major segment of the ornamental fish trade <br> * `public aquariums` - Kept in public aquariums but not commonly traded in the private aquarium market <br> * `potential` - Not currently traded as an aquarium species but considered to have potential for aquarium use <br> * `never/rarely` - Not known to be traded or kept in aquariums |
| `fresh01`        | `num`      | `FLOAT`            | Binary indicator of whether the taxa is known to inhabit freshwater environments |
| `brack01`        | `num`      | `FLOAT`            | Binary indicator of whether the taxa is known to inhabit brackish environments |
| `saltwater01`    | `num`      | `FLOAT`            | Binary indicator of whether the taxa is known to inhabit saltwater environments |
| `isscaap_group`  | `chr`      | `VARCHAR(100)`     | ISSCAAP (International Standard Statistical Classification of Aquatic Animals and Plants) group to which the taxa belongs |
 
