An example collection of `cli` package warnings used in the `ARTIS` model software package. Intended to be used as a formatting guide and reference for future `ARTIS` development. 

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



## Errors