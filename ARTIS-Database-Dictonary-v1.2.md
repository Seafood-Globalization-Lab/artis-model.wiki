The ARTIS model outputs a series of tables that make up the ARTIS database. These tables are described below with column names and descriptions.
 
**Database-wide Definitions:**
- *ISO3c* - The [ISO 3166 standard](https://en.wikipedia.org/wiki/ISO_3166) is maintained by the International Organization for Standardization ([ISO](https://en.wikipedia.org/wiki/International_Organization_for_Standardization)). The [ISO 3166-1 alpha-3](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-3) is the three letter version of this standard which is more easily for humans to associate with country names.
- *HS* - Harmonized System (HS) classification version. Also referred to as the Harmonized Commodity Description and Coding System maintained by the [World Customs Organization](https://en.wikipedia.org/wiki/World_Customs_Organization) (WCO) for standardized international identification of traded products and goods.
- *BACI* - Dataset produced by CEPII (French center for researching the world economy). "Yearly data on bilateral trade flows at the product level" derived from UN Comtrade data.
- *FAO* - The Food and Agriculture Organization of the United Nations.
## `trade`
A core ARTIS output table. Each row represents an estimated bilateral seafood trade flow between an exporting and importing country for a given year, hs6 commodity code, and taxa. All weights are reported in live weight equivalents (tonnes).
 
| Column Name             | R Data Type | Database Data Type | Description / Values |
|------------------------|-------------|--------------------|----------------------|
| `year`                  | `int`       | `INT`              | Year in which the trade took place |
| `hs_version`            | `chr`       | `VARCHAR(4)`       | Harmonized System (HS) classification version. Also referred to as the Harmonized Commodity Description and Coding System maintained by the World Customs Organization (WCO) for standardized international identification of traded products and goods. |
| `prod_country_iso3c`    | `chr`       | `VARCHAR(7)`       | The country that produced the specific product (i.e., fishing nation or aquaculture producer) specified by ISO 3166-1 alpha-3 code (iso3c). |
| `exporter_iso3c`        | `chr`       | `VARCHAR(3)`       | The direct exporter country specified by ISO 3166-1 alpha-3 code (iso3c). |
| `importer_iso3c`        | `chr`       | `VARCHAR(3)`       | The direct importer country specified by ISO 3166-1 alpha-3 code (iso3c). |
| `export_type`           | `chr`       | `VARCHAR(100)`     | Identifies the origin of the exported product, distinguishing whether it was produced domestically or re-exported after being imported from another country: <br> * `domestic` - The product was produced and exported from the same country (domestic export) <br> * `foreign` - The product was imported from one country and subsequently re-exported to another country, or back to the original exporting country (re-export) <br> * `error` - An export that cannot be explained by domestic or foreign export records nor production records |
| `hs6`                   | `chr`       | `VARCHAR(6)`       | The six digit Harmonized System (HS) code classifying traded products. Only HS codes in section one "Live Animals; Animal Products". The first two digits of the code are the chapter; the second two digits are the position of the heading within the chapter; the last two digits are the subheading in the heading. |
| `sciname`               | `chr`       | `VARCHAR(100)`     | Species/species group scientific name |
| `habitat`               | `chr`       | `VARCHAR(100)`     | The aquatic environment in which the species/species group was produced: <br> * `marine` - Species originating from saltwater environments - includes brackish environments (e.g., oceans and seas) <br> * `inland` - Species originating from freshwater environments (e.g., rivers, lakes, and ponds) <br> * `unknown` - Habitat not determined |
| `method`                | `chr`       | `VARCHAR(100)`     | The production method used to obtain the species/species group: <br> * `aquaculture` - Farmed through controlled cultivation of aquatic organisms <br> * `capture` - Wild-caught through fishing activities <br> * `unknown` - Production method not determined |
| `product_weight_t`      | `num`       | `FLOAT`            | The weight of the traded product in its reported form, in tonnes |
| `live_weight_t`         | `num`       | `FLOAT`            | Live weight in tonnes |
 
 
 
## `consumption`
Core ARTIS output table derived from the ARTIS trade table. Each row represents the estimated quantity of a seafood taxon consumed within a country for a given year, HS version, habitat, production method, and end use, reported in live weight equivalent tonnes. The table tracks the estimated consumption flow by retaining both the producing country, the last exporting country, and the consuming country, allowing domestic and foreign sourcing to be distinguished. Note that end use is based on the HS code the species enters in the ARTIS trade disaggregation. Therefore, there is high uncertainty in the end use for domestic consumption, particularly for countries that produce fishmeal but do not export large quantities of fishmeal. Further, excess domestic consumption is estimated in cases where production is recorded but associated trade is not, as can occur when countries act as a flag of convenience or operate a joint venture.
 
| Column Name                         | R Data Type | Database Data Type | Description / Values |
|------------------------------------|-------------|--------------------|----------------------|
| `year`                              | `int`       | `INTEGER`          | Year in which the apparent consumption took place |
| `hs_version`                        | `chr`       | `VARCHAR(4)`       | Harmonized System (HS) classification version. Also referred to as the Harmonized Commodity Description and Coding System maintained by the World Customs Organization (WCO) for standardized international identification of traded products and goods. |
| `prod_country_iso3c`                | `chr`       | `VARCHAR(7)`       | The country that produced the specific product (i.e., fishing nation or aquaculture producer) specified by ISO 3166-1 alpha-3 code (iso3c). |
| `exporter_iso3c`                    | `chr`       | `VARCHAR(3)`       | The country that was the final exporter before it arrived at the consuming country specified by ISO 3166-1 alpha-3 code (iso3c). |
| `consumer_iso3c`                    | `chr`       | `VARCHAR(3)`       | The country consuming the species/species group specified by ISO 3166-1 alpha-3 code (iso3c). |
| `consumption_type`                  | `chr`       | `VARCHAR(8)`       | Categorical variable describing the general sourcing path for an aquatic resource: <br> * `domestic` - The aquatic resource was produced and consumed within the same country, without being exported <br> * `foreign step 1` - The consuming country imported the aquatic resource directly from the producing country <br> * `foreign step 2` - The consuming country imported the aquatic resource from an intermediate exporter, meaning at least one re-export occurred between the producing and consuming country |
| `sciname`                           | `chr`       | `VARCHAR(33)`      | Species/species group scientific name |
| `sciname_hs6_modified`              | `chr`       | `VARCHAR(33)`      | Most specific species/species group scientific name when comparing a reported scientific name from the production data to the lowest common taxonomic name of a given code. |
| `habitat`                           | `chr`       | `VARCHAR(7)`       | The aquatic environment in which the species/species group was produced: <br> * `marine` - Species originating from saltwater environments - includes brackish environments (e.g., oceans and seas) <br> * `inland` - Species originating from freshwater environments (e.g., rivers, lakes, and ponds) <br> * `unknown` - Habitat not determined |
| `method`                            | `chr`       | `VARCHAR(11)`      | The production method used to obtain the species/species group: <br> * `aquaculture` - Farmed through controlled cultivation of aquatic organisms <br> * `capture` - Wild-caught through fishing activities <br> * `unknown` - Production method not determined |
| `end_use`                           | `chr`       | `VARCHAR(24)`      | Categorical variable describing the intended final use of the traded product, determined by its HS 6-digit code: <br> * `direct human consumption` - Product is intended for human consumption (default classification for all HS 6-digit codes not otherwise specified) <br> * `fishmeal` - Product is intended for reduction into fishmeal or fish oil (hs6 code 230120) <br> * `other` - Product is not intended for direct human consumption or fishmeal production, including live fish and other non-food uses (hs6 codes 030110, 030111, 030119) |
| `consumption_live_t`                | `num`       | `FLOAT`            | Live weight equivalent, in tonnes, of species/species group being consumed |
| `consumption_live_t_capped`         | `num`       | `FLOAT`            | Live weight equivalent, in tonnes, of species/species group being consumed (per capita thresholded at 100 kg) |
| `consumption_percap_live_kg`        | `num`       | `FLOAT`            | Live weight equivalent, in kg, of species/species group being consumed per capita |
| `consumption_percap_live_kg_capped` | `num`       | `FLOAT`            | Live weight equivalent, in kg, of species/species group being consumed per capita (per capita thresholded at 100 kg) |
 
 
 
## `reference_production`
A reference table of the national aquaculture and capture fisheries production data (sourced from FAO) used as inputs to the ARTIS model. Each row represents reported production of a taxon by a country for a given year, in live weight tonnes. Used in `solve_qp()` and `reweight_X()` to constrain and reweight the trade composition estimates.
 
| Column Name           | R Data Type | Database Data Type | Description / Values |
|----------------------|-------------|--------------------|----------------------|
| `year`               | `int`        | `INTEGER`          | Year in which the production took place |
| `prod_country_iso3c` | `chr`        | `VARCHAR(3)`       | The country that produced the specific product (i.e., fishing nation or aquaculture producer) specified by ISO 3166-1 alpha-3 code (iso3c). |
| `sciname`            | `chr`        | `VARCHAR(100)`     | Species/species group scientific name |
| `method`             | `chr`        | `VARCHAR(12)`      | The production method used to obtain the species/species group: <br> * `aquaculture` - Farmed through controlled cultivation of aquatic organisms <br> * `capture` - Wild-caught through fishing activities |
| `habitat`            | `chr`        | `VARCHAR(6)`       | The aquatic environment in which the species/species group was produced: <br> * `marine` - Species originating from saltwater environments - includes brackish environments (e.g., oceans and seas) <br> * `inland` - Species originating from freshwater environments (e.g., rivers, lakes, and ponds) |
| `live_weight_t`      | `num`        | `FLOAT`            | Live weight in tonnes |
 
 
 
## `reference_trade_baci`
A reference table of the raw bilateral trade flow data sourced from the BACI database (CEPII), used as inputs to the ARTIS model. Each row represents a reported trade flow between an exporting and importing country for a given hs6 and year, in product weight tonnes. Used in `create_snet()` to construct the trade matrices solved by the optimization.
 
| Column Name          | R Data Type | Database Data Type | Description / Values |
|--------------------|-------------|--------------------|----------------------|
| `year`              | `int`        | `INTEGER`          | Year in which the trade took place |
| `hs_version`        | `chr`        | `VARCHAR(4)`       | Harmonized System (HS) classification version. Also referred to as the Harmonized Commodity Description and Coding System maintained by the World Customs Organization (WCO) for standardized international identification of traded products and goods. |
| `exporter_iso3c`    | `chr`        | `VARCHAR(3)`       | The direct exporter country specified by ISO 3166-1 alpha-3 code (iso3c). |
| `importer_iso3c`    | `chr`        | `VARCHAR(3)`       | The direct importer country specified by ISO 3166-1 alpha-3 code (iso3c). |
| `hs6`               | `chr`        | `VARCHAR(6)`       | The six digit Harmonized System (HS) code classifying traded products. Only HS codes in section one "Live Animals; Animal Products". The first two digits of the code are the chapter; the second two digits are the position of the heading within the chapter; the last two digits are the subheading in the heading. |
| `product_weight_t`  | `num`        | `FLOAT`            | Weight in tonnes of Harmonized System (HS) code product. |
 
 
 
## `reference_countries`
A reference table of all countries appearing in the ARTIS outputs. Contains country identifiers, country names, and regional classifications.
 
| Column Name      | R Data Type | Database Data Type | Description / Values |
|----------------|-------------|--------------------|----------------------|
| `country_iso3c` | `chr`       | `VARCHAR(3)`       | Country specified by ISO 3166-1 alpha-3 code (defined in ISO 3116-1 Codes for the representation of names of countries and their subdivisions) |
| `country_name`  | `chr`       | `VARCHAR(100)`     | Country name in English |
| `owid_region`   | `chr`       | `VARCHAR(100)`     | Country's region as defined by Our World in Data |
| `continent`     | `chr`       | `VARCHAR(100)`     | Country's continent as defined by R countrycode package |
 
 
 
## `reference_hs6_taxa_resolution`
A reference table recording the full many-to-many mapping between hs6 codes and production taxa across all HS versions, produced by `categorize_hs_to_taxa()`. Each row represents a single taxon–hs6 pairing and documents how that pairing was established and at what taxonomic resolution. Where a production taxon could not be matched to an hs6 at its originally reported taxonomic level, it is stepped up the taxonomic hierarchy — from species to genus, family, order, then class — until a match is found, with both the modified taxon name and the nature of that reclassification recorded.
 
| Column Name              | R Data Type | Database Data Type | Description / Values |
|-------------------------|-------------|--------------------|----------------------|
| `hs_version`             | `chr`       | `VARCHAR(4)`       | Harmonized System (HS) classification version. Also referred to as the Harmonized Commodity Description and Coding System maintained by the World Customs Organization (WCO) for standardized international identification of traded products and goods. |
| `hs6`                    | `chr`       | `VARCHAR(6)`       | The six digit Harmonized System (HS) code classifying traded products. Only HS codes in section one "Live Animals; Animal Products". The first two digits of the code are the chapter; the second two digits are the position of the heading within the chapter; the last two digits are the subheading in the heading. |
| `sciname`                | `chr`       | `VARCHAR(100)`     | Species/species group scientific name determined by production records |
| `sciname_hs6_modified`   | `chr`       | `VARCHAR(100)`     | Most specific species/species group scientific name when comparing a reported scientific name from the production data to the lowest common taxonomic name of a given code. |
| `match_category`         | `chr`       | `VARCHAR(100)`     | Describes the method by which a production taxon (SciName) was linked to an hs6 code. Each row in the hs6-to-taxa mapping represents one taxon-hs6 pair, and `match_category` records how that pairing was established: <br> * `explicit_taxa_match` - Species or higher taxonomic information related to the species is included in the code description <br> * `NEC_by_taxa_match` - The same matching logic as an NEC match, but restricted to a specified taxonomic category (e.g., Salmonidae, NEC) <br> * `NEC_match` - Species that fall within a 4-digit heading but are not included as an explicit taxa match within that heading are matched to the associated "not elsewhere considered" (NEC) code <br> * `aquarium_trade_match` - Species that have been identified as part of the global aquarium/ornamental trade <br> * `broad_commodity_match` - If no specific taxonomic information is included, then the match occurs based on the broad taxonomic groups <br> * `broad_taxa_match` - If no specific taxonomic information is included, then the match occurs based on the broad taxonomic groups <br> * `fmfo_match` - The hs6 pertains to fishmeal and fish oil products (HS heading 2301 or 1504). All taxa on the dedicated fmfo_species_list are initially assigned this category, then species flagged as primary_fishmeal == 1 are immediately upgraded to explicit_taxa_match |
| `hs6_description`        | `chr`       | `VARCHAR(255)`     | Modified text description of product or commodity corresponding to the six digit Harmonized System (HS) code for a particular HS version. |
| `modification`           | `chr`       | `VARCHAR(255)`     | Text used to modify `hs6_description`. Generated from ARTIS model. |
| `hs6_clade`              | `chr`       | `VARCHAR(100)`     | The broad taxonomic grouping associated with an hs6 code, derived from the taxa matched to it via `match_hs_to_taxa()`. Values reflect the highest-level commodity classification of the taxa linked to that hs6 — specifically one of: `"fish"`, `"crustacean"`, `"mollusc"`, `"other"`, or `"fmfo"` (fishmeal and fish oil). This column is used to apply the correct live weight conversion factors (from the `conversion_factors` table) when constructing the V1 and V2 matrices, as conversion factors differ by both clade and product form. |
| `hs6_taxa_level`         | `chr`       | `VARCHAR(50)`      | The hierarchical taxonomic classification level of the Harmonized System (HS) product code description. Taxa classification levels: "Kingdom", "Phylum", "Superclass", "Class", "Order", "Family", "Subfamily", "Genus", and "Species". |
| `prod_taxa_level`        | `chr`       | `VARCHAR(50)`      | The hierarchical taxonomic classification level of the original production data. Taxa classification levels: "Kingdom", "Phylum", "Superclass", "Class", "Order", "Family", "Subfamily", "Genus", and "Species". |
| `hs6_taxa_level_numeric` | `num`       | `FLOAT`            | The numeric coding of `hs6_taxa_level` values. The numeric code 1 corresponds with "Species", 2 with "Genus", 3 with "Subfamily", 4 with "Family", 5 with "Order", 6 with "Class", 7 with "Superclass", 8 with "Phylum", and 9 with "Kingdom". |
 
 
 
## `reference_hs6`
A reference table of all hs6 commodity codes in the Harmonized System (HS) chapter 3.
 
| Column Name          | R Data Type | Database Data Type    | Description / Values |
|--------------------|-------------|----------------------|----------------------|
| `hs_version`         | `chr`       | `VARCHAR(4)`         | Harmonized System (HS) classification version. Also referred to as the Harmonized Commodity Description and Coding System maintained by the World Customs Organization (WCO) for standardized international identification of traded products and goods. |
| `hs6`                | `chr`       | `VARCHAR(6) NOT NULL` | The six digit Harmonized System (HS) code classifying traded products. Only HS codes in section one "Live Animals; Animal Products". The first two digits of the code are the chapter; the second two digits are the position of the heading within the chapter; the last two digits are the subheading in the heading. |
| `hs6_description`    | `chr`       | `VARCHAR(255)`       | Text description of product or commodity corresponding to the six digit Harmonized System (HS) code for a particular HS version. |
| `hs6_parent`         | `chr`       | `VARCHAR(6)`         | The six digit Harmonized System (HS) code of the immediate parent product category in the Harmonized System hierarchy. Used to represent the tree structure of HS classifications, where broader product groupings contain more specific subcategories. |
| `hs6_presentation`   | `chr`       | `VARCHAR(25)`        | The physical form or anatomical part of the product (blank when `hs6` is a heading or aggregate code): <br> * `whole` - Complete, intact animal or product with no anatomical separation <br> * `fillet` - Flesh cut from the sides of the animal, typically boneless <br> * `other meat` - Flesh-based portions that do not qualify as fillets (e.g., minced fish meat and other fish meat not elsewhere classified) <br> * `livers and roes` - Specific internal organs or reproductive products (livers, roes, and milt) traded separately <br> * `other body parts` - Non-flesh edible anatomical components not classified elsewhere, including shark fins, fish heads, tails, and maws <br> * `flours, meals, pellets` - Highly processed solid forms, typically ground or compressed, fit or unfit for human consumption (e.g., fishmeal, feed pellets) <br> * `fats and oils` - Lipid extracts rendered or pressed from aquatic animals, including fish liver oils and other fish oils <br> * `non-fish, non-fmp form` - Whole or portioned crustaceans, molluscs, and other aquatic invertebrates (e.g., shrimp, crab, squid, sea cucumbers) that are not fish and not fishmeal or feed products |
| `hs6_state`          | `chr`       | `VARCHAR(20)`        | The preservation or processing condition of the product (blank when `hs6` is a heading or aggregate code): <br> * `live` - Animal is alive at the time of trade <br> * `fresh` - Minimally processed and not frozen or preserved; typically fresh or chilled with a short shelf life <br> * `frozen` - Preserved by freezing, whether or not previously cooked <br> * `preserved` - Treated by non-freezing preservation methods including drying, salting, brining, or smoking, whether or not cooked before or during the smoking process <br> * `reduced` - Processed into extracted fats, oils, or their fractions, whether or not refined, but not chemically modified <br> * `not for humans` - Product is derived from aquatic animals but is unfit or not intended for human consumption, destined for industrial or feed use |
| `hs_version_numeric` | `chr`       | `VARCHAR(10)`        | The numeric coding of `hs_version` values |
 
 
 
## `reference_sciname`
A reference table of all taxa appearing in the ARTIS outputs, one row per sciname. Taxonomic names are primarily standardized using FishBase and SeaLifeBase.
 
| Column Name      | R Data Type | Database Data Type | Description / Values |
|----------------|-------------|--------------------|----------------------|
| `sciname`        | `chr`       | `VARCHAR(100)`     | Species/species group scientific name |
| `common_name`    | `chr`       | `VARCHAR(100)`     | Species/species group common name |
| `genus`          | `chr`       | `VARCHAR(100)`     | The genus name associated with the `sciname` value |
| `subfamily`      | `chr`       | `VARCHAR(100)`     | The subfamily name associated with the `sciname` value |
| `family`         | `chr`       | `VARCHAR(100)`     | The family name associated with the `sciname` value |
| `order`          | `chr`       | `VARCHAR(100)`     | The order name associated with the `sciname` value |
| `class`          | `chr`       | `VARCHAR(100)`     | The class name associated with the `sciname` value |
| `superclass`     | `chr`       | `VARCHAR(100)`     | The superclass name associated with the `sciname` value |
| `phylum`         | `chr`       | `VARCHAR(100)`     | The phylum name associated with the `sciname` value |
| `kingdom`        | `chr`       | `VARCHAR(100)`     | The kingdom name associated with the `sciname` value |
| `aquarium`       | `chr`       | `VARCHAR(50)`      | Indicates the degree to which the sciname taxa is traded or kept in the aquarium industry (blank or NA values indicate that FishBase or SeaLifeBase has no recorded aquarium trade status for that taxon): <br> * `commercial` - Regularly traded as an aquarium species in the commercial ornamental fish market <br> * `highly commercial` - Widely and frequently traded as an aquarium species, representing a major segment of the ornamental fish trade <br> * `public aquariums` - Kept in public aquariums but not commonly traded in the private aquarium market <br> * `potential` - Not currently traded as an aquarium species but considered to have potential for aquarium use <br> * `never/rarely` - Not known to be traded or kept in aquariums |
| `fresh01`        | `num`       | `FLOAT`            | Binary indicator of whether the sciname taxa is known to inhabit freshwater environments |
| `brack01`        | `num`       | `FLOAT`            | Binary indicator of whether the sciname taxa is known to inhabit brackish environments |
| `saltwater01`    | `num`       | `FLOAT`            | Binary indicator of whether the sciname taxa is known to inhabit saltwater environments |
| `isscaap_group`  | `chr`       | `VARCHAR(100)`     | The ISSCAAP (International Standard Statistical Classification of Aquatic Animals and Plants) group to which the sciname taxa belongs. |