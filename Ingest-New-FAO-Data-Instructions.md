## Rough Draft of Data Ingest Instructions

1. Download FAO Global Production to `model_inputs_raw/` folder
2. Run through `artis-data-ingest` repo to assess what files and file columns may have changed between versions - will inform new `rebuild_fao_[yyyy].R` function
3. Create new branch in `artis-model` repo - something like `develop-data-ingest-[version descriptor]` 
```git
# FIXIT: Add more here
git fetch
git branch
git checkout develop
git pull
git checkout develop-data-ingest-v3.0
```

4. Copy and create new `rebuild_fao_[yyyy].R` function
```zsh
cp path/original.txt path/copy.txt
```
5. Check the function contents are appropriate for the new data version - specifically the last code chunk where column names are renamed to match with ARTIS. FIXTIT:: Add all ARTIS columns for a menu of column options
6. `R/classify_prod_dat.R` 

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



