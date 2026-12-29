# Getting started

fastreg aims to make working with Danish registers simpler and faster by
providing functionality to convert the SAS register files (`.sas7bdat`)
into [Parquet](https://parquet.apache.org/) and read the resulting
Parquet files. A *register* in this context refers to a collection of
related data files that belong to the same dataset, typically with
yearly snapshots (e.g., `bef2020.sas7bdat` and `bef2021.sas7bdat`).

> **Note**
>
> We use package prefixes (`fastreg::`) throughout the documentation
> rather than [`library()`](https://rdrr.io/r/base/library.html) calls
> to make the package origin of each function explicit and avoid naming
> conflicts.

For why fastreg uses Parquet and partitions by year, see [Background on
the Parquet
output](https://dp-next.github.io/fastreg/articles/background.md).

## Configuring paths

Many of fastreg’s functions depend on the locations of the original SAS
files and the eventual Parquet files, including the conversion, writing,
and reading functions. You can configure these paths via two options:
`fastreg.project_rawdata_dir` and `fastreg.project_workdata_dir`. You
can set these [`options()`](https://rdrr.io/r/base/options.html) at the
top of your R script or Quarto document, in your R Project’s
`.Rprofile`, or in your user-level `.Rprofile`. To add to the file, at
the top of an R script, write (using a temporary directory here for
these examples):

``` r

options(
  # With a fake project ID and the temporary directory.
  # Uses `E` rather than `E:` because Windows has issues with a colon in the
  # path when using a temporary location.
  fastreg.project_rawdata_dir = fs::path_temp("E/rawdata/701020/"),
  fastreg.project_workdata_dir = fs::path_temp("E/workdata/701020/parquet-registers/")
)
```

If you want to set those exact same options in the R Project’s
`.Rprofile`, run the following line in your Console to open up the
`.Rprofile` file for the project:

    Console

``` r

usethis::edit_r_profile("project")
```

You can then add the same
[`options()`](https://rdrr.io/r/base/options.html) as shown in the R
script example above to that file and save it. The next time you open
the project, those options will be set.

If you want to set these options for all of your R projects and
sessions, you can add them globally in your user-level `.Rprofile`. To
open the `.Rprofile`, run:

    Console

``` r

usethis::edit_r_profile("user")
```

## Setup

For the examples below, we’ve simulated SAS register data for two
registers, `bef` and `lmdb`:

``` r

rawdata_dir <- getOption("fastreg.project_rawdata_dir")
workdata_dir <- getOption("fastreg.project_workdata_dir")

registers_tbl <- fastreg::simulate_registers_with_paths(
  c("bef", "lmdb"),
  c("", "1999", "1999_1", "2020", "2021"),
  n = 1000,
  output_dir = rawdata_dir
)

sas_paths <- registers_tbl |>
  purrr::pwalk(fastreg::write_to_sas) |>
  dplyr::pull(output_path)
```

    #> E
    #> └── rawdata
    #>     └── 701020
    #>         ├── bef.sas7bdat
    #>         ├── bef1999.sas7bdat
    #>         ├── bef1999_1.sas7bdat
    #>         ├── bef2020.sas7bdat
    #>         ├── bef2021.sas7bdat
    #>         ├── lmdb.sas7bdat
    #>         ├── lmdb1999.sas7bdat
    #>         ├── lmdb1999_1.sas7bdat
    #>         ├── lmdb2020.sas7bdat
    #>         └── lmdb2021.sas7bdat

## Converting a single file

Converting one file from SAS to Parquet in fastreg isn’t a simple change
of file extension. The output is partitioned by year, and both the
register name and the year are taken from the file name (e.g.,
`bef2020.sas7bdat` -\> `bef/year=2020/`). Check that your files follow
the [expected
naming](https://dp-next.github.io/fastreg/articles/background.html#sec-file-names)
before converting them.

Use the
[`convert()`](https://dp-next.github.io/fastreg/reference/convert.md)
function to convert a single SAS file to a year-partitioned Parquet
format:

``` r

fastreg::convert(
  path = sas_paths[2],
  output_dir = workdata_dir
)
#> ✔ Converted 'bef1999.sas7bdat'
#> # A tibble: 1 × 5
#>   register_name input_path                        output_path row_count schema  
#>   <chr>         <fs::path>                        <fs::path>      <int> <list>  
#> 1 bef           …/rawdata/701020/bef1999.sas7bdat …b0.parquet      1000 <tibble>
```

[`convert()`](https://dp-next.github.io/fastreg/reference/convert.md)
reads files in chunks (to be able to handle larger-than-memory data)
with a default of reading 10 million rows, extracts 4-digit years from
filenames for partitioning, and lowercases column names. See
[`?convert`](https://dp-next.github.io/fastreg/reference/convert.md) for
more details.

> **Note**
>
> When a SAS file contains more rows than the `chunk_size`, multiple
> Parquet files will be created from it. This doesn’t affect how the
> data is loaded with
> [`read_register()`](https://dp-next.github.io/fastreg/reference/read_register.md)
> (see [Reading a Parquet register](#reading-a-parquet-register) below),
> you may see multiple Parquet files per source SAS file.

> **Warning**
>
> If you’re handling very large SAS files, please refer to the [When SAS
> files become too big](#sec-large-sas-files) section below.

Even though this only converts a single file, the output is partitioned
by the year extracted from the file name as seen below (in the
`parquet-registers` directory):

    #> E
    #> ├── rawdata
    #> │   └── 701020
    #> │       ├── bef.sas7bdat
    #> │       ├── bef1999.sas7bdat
    #> │       ├── bef1999_1.sas7bdat
    #> │       ├── bef2020.sas7bdat
    #> │       ├── bef2021.sas7bdat
    #> │       ├── lmdb.sas7bdat
    #> │       ├── lmdb1999.sas7bdat
    #> │       ├── lmdb1999_1.sas7bdat
    #> │       ├── lmdb2020.sas7bdat
    #> │       └── lmdb2021.sas7bdat
    #> └── workdata
    #>     └── 701020
    #>         └── parquet-registers
    #>             └── bef
    #>                 └── year=1999
    #>                     └── part-e28a298f-08ff-4c78-bc04-e95a10245fb0.parquet

## Converting multiple registers in parallel

For many or large files, fastreg provides a
[targets](https://docs.ropensci.org/targets/) pipeline template that
parallelises conversion across CPU cores. By default it uses 10 workers,
but that can be adjusted in the pipeline in the `_targets.R` file to not
consume too many cores on a shared server.

To create the pipeline file, you can use the
[`use_template()`](https://dp-next.github.io/fastreg/reference/use_template.md)
function, which creates two files: a `_targets.R` pipeline and a
`conversion-log.qmd` Quarto document. When running the pipeline, the
conversion log is written to a PDF, named
`conversion-log-<timestamp>.pdf`, by default.

In this example, we’re outputting the template to a temporary directory.

``` r

pipeline_dir <- fs::path(workdata_dir, "conversion_pipeline")
fs::dir_create(pipeline_dir)

fastreg::use_template(path = pipeline_dir)
#> ✔ Created '/tmp/RtmpGT7QMS/E/workdata/701020/parquet-registers/conversion_pipeline/_targets.R'
#> ✔ Created '/tmp/RtmpGT7QMS/E/workdata/701020/parquet-registers/conversion_pipeline/_targets.R'
#> ℹ Edit the `config` section to set your paths.
```

Once the `_targets.R` file is created, open it and edit the `config`
section:

``` r

config <- list(
  sas_paths = fastreg::list_sas_files(rawdata_dir),
  output_dir = workdata_dir
)
```

The `sas_paths` is a vector of paths to the SAS files to convert, found
recursively via
[`list_sas_files()`](https://dp-next.github.io/fastreg/reference/list_sas_files.md).
This can span different registers. The `output_dir` is where the Parquet
files will be written.

After you’ve updated the `config` section, you can run the pipeline:

``` r

targets::tar_make()
```

The pipeline will find all SAS files from `sas_paths` and convert each
file into a Parquet file, all done in parallel.

> **Warning**
>
> If you’re handling very large SAS files, please refer to the [When SAS
> files become too big](#sec-large-sas-files) section below.

## Listing available Parquet files and datasets

To list what Parquet files or datasets are available, use the
[`list_parquet_files()`](https://dp-next.github.io/fastreg/reference/list_parquet.md)
and
[`list_parquet_datasets()`](https://dp-next.github.io/fastreg/reference/list_parquet.md)
functions. These look in the `fastreg.project_workdata_dir` and
`fastreg.project_rawdata_dir` directories (set with
[`options()`](https://rdrr.io/r/base/options.html)) for any Parquet
files following a specific pattern.

You can use them interactively in the Console (which are shown in the
temporary directory when rendered on the website):

    Console

``` r

# For individual files
fastreg::list_parquet_files()
#> /tmp/RtmpGT7QMS/E/workdata/701020/parquet-registers/bef/year=1999/part-094e9da0-cb3d-4503-929e-86e7bf98d70a.parquet
#> /tmp/RtmpGT7QMS/E/workdata/701020/parquet-registers/bef/year=1999/part-0c6244e4-c84f-4cd0-931f-aa08241aea88.parquet
#> /tmp/RtmpGT7QMS/E/workdata/701020/parquet-registers/bef/year=1999/part-e28a298f-08ff-4c78-bc04-e95a10245fb0.parquet
#> /tmp/RtmpGT7QMS/E/workdata/701020/parquet-registers/bef/year=2020/part-29ada35b-e43b-4d04-bd30-38a61ea1952f.parquet
#> /tmp/RtmpGT7QMS/E/workdata/701020/parquet-registers/bef/year=2021/part-e60cd60e-d328-4b2d-b763-8a31167c208c.parquet
#> /tmp/RtmpGT7QMS/E/workdata/701020/parquet-registers/bef/year=__HIVE_DEFAULT_PARTITION__/part-3f531395-be79-4eab-aa43-301b180bf45a.parquet
#> /tmp/RtmpGT7QMS/E/workdata/701020/parquet-registers/lmdb/year=1999/part-9adf27c9-7990-4f67-9258-bfd043239d75.parquet
#> /tmp/RtmpGT7QMS/E/workdata/701020/parquet-registers/lmdb/year=1999/part-a43b4492-d295-4e5e-8d06-dee9eeb26e89.parquet
#> /tmp/RtmpGT7QMS/E/workdata/701020/parquet-registers/lmdb/year=2020/part-bc662f8c-9789-497e-9bdf-e31f46327a6b.parquet
#> /tmp/RtmpGT7QMS/E/workdata/701020/parquet-registers/lmdb/year=2021/part-05ada7b0-8b5c-4459-8e7f-50dbe54eebad.parquet
#> /tmp/RtmpGT7QMS/E/workdata/701020/parquet-registers/lmdb/year=__HIVE_DEFAULT_PARTITION__/part-ef3df71f-4401-4e98-b6b1-6cf22140715c.parquet
# For datasets (registers with all years).
fastreg::list_parquet_datasets()
#> /tmp/RtmpGT7QMS/E/workdata/701020/parquet-registers/bef
#> /tmp/RtmpGT7QMS/E/workdata/701020/parquet-registers/lmdb
```

## Reading a Parquet register

The final function reads the converted Parquet register data into R,
returning a [DuckDB](https://duckdb.org/) table. Using a DuckDB table is
a powerful way to query and process large data without loading it all
into memory.

A quick way of reading a register is with the
[`read_register()`](https://dp-next.github.io/fastreg/reference/read_register.md)
function. This function looks for a given name of a register in either
the `fastreg.project_workdata_dir` or `fastreg.project_rawdata_dir`
directories (set with
[`options()`](https://rdrr.io/r/base/options.html)) and reads it as a
DuckDB table. You can also use the more specific
[`read_parquet_dataset()`](https://dp-next.github.io/fastreg/reference/read_parquet.md)
or
[`read_parquet_file()`](https://dp-next.github.io/fastreg/reference/read_parquet.md)
functions to read from a specific directory or file path.

``` r

bef <- fastreg::read_register("bef")
#> duckdb keeps downloaded extensions and secrets in a temporary directory:
#> ℹ /tmp/RtmpGT7QMS/duckdb
#> This is removed when the R session ends.
#> • Extensions are re-downloaded each session.
#> • Secrets are lost.
#> ℹ Run duckdb(shared_home = TRUE) (or create ~/.duckdb) to keep them (suitable for most users).
#> ℹ Run duckdb(shared_home = FALSE) to accept the temporary directory (and silence this message).
#> ℹ See ?duckdb_storage for details and alternatives.
bef
#> # A duckplyr data frame: 5 variables
#>     koen pnr          foed_dato  source_file                                year
#>    <dbl> <chr>        <date>     <chr>                                     <dbl>
#>  1     1 108684730664 1932-01-12 /tmp/RtmpGT7QMS/E/rawdata/701020/bef1999…  1999
#>  2     2 982144017357 2007-07-16 /tmp/RtmpGT7QMS/E/rawdata/701020/bef1999…  1999
#>  3     1 672580814975 1980-08-05 /tmp/RtmpGT7QMS/E/rawdata/701020/bef1999…  1999
#>  4     2 439008110445 2009-06-28 /tmp/RtmpGT7QMS/E/rawdata/701020/bef1999…  1999
#>  5     1 489714666740 2017-02-25 /tmp/RtmpGT7QMS/E/rawdata/701020/bef1999…  1999
#>  6     1 155331797020 1973-03-30 /tmp/RtmpGT7QMS/E/rawdata/701020/bef1999…  1999
#>  7     1 777951655096 1934-10-22 /tmp/RtmpGT7QMS/E/rawdata/701020/bef1999…  1999
#>  8     1 167007504860 2001-03-18 /tmp/RtmpGT7QMS/E/rawdata/701020/bef1999…  1999
#>  9     2 132473802596 1953-09-01 /tmp/RtmpGT7QMS/E/rawdata/701020/bef1999…  1999
#> 10     1 876820784981 1931-08-17 /tmp/RtmpGT7QMS/E/rawdata/701020/bef1999…  1999
#> # ℹ more rows
```

Or directly with
[`read_parquet_dataset()`](https://dp-next.github.io/fastreg/reference/read_parquet.md)
or
[`read_parquet_file()`](https://dp-next.github.io/fastreg/reference/read_parquet.md):

``` r

fastreg::list_parquet_datasets()[1] |>
  fastreg::read_parquet_dataset()
#> # A duckplyr data frame: 5 variables
#>     koen pnr          foed_dato  source_file                                year
#>    <dbl> <chr>        <date>     <chr>                                     <dbl>
#>  1     1 108684730664 1932-01-12 /tmp/RtmpGT7QMS/E/rawdata/701020/bef1999…  1999
#>  2     2 982144017357 2007-07-16 /tmp/RtmpGT7QMS/E/rawdata/701020/bef1999…  1999
#>  3     1 672580814975 1980-08-05 /tmp/RtmpGT7QMS/E/rawdata/701020/bef1999…  1999
#>  4     2 439008110445 2009-06-28 /tmp/RtmpGT7QMS/E/rawdata/701020/bef1999…  1999
#>  5     1 489714666740 2017-02-25 /tmp/RtmpGT7QMS/E/rawdata/701020/bef1999…  1999
#>  6     1 155331797020 1973-03-30 /tmp/RtmpGT7QMS/E/rawdata/701020/bef1999…  1999
#>  7     1 777951655096 1934-10-22 /tmp/RtmpGT7QMS/E/rawdata/701020/bef1999…  1999
#>  8     1 167007504860 2001-03-18 /tmp/RtmpGT7QMS/E/rawdata/701020/bef1999…  1999
#>  9     2 132473802596 1953-09-01 /tmp/RtmpGT7QMS/E/rawdata/701020/bef1999…  1999
#> 10     1 876820784981 1931-08-17 /tmp/RtmpGT7QMS/E/rawdata/701020/bef1999…  1999
#> # ℹ more rows

# Or a single file
fastreg::list_parquet_files()[1] |>
  fastreg::read_parquet_file()
#> # A duckplyr data frame: 5 variables
#>     koen pnr          foed_dato  source_file                                year
#>    <dbl> <chr>        <date>     <chr>                                     <dbl>
#>  1     1 108684730664 1932-01-12 /tmp/RtmpGT7QMS/E/rawdata/701020/bef1999…  1999
#>  2     2 982144017357 2007-07-16 /tmp/RtmpGT7QMS/E/rawdata/701020/bef1999…  1999
#>  3     1 672580814975 1980-08-05 /tmp/RtmpGT7QMS/E/rawdata/701020/bef1999…  1999
#>  4     2 439008110445 2009-06-28 /tmp/RtmpGT7QMS/E/rawdata/701020/bef1999…  1999
#>  5     1 489714666740 2017-02-25 /tmp/RtmpGT7QMS/E/rawdata/701020/bef1999…  1999
#>  6     1 155331797020 1973-03-30 /tmp/RtmpGT7QMS/E/rawdata/701020/bef1999…  1999
#>  7     1 777951655096 1934-10-22 /tmp/RtmpGT7QMS/E/rawdata/701020/bef1999…  1999
#>  8     1 167007504860 2001-03-18 /tmp/RtmpGT7QMS/E/rawdata/701020/bef1999…  1999
#>  9     2 132473802596 1953-09-01 /tmp/RtmpGT7QMS/E/rawdata/701020/bef1999…  1999
#> 10     1 876820784981 1931-08-17 /tmp/RtmpGT7QMS/E/rawdata/701020/bef1999…  1999
#> # ℹ more rows
```

The resulting DuckDB table can be filtered and transformed with `dplyr`.
For example, you can filter the data:

``` r

bef |>
  dplyr::filter(koen == 2) |>
  dplyr::compute()
#> # A duckplyr data frame: 5 variables
#>     koen pnr          foed_dato  source_file                                year
#>    <dbl> <chr>        <date>     <chr>                                     <dbl>
#>  1     2 982144017357 2007-07-16 /tmp/RtmpGT7QMS/E/rawdata/701020/bef1999…  1999
#>  2     2 439008110445 2009-06-28 /tmp/RtmpGT7QMS/E/rawdata/701020/bef1999…  1999
#>  3     2 132473802596 1953-09-01 /tmp/RtmpGT7QMS/E/rawdata/701020/bef1999…  1999
#>  4     2 702393367207 1960-06-05 /tmp/RtmpGT7QMS/E/rawdata/701020/bef1999…  1999
#>  5     2 398008617406 2006-11-18 /tmp/RtmpGT7QMS/E/rawdata/701020/bef1999…  1999
#>  6     2 829139228682 1976-04-20 /tmp/RtmpGT7QMS/E/rawdata/701020/bef1999…  1999
#>  7     2 726574711240 1914-05-21 /tmp/RtmpGT7QMS/E/rawdata/701020/bef1999…  1999
#>  8     2 951923478371 1909-09-10 /tmp/RtmpGT7QMS/E/rawdata/701020/bef1999…  1999
#>  9     2 461910296075 1933-07-18 /tmp/RtmpGT7QMS/E/rawdata/701020/bef1999…  1999
#> 10     2 618760652262 1940-10-23 /tmp/RtmpGT7QMS/E/rawdata/701020/bef1999…  1999
#> # ℹ more rows
```

After the query, we execute it with
[`dplyr::compute()`](https://dplyr.tidyverse.org/reference/compute.html).
This saves the result as a temporary table inside DuckDB, without
loading it into R memory.

Notice the `??` in the first line of the output. This shows us that the
total number of matching rows is not yet known because the data isn’t
loaded into memory.

> **Note**
>
> If you need to load the data into memory in R, you can use
> [`dplyr::collect()`](https://dplyr.tidyverse.org/reference/compute.html).
> However, for large registers this can take a long time, so only do
> this when it’s absolutely necessary and make sure to filter the data
> before collecting.

## When SAS files become too big (\> 2,147,483,647 rows)

When developing this package, we encountered an issue on Windows where
[`haven::read_sas()`](https://haven.tidyverse.org/reference/read_sas.html)
fails when the `skip` parameter is set to more than 2,147,483,647 (the
32-bit integer limit, 2^31 − 1). Instead of reading the expected rows,
the function reads the first part of the SAS file again.

fastreg currently handles this by stopping the conversion after
2,147,483,647 rows and returning a warning. This means that **fastreg
does not convert the rest of the data in that file**.

You can get around this by handling the original SAS file in two ways:

1.  Split the large SAS file into two. Name them something like
    `<register_name>01.sas7bdat`,`<register_name>02.sas7bdat`, etc. If
    you use the `_targets.R` pipeline, add the paths of these files in
    the `sas_paths` (see section on converting multiple registers in
    parallel above).

2.  Convert the large SAS file to another format, e.g., `.csv`, and
    convert it separately, as shown in the code block below. You can
    either keep this as a separate script or add it to your targets
    pipeline.

``` r

large_csv_path <- fs::path("path/to/large_register2020.csv")
output_dir <- fs::path("path/to/output/dir")

arrow::open_dataset(large_csv_path, format = "csv") |>
  dplyr::rename_with(tolower) |>
  arrow::write_dataset(
    path = fs::path(output_dir, "large_register", "year=2020"),
    format = "parquet"
  )
```

To follow the default Parquet partitioning name, use
`"year=__HIVE_DEFAULT_PARTITION__"` if the file doesn’t contain a year
in the name.
