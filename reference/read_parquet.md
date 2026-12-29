# Read a single Parquet file or a partitioned dataset as DuckDB table

This is useful when the
[`read_register()`](https://dp-next.github.io/fastreg/reference/read_register.md)
incorrectly guesses or can't find the register.

## Usage

``` r
read_parquet_dataset(path)

read_parquet_file(path)
```

## Arguments

- path:

  Path to a directory with the Parquet files within or a path to a
  Parquet file.

## Value

A DuckDB table.

## Details

Data is never loaded into memory automatically. If you need it in memory
after filtering and selecting what you need, e.g., to use
[`nrow()`](https://rdrr.io/r/base/nrow.html), `$`, or other operations
that DuckDB doesn't support, load it with
[`dplyr::collect()`](https://dplyr.tidyverse.org/reference/compute.html).
Otherwise, these will give an error, since the data is a "stingy"
duckplyr data frame.

## Functions

- `read_parquet_dataset()`: Reads a Parquet partitioned directory.

- `read_parquet_file()`: Reads a single Parquet file.
