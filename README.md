# Crime Data Analytics Pipeline

End-to-end CSV → PySpark ETL → Parquet analytics → Docker project for Ubuntu on WSL.

## Dataset facts from the uploaded CSV

See `reports/RAW_DATA_REPORT.md` and `reports/raw_profile.json`. The input has 823 rows, 33 columns, and records for 2013. It includes 35 `ZZ TOTAL` state aggregate rows. The ETL keeps these separate from district-level rows to prevent double-counting.

## Architecture

- `data/raw/`: immutable source CSV
- `src/etl.py`: PySpark Extract, Clean, Transform, Load pipeline
- `data/processed/silver/`: cleaned district records and separate state aggregates
- `data/processed/gold/`: state summary, crime-type summary, top districts
- `reports/`: raw inspection and pipeline run reports
- `Dockerfile` + `compose.yaml`: containerized execution

## Run in Ubuntu WSL

Open Ubuntu and navigate to this project folder.

### 1. Install Docker Desktop integration

Install Docker Desktop on Windows if needed, enable **Settings → Resources → WSL Integration → Ubuntu**, then restart the Ubuntu terminal. Verify:

```bash
docker --version
docker compose version
```

### 2. Build the image

```bash
docker compose build
```

### 3. Run the ETL pipeline

```bash
docker compose run --rm etl
```

### 4. Inspect generated output

```bash
find data/processed -maxdepth 4 -type f
cat reports/pipeline_run_report.json
```

The Parquet outputs are directories containing part files and metadata; that is normal Spark output.

## Learning sequence

1. Inspect the raw CSV and explain its grain.
2. Understand the PySpark read and schema.
3. Run the Clean stage and inspect rejected records.
4. Explain why `ZZ TOTAL` is separated.
5. Understand the Gold aggregations.
6. Run the pipeline in Docker.
7. Validate Parquet output and pipeline report.

## Important

Do not edit the raw CSV in place. Do not add district rows and `ZZ TOTAL` rows together. The dataset contains only 2013, so year-over-year trends cannot be calculated from this file alone.
