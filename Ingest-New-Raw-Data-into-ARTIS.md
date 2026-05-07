## Purpose

This workflow outlines the broad steps required to set up and run a new set of raw data inputs through the ARTIS model. These steps are not coded out and need to be done manually, however progress can be recorded in a GitHub issue with a markdown syntax checklist below. 

## Who this workflow is for
- Creator and owner: Jessica Gephart
- ARTIS maintainer & data scientist

## Workflow

### -- GitHub issue checklist ----------------

```
- [ ] Ensure `artis-model@develop` branch is up-to-date with `artis-model@main`
- [ ] Run `devtools::check()` to run software checks - ensure no FAILS
- [ ] Create new feature branch from `artis-model@develop`
- [ ] Download new FAO Global Production data into `model_inputs_raw_<prod_type>_<x.x>/`
- [ ] Download new BACI (HS96 - HS<newest_version>)

```

### -- Create new branch from `artis-model@develop` ----------------

Make sure the long-lived develop `artis-model@develop` branch is up-to-date with the latest version of `artis-model@main`. See `CONTRIBUTING.md` or `README.md` file for specifics on the git workflow that ARTIS uses for development. 

```git
git fetch origin
git branch
git checkout develop
git pull
git checkout -b develop-ingest-3.0
git push #follow instructions to set upstream reference on Github
```

### -- Download New Batch of Raw Data ----------------

- Create new raw data directory with semantic version of ARTIS (*e.g.*`model_inputs_raw_1.1.0/`). This will be used for both "FAO" and "SAU model runs.
- Download all required raw data from sources listed in the [Data Sources ARTIS Wiki Page](https://github.com/Seafood-Globalization-Lab/artis-model/wiki/Data-Sources). Links to download pages are included in each record.

> [!Note]
> Fishbase and Sealife base data is automatically downloaded by the `collect_fb_sld_data()` function in `01-clean-input-data.R` if the `need_new_fb_slb` variable is set to `TRUE`. This 

- Required Raw Data Files:

```zsh
model_inputs_raw/
├── fishbase_sealifebase_<yyyymmdd>/
├── GlobalProduction_<yyyy>.<version>/
├── Population_E_All_Data/
├── SAU_Production_Data.csv
├── sau_species.csv
├── SAUProductionSpecies.csv
├── TaxonFunctionalCommercial_Clean.csv
├── owid_regions.csv
├── All_HS_Codes.csv
├── EUMOFA_compiled.csv
└── seafood_conversion_factors.csv 
```

> [!Warning]
> Several model input files (as of 10-2025) do not have full provenance incorporated into the model. These include:
> - `TaxonFunctionalCommercial_Clean.csv`
> - `All_HS_Codes.csv`
> - `EUMOFA_compiled.csv`
> - `seafood_conversion_factors.csv`
> Please copy and paste the current versions into the new `model_inputs_raw_<version>/` directory until they are fully documented. Check 
> `artis-model` issues. These files are actually complied data and either/or the script to create or direct original file is unconfirmed at > the moment. 

### -- Run `artis-model/00-raw-data-assessment.qmd` ----------------

- Set data directory paths for both new and old raw data
- Set values for ARTIS model and production data versions
- Render the quarto document to generate a report of key differences between raw data sources. This report is intended to alert developers to changes that may require manual fixing within the ARTIS model codebase in order to run the model with the new data. 


### -- `R/classify_prod_dat.R` ----------------

- Change the `filename` argument in `classify_prod_dat()`. FAO - e.g. `filename = "GlobalProduction_2025.1.0.zip"`
- If new SAU change `classify_prod_dat()` filename arguement to reflect new data file name. 
- Update directory values and versions in `01-clean-input-data.R` 

Instructions in `R/classify_prod_dat.R` that need clarification: 

```
      # THESE APPLY SPECIFICALLY TO FAO prod_ts
      # First do some cleaning of SciNames.
      # List of fixes comes from finding SciNames that do not match to either 
      # the fishbase classification database or fishbase synonyms function in 
      # downstream code
      ## Change names that list multiple taxa (hybrid crosses - e.g., 
      # "morone chrysops x m. saxatilis" or "auxis thazard, a. rochei") to their 
      # common genus, or other lowest-level common classification
```

### -- Ingest New BACI Data ----------------

- Ensure `baci_version` and `tradedatadir` parameters in `00-local-machine-setup.R` point to where raw BACI data download lives. 
- Run `BACI filter and standardize` section within `00-local-machine-setup.R` to filter, clean, and standardize BACI. 
- Check old BACI data column names against new BACI data names. Error will be thrown if a column name occurred. Need to manually update column name in `.R/load_baci.R` function. Likely in the `df` pipe code chunk. 

### -- Ingest New FAO Population ----------------

- check for new territories/countries 
- check for name changes in territories/countries as these may require modifications to the standardize countries code.
- Check for NAs 

### -- Checks for clean data (Need to write script) ----------------
- script to assess new and old clean prod and hs match files







