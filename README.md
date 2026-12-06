# Large-scale A/B Testing & Uplift Modeling with Spark and Hive

A reproducible, CPU-only data science project that combines big-data ETL, SQL analytics, online experiment analysis, and heterogeneous treatment-effect modeling. It investigates whether advertising assignment increases conversion and whether uplift-based targeting outperforms conventional response-based targeting on held-out data.

## Data

[Criteo Uplift Prediction Dataset (corrected v2.1)](https://ailab.criteo.com/criteo-uplift-prediction-dataset/): 13,979,592 user records, 12 anonymized numeric features, treatment assignment, exposure, visits and conversions. The notebook downloads the corrected CSV.GZ from the [official Criteo Hugging Face repository](https://huggingface.co/datasets/criteo/criteo-uplift), or accepts an attached local file. The raw dataset is not included.

## Workflow

```text
Corrected Criteo CSV.GZ
    -> PySpark validation and ETL
    -> Partitioned Parquet + embedded Hive Metastore
    -> Spark SQL group-level statistics
    -> A/B test: ATE, confidence interval, p-value
    -> Spark MLlib: two logistic regressions (T-learner)
    -> Held-out uplift / targeting policy evaluation
```

- **Data engineering:** explicit schema, invalid-record filtering, Hive-backed table, treatment partitions, SQL aggregation, physical plan inspection and local runtime measurement.
- **Experiment analysis:** treatment-versus-control conversion/visit rates, difference in means, unpooled Wald 95% confidence intervals and relative lift. Treatment assignment, not realized exposure, defines groups.
- **Uplift modeling:** two logistic regressions estimate conditional response probabilities for treatment and control. Their difference estimates conditional uplift. Only the 12 anonymous features enter the models; outcomes and exposure are excluded from predictors.
- **Evaluation:** an independent 20% holdout of the modeling sample compares random targeting, response ranking and uplift ranking. Uses IPW cumulative gain, AUUC, Qini-style excess area and estimated incremental outcomes per 1,000 eligible users at a fixed 20% targeting budget. Ties are handled by uniform fractional selection in expectation.

## Run on Kaggle

1. Import `criteo_spark_hive_uplift.ipynb` into Kaggle Notebooks.
2. Select CPU (Accelerator: None). Enable Internet for dependency installation and dataset download. Alternatively attach the corrected CSV or CSV.GZ and set `DATA_PATH` to its path; offline execution still requires the compatible dependencies to be installed already.
3. Run all cells. PySpark 3.5.7 and Java 8/11/17 (preferably 17) are required; the setup cell checks these requirements. No separate Hive/Hadoop service, GPU or Docker is required.

Default configuration:

| Setting | Default |
|---|---|
| ETL / SQL / A/B analysis | Full corrected dataset |
| `MODEL_FRACTION` | 0.20 (uniform sample for modeling) |
| `TARGET` | `conversion` (`visit` optional) |
| `TEST_FRACTION` | 0.20 of modeling sample |
| `BUDGET` | 0.20 of eligible users |
| Spark master | Local, up to 4 CPU threads |
| JVM driver memory | 4 GB |

For full-data modeling, set `MODEL_FRACTION = 1.0` and ensure adequate RAM/disk. For a lower-memory model run, reduce the fraction, bearing in mind rare conversions and reduced test precision. The uncompressed CSV and Parquet table require additional disk space; the notebook never collects the full raw dataset into Python. Only the held-out model scores and labels are collected for ranking. Local Jupyter on Linux/macOS is also supported in principle with compatible dependencies (NumPy, pandas, SciPy, matplotlib, PySpark, Java); use WSL or Kaggle on Windows if setup is problematic.

## Results

The notebook computes all results; **no experiment scores are claimed before execution**. Fill this table using `criteo_work/results/metrics.json` after a successful run.

| Metric | Result |
|---|---|
| Clean rows processed | Pending |
| Model / held-out rows | Pending |
| Conversion ATE (percentage points) | Pending |
| 95% confidence interval (percentage points) | Pending |
| Relative conversion lift | Pending |
| Uplift / response AUUC | Pending |
| Uplift / response Qini-style excess area | Pending |
| Uplift vs response gain at 20% targeting (per 1,000 eligible users) | Pending |
| ETL and SQL runtime | Pending |

Output files: `group_summary.csv`, `ab_test.csv`, `policy_metrics.csv`, `uplift_curve.png`, `metrics.json`, under `criteo_work/results/` (inside `/kaggle/working` on Kaggle).

## Scope and limitations

- Spark runs on a single machine, with an embedded Hive Metastore. This is Spark SQL/Hive integration rather than standalone Hive execution or a multi-node deployment.
- Criteo combined multiple randomized incrementality trials and non-uniformly subsampled records. The public benchmark cannot recover original campaign lift. ATE, confidence intervals and IPW policy gains rely on pooled independence/assignment and sampling assumptions that cannot be fully verified. Trial-specific propensities, original sampling weights and advertising costs are unavailable.
- Conversion is rare; a simple T-learner may not outperform response ranking. The policy comparison is a point estimate, not proof of significant improvement. No business revenue or ROI is claimed.
- The code has been syntax-checked, but the full Criteo pipeline has not been executed in the authoring environment. Actual runtime and results depend on the execution environment.

## References and data terms

- Diemert, E., Betlei, A., Renaudin, C., & Amini, M.-R. (2018). *A Large Scale Benchmark for Uplift Modeling*. AdKDD and TargetAd Workshop, KDD. [Dataset, paper citation and erratum](https://ailab.criteo.com/criteo-uplift-prediction-dataset/).
- [Apache Spark 3.5.7: PySpark installation](https://spark.apache.org/docs/3.5.7/api/python/getting_started/install.html) and [Hive integration](https://spark.apache.org/docs/3.5.7/sql-data-sources-hive-tables.html).
- Criteo data is subject to [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) and the provider's data terms. Use for noncommercial research/education and follow attribution and share-alike requirements when sharing licensed material or adaptations. Do not commit the raw data, warehouse, or per-user predictions.
