# Background on the Parquet output

This page describes the background for why fastreg converts registers to
Parquet, why the output is partitioned by year, and how the names of the
SAS files determine where the output is saved.

## Why Parquet?

[Parquet](https://parquet.apache.org/) is a columnar storage file format
optimised for analytical workloads. Compared to
[SAS](https://fileinfo.com/extension/sas7bdat) files (and row-based
formats like CSV), Parquet offers:

- **Smaller file size**: Efficient compression significantly reduces
  disk space, especially for large datasets.
- **Faster queries**: The columnar layout speeds up analytical queries
  that only need a subset of columns.
- **Broader tool support**: Parquet is supported across data processing
  frameworks in [R](https://www.r-project.org/),
  [Python](https://www.python.org/), and beyond, making it easy to
  integrate into modern workflows.

## Why Hive partitioning?

fastreg converts SAS registers using Parquet’s Hive partitioning to
organise the output by year. This means that the output Parquet file is
written to a subdirectory named after the year extracted from the file
name (e.g., `bef2020.sas7bdat` -\> `bef/year=2020/part-<id>.parquet`).

Some advantages of this are:

- **Faster querying by year**: When you filter on `year`, only the
  directory for those years are read and the rest are skipped
- **All years of a register can be read as a single table**: SAS
  registers with separate files per year have to be read one file at a
  time and then combined. With the Hive partitioning, all years are read
  together, and `year` is added as a column from the directory names.

However, partitioning by year depends on the file name: If a file
doesn’t have a year in its name, it’s put in the default partition,
`year=__HIVE_DEFAULT_PARTITION__`.

## How file names determine the output

Both the register name and the year are extracted from the SAS file
name. For the register name, everything except letters and underscores
is removed, then any trailing underscores are removed, and the rest is
converted to lowercase. For example, files named `bef1999.sas7bdat`,
`bef_1999.sas7bdat`, and `bef1999_1.sas7bdat` would all become part of
the `bef` register in the `bef/year=1999/` directory.

> **Warning**
>
> Letters after the year are kept as part of the register name to keep
> e.g., the `adm` in `lpr_adm`. As a result, a file named
> `bef_1999_v2.sas7bdat` becomes a separate register called `bef__v`.
> Rename such files before converting them if they belong to the same
> register.
