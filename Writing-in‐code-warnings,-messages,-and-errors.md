A collection of `cli` package warnings used in the `ARTIS` model software package. Intended to be used as a formatting guide and reference for future `ARTIS` development. 

Check out the [`cli` package documentation and articles](https://cli.r-lib.org/index.html) for specifics 

## General Structure

Needs work here

1. Header by level of severity
2. information
3. follow up instructions

## Warnings and Messages

### `resolve_synonyms.R`

```R
  # Emit a single warning if any assumption violations are present
  n_violations <- sum(out$status %in% c("assumption_violation"))

  if (n_violations > 0) {
    cli::cli_h2("Synonym assumption violation in {.fn resolve_synonyms}")
    cli::cli_alert_warning("{n_violations} violation{?s} detected in the {.fn resolve_synonyms} taxa vector supplied to {.field sciname} argument.")
    cli::cli_alert_info("Filter the returned dataframe column {.var synonym_resolution$status} by {.val assumption_violation} to inspect.")
    cli::cli_alert_info("Apply a manual correction in {.fn clean_fb_slb_synonyms} and rerun {.fn collect_fb_slb_data}.")
  }
```

### `clean_fb_slb_synonyms.R`

```R
  if(nrow(syn_code_counts)){
    cli::cli_h2("Possible taxa synonym assumption violation - Check 2 {the_server}")
    cli::cli_alert_warning("Each unique {.field synonym} name needs to map to a single {.field syn_code} and {.field spec_code}.")
    cli::cli_alert_info("{.val {length(unique(syn_code_counts$synonym))}} synonym {?name/names} matched to more than one {.field accepted_name}, 
      making the synonym string ambiguous in downstream prod taxa matching in {.fn query_synonyms} called in {.fn match_prod_taxa_to_fbslb}.")
    cli::cli_alert_info("{.strong Developer Notes}:") 
    cli::cli_ul(c(
      "Assumption violations documented internally in {.field syn_code_counts} data frame in {.fn clean_fb_slb_synonyms}.",
      "Manual corrections are made in in {.emph Apply manual corrections} section of {.fn clean_fb_slb_synonyms}.",
      "Manual corrections may not be required if they are not used in the prod taxa matching process."
    ))
  }
```

### `build_corr_tbl_prod_sciname.R`

```R
  if(nrow(n_raw)) {
    cli::cli_h2("Malformed manual corrections table - Check 1")
    cli::cli_alert_info("{.fn build_corr_tbl_prod_sciname} table needs one row per unique {.field sciname_raw}")
    cli::cli_alert_warning("Multiple rows detected for: {n_raw$sciname_raw}")
  }
```


## Errors

### `query_synonyms.R`

```R
if (nrow(result) > 1){
    cli::cli_h2("ARTIS Assumption Violated")
    cli::cli_abort(c(
      "Each {.field sciname} is expected to have a single taxonomic lineage",
      "x" = "{.field sciname} {.val {the_sciname}} matched to a {.field {deparse(substitute(synonym_df))}} dataframe {.field synonym} value associated with more than one taxonomic lineage (i.e. more than one row)",
      "i" = "Requires developer to make a choice and add a manual data correction to {.fn clean_fb_slb_synonyms} and rerunning {.fn collect_fb_slb_data}"
    ),
    call = match.call())
  }
```