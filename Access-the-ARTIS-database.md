## Where is the data?

- **ARTIS v1.2 FAO** database --> [https://doi.org/10.5063/F1ZS2V05](https://doi.org/10.5063/F1ZS2V05)
- **ARTIS v1.0 FAO** database --> [https://doi.org/10.5063/F1CZ35N7](https://doi.org/10.5063/F1CZ35N7)

## What is the file format?

ARTIS outputs are stored as [Parquet files](https://parquet.apache.org/) — a columnar, compressed format that enables:
- Efficient storage and sharing of large datasets
- On-disk filtering using `arrow::open_dataset()` (predicate pushdown)
- Fast data access without loading the entire file into memory

> [!TIP]
> Read more in the [Apache Arrow R Cookbook](https://arrow.apache.org/cookbook/r/index.html) 

`parquet` is an open-source Apache Arrow file type. There is likely an software implementation for your language of choice (Javascript, Python, R etc.)  

## Example: Working with ARTIS Parquet Files in R

```r
# Load required packages
library(arrow)
library(dplyr)

# Open the Parquet dataset (does not read it into memory)
artis_ds <- open_dataset("your/dir/path/to/artis_file.parquet")

# Inspect schema and number of rows
glimpse(artis_ds)
names(artis_ds)

# Filter (this does NOT load into memory)
# This filter defines the custom ARTIS time series for each HS version
artis_filtered <- artis_ds %>%
  filter(
    (hs_version == "HS96" & year <= 2003) |
    (hs_version == "HS02" & year >= 2004 & year <= 2009) |
    (hs_version == "HS07" & year >= 2010 & year <= 2012) |
    (hs_version == "HS12" & year >= 2013 & year <= 2020) |
    (hs_version == "HS17" & year >= 2021 & year <= max(year))
  )

# Load into memory with collect()
artis_df <- artis_filtered %>%
  collect()

# Optional: Save filtered output to a new Parquet file
write_parquet(artis_df, "filtered_artis_data.parquet")

# Reload it later like this:
artis_df <- read_parquet("filtered_artis_data.parquet")
```

## Queued up 

Range request directly from KNB path-based url operating on parquet files. This would allow filtering data before downloading entire parquet dataset. 