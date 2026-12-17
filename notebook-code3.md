##  کنترل ورودی ها


```python
from pathlib import Path

PROJECT_ROOT = Path(r"D:\کارشناسی\تحلیل داده")

DATA_DIR = PROJECT_ROOT / "data"
REPORTS_DIR = PROJECT_ROOT / "reports"
NOTEBOOKS_DIR = PROJECT_ROOT / "notebooks"
FIGURES_DIR = PROJECT_ROOT / "figures"

PHASE3_FIGURES_DIR = FIGURES_DIR / "phase3"
PHASE3_REPORTS_DIR = REPORTS_DIR / "phase3"

print("Project root:", PROJECT_ROOT)
print("Project exists:", PROJECT_ROOT.exists())
print("Data directory:", DATA_DIR)
print("Data directory exists:", DATA_DIR.exists())
```

    Project root: D:\کارشناسی\تحلیل داده
    Project exists: True
    Data directory: D:\کارشناسی\تحلیل داده\data
    Data directory exists: True
    


```python
from pathlib import Path

def inspect_folder(folder, max_depth=2, max_items=80):
    folder = Path(folder)
    print(f"\n--- {folder} ---")

    if not folder.exists():
        print("Folder does not exist.")
        return

    items = sorted(
        folder.rglob("*"),
        key=lambda p: str(p).lower()
    )

    shown = 0
    for item in items:
        relative = item.relative_to(folder)

        if len(relative.parts) > max_depth:
            continue

        if item.is_file():
            size_mb = item.stat().st_size / (1024 ** 2)
            print(f"FILE   {relative}  ({size_mb:.2f} MB)")
        else:
            print(f"FOLDER {relative}")

        shown += 1
        if shown >= max_items:
            print("... نمایش موارد بیشتر متوقف شد.")
            break

    if shown == 0:
        print("Folder is empty.")


# Inspect data folders
inspect_folder(DATA_DIR / "raw")
inspect_folder(DATA_DIR / "processed")
inspect_folder(DATA_DIR / "interim")

# Inspect existing reports and figures
inspect_folder(REPORTS_DIR)
inspect_folder(FIGURES_DIR)
```

    
    --- D:\کارشناسی\تحلیل داده\data\raw ---
    FOLDER taxi_zones
    FOLDER taxi_zones\shapefile
    FILE   taxi_zones\taxi_zones.zip  (0.98 MB)
    FILE   yellow_tripdata_2024-01.parquet  (47.65 MB)
    FILE   yellow_tripdata_2024-02.parquet  (48.02 MB)
    FILE   yellow_tripdata_2024-03.parquet  (57.30 MB)
    
    --- D:\کارشناسی\تحلیل داده\data\processed ---
    FILE   hourly_trip_counts.parquet  (0.03 MB)
    FILE   hourly_zone_demand.parquet  (0.47 MB)
    FILE   od_patterns.parquet  (0.09 MB)
    FILE   phase3_modeling_dataset.parquet  (0.18 MB)
    FILE   trip_features_2024-01.parquet  (75.20 MB)
    FILE   trip_features_2024-02.parquet  (76.01 MB)
    FILE   trip_features_2024-03.parquet  (91.32 MB)
    FILE   zone_features.parquet  (0.04 MB)
    
    --- D:\کارشناسی\تحلیل داده\data\interim ---
    FILE   anomaly_sample_records.parquet  (0.01 MB)
    FILE   anomaly_sample_records_corrected.parquet  (0.01 MB)
    FILE   anomaly_summary.csv  (0.00 MB)
    FILE   anomaly_summary_corrected.csv  (0.00 MB)
    FILE   invalid_dropoff_samples.csv  (0.00 MB)
    FILE   pickup_timestamps_2024-01.parquet  (14.90 MB)
    FILE   pickup_timestamps_2024-02.parquet  (15.06 MB)
    FILE   pickup_timestamps_2024-03.parquet  (18.08 MB)
    FILE   timestamp_extraction_audit.csv  (0.00 MB)
    FILE   trip_feature_extraction_audit.csv  (0.00 MB)
    FILE   trip_quality_audit.csv  (0.00 MB)
    FILE   trip_quality_audit_corrected.csv  (0.00 MB)
    
    --- D:\کارشناسی\تحلیل داده\reports ---
    FOLDER phase2
    FILE   phase2\report-phase2.md  (0.11 MB)
    FILE   phase2\report-phase2.pdf  (0.68 MB)
    FOLDER phase3
    FILE   phase3\best_model_configurations.json  (0.00 MB)
    FILE   phase3\Full Benchmark  گزارش.md  (0.04 MB)
    FILE   phase3\hyperparameter_search_results.csv  (0.04 MB)
    FILE   phase3\phase3_baseline_and_main_models_benchmark.xlsx  (0.01 MB)
    FILE   phase3\phase3_baseline_and_main_models_benchmark_backup.xlsx  (0.01 MB)
    FILE   phase3\phase3_model_comparison.xlsx  (0.01 MB)
    FILE   phase3\report-phase3 (1).md  (0.03 MB)
    FILE   reports- phase1.pdf  (2.99 MB)
    
    --- D:\کارشناسی\تحلیل داده\figures ---
    FILE   average_trips_by_day_of_week.png  (0.09 MB)
    FILE   average_trips_by_hour_of_day.png  (0.07 MB)
    FILE   daily_trip_counts.png  (0.18 MB)
    FILE   hourly_trip_counts.png  (0.32 MB)
    FILE   missing_values_heatmap.png  (0.20 MB)
    FILE   multivariate_corr_matrix.png  (0.13 MB)
    FILE   multivariate_hourly_differences.png  (0.10 MB)
    FILE   multivariate_passenger_differences.png  (0.05 MB)
    FOLDER phase2
    FILE   phase2\cluster_hourly_demand_comparison.png  (0.17 MB)
    FILE   phase2\cyclical_features_comparison.png  (0.47 MB)
    FILE   phase2\cyclical_features_polar.png  (0.59 MB)
    FILE   phase2\cyclical_sin_cos_comparison.png  (0.76 MB)
    FILE   phase2\elbow_method_kmeans.png  (0.26 MB)
    FILE   phase2\PCA12_K3_all_clusters_geographical_map.png  (1.17 MB)
    FILE   phase2\PCA12_K3_clusters_2D_scatter.png  (0.33 MB)
    FILE   phase2\PCA12_Small_Cluster_Geographical_Map.png  (0.92 MB)
    FILE   phase2\pca_cumulative_explained_variance.png  (0.15 MB)
    FILE   phase2\pca_scree_plot.png  (0.13 MB)
    FILE   phase2\silhouette_analysis_kmeans.png  (0.29 MB)
    FILE   spatial_distribution_longtail.png  (0.08 MB)
    FILE   spatial_multivariate_boxplots.png  (0.18 MB)
    FILE   spatial_multivariate_corr.png  (0.26 MB)
    FILE   spatial_multivariate_scatter.png  (0.32 MB)
    FILE   spatial_top10_zones.png  (0.07 MB)
    FILE   temporal_anomalies.png  (0.21 MB)
    FILE   top_bottom_days.png  (0.06 MB)
    FILE   trips_by_hour_of_day.png  (0.07 MB)
    FILE   univariate_target_hourly.png  (0.09 MB)
    FILE   univariate_trip_level.png  (0.39 MB)
    


```python

from pathlib import Path

# Main project directory
PROJECT_ROOT = Path(r"D:\کارشناسی\تحلیل داده")

# Existing project directories
REPORTS_DIR = PROJECT_ROOT / "reports"
NOTEBOOKS_DIR = PROJECT_ROOT / "notebooks"
FIGURES_DIR = PROJECT_ROOT / "figures"
DATA_DIR = PROJECT_ROOT / "data"

# Phase 3 output directories
PHASE3_FIGURES_DIR = FIGURES_DIR / "phase3"
PHASE3_REPORTS_DIR = REPORTS_DIR / "phase3"

print("PROJECT ROOT:", PROJECT_ROOT)
print("Project exists:", PROJECT_ROOT.exists())

print("\n--- Project directories ---")
for folder in [
    REPORTS_DIR,
    NOTEBOOKS_DIR,
    FIGURES_DIR,
    DATA_DIR
]:
    print(f"{folder.name}: {folder.exists()}")

print("\n--- Existing notebooks ---")
if NOTEBOOKS_DIR.exists():
    for file in sorted(NOTEBOOKS_DIR.glob("*.ipynb")):
        print(file.name)

print("\n--- Data directory contents ---")
if DATA_DIR.exists():
    for item in sorted(DATA_DIR.iterdir()):
        print(item.name, "(folder)" if item.is_dir() else "(file)")

```

    PROJECT ROOT: D:\کارشناسی\تحلیل داده
    Project exists: True
    
    --- Project directories ---
    reports: True
    notebooks: True
    figures: True
    data: True
    
    --- Existing notebooks ---
    notebook-code-phase1.ipynb
    notebook-code-phase2_final (2).ipynb
    notebook-code-phase3.ipynb
    
    --- Data directory contents ---
    interim (folder)
    interim.rar (file)
    processed (folder)
    processed.rar (file)
    raw (folder)
    


```python
import pandas as pd

# Load the hourly trip-count dataset
hourly_path = DATA_DIR / "processed" / "hourly_trip_counts.parquet"
hourly_df = pd.read_parquet(hourly_path)

print("Dataset shape:", hourly_df.shape)

print("\n--- Columns ---")
print(hourly_df.columns.tolist())

print("\n--- Data types ---")
print(hourly_df.dtypes)

print("\n--- First 10 rows ---")
display(hourly_df.head(10))

print("\n--- Last 10 rows ---")
display(hourly_df.tail(10))

print("\n--- Missing values ---")
print(hourly_df.isna().sum())

print("\n--- Basic statistics ---")
display(hourly_df.describe(include="all"))
```

    Dataset shape: (2183, 1)
    
    --- Columns ---
    ['trip_count']
    
    --- Data types ---
    trip_count    int64
    dtype: object
    
    --- First 10 rows ---
    


<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>trip_count</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>2024-01-01 00:00:00-05:00</th>
      <td>6596</td>
    </tr>
    <tr>
      <th>2024-01-01 01:00:00-05:00</th>
      <td>7355</td>
    </tr>
    <tr>
      <th>2024-01-01 02:00:00-05:00</th>
      <td>6220</td>
    </tr>
    <tr>
      <th>2024-01-01 03:00:00-05:00</th>
      <td>4936</td>
    </tr>
    <tr>
      <th>2024-01-01 04:00:00-05:00</th>
      <td>3188</td>
    </tr>
    <tr>
      <th>2024-01-01 05:00:00-05:00</th>
      <td>1522</td>
    </tr>
    <tr>
      <th>2024-01-01 06:00:00-05:00</th>
      <td>1532</td>
    </tr>
    <tr>
      <th>2024-01-01 07:00:00-05:00</th>
      <td>1378</td>
    </tr>
    <tr>
      <th>2024-01-01 08:00:00-05:00</th>
      <td>1204</td>
    </tr>
    <tr>
      <th>2024-01-01 09:00:00-05:00</th>
      <td>1430</td>
    </tr>
  </tbody>
</table>
</div>


    
    --- Last 10 rows ---
    


<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>trip_count</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>2024-03-31 14:00:00-04:00</th>
      <td>6218</td>
    </tr>
    <tr>
      <th>2024-03-31 15:00:00-04:00</th>
      <td>5577</td>
    </tr>
    <tr>
      <th>2024-03-31 16:00:00-04:00</th>
      <td>5550</td>
    </tr>
    <tr>
      <th>2024-03-31 17:00:00-04:00</th>
      <td>5698</td>
    </tr>
    <tr>
      <th>2024-03-31 18:00:00-04:00</th>
      <td>5446</td>
    </tr>
    <tr>
      <th>2024-03-31 19:00:00-04:00</th>
      <td>5410</td>
    </tr>
    <tr>
      <th>2024-03-31 20:00:00-04:00</th>
      <td>5698</td>
    </tr>
    <tr>
      <th>2024-03-31 21:00:00-04:00</th>
      <td>5070</td>
    </tr>
    <tr>
      <th>2024-03-31 22:00:00-04:00</th>
      <td>3720</td>
    </tr>
    <tr>
      <th>2024-03-31 23:00:00-04:00</th>
      <td>2231</td>
    </tr>
  </tbody>
</table>
</div>


    
    --- Missing values ---
    trip_count    0
    dtype: int64
    
    --- Basic statistics ---
    


<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>trip_count</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>count</th>
      <td>2183.000000</td>
    </tr>
    <tr>
      <th>mean</th>
      <td>4376.892350</td>
    </tr>
    <tr>
      <th>std</th>
      <td>2534.155695</td>
    </tr>
    <tr>
      <th>min</th>
      <td>147.000000</td>
    </tr>
    <tr>
      <th>25%</th>
      <td>1877.000000</td>
    </tr>
    <tr>
      <th>50%</th>
      <td>5021.000000</td>
    </tr>
    <tr>
      <th>75%</th>
      <td>6248.000000</td>
    </tr>
    <tr>
      <th>max</th>
      <td>11671.000000</td>
    </tr>
  </tbody>
</table>
</div>



```python
# Inspect the datetime index
time_index = hourly_df.index

print("Index type:", type(time_index))
print("Timezone:", time_index.tz)
print("Is monotonic increasing:", time_index.is_monotonic_increasing)
print("Has duplicate timestamps:", time_index.has_duplicates)

print("\n--- Time range ---")
print("Start:", time_index.min())
print("End:", time_index.max())

# Check elapsed-time intervals between consecutive observations
time_diffs = time_index.to_series().diff().dropna()

print("\n--- Time interval counts ---")
print(time_diffs.value_counts().sort_index())

# Check missing values and duplicate timestamps again
print("\nMissing target values:", hourly_df["trip_count"].isna().sum())
print("Duplicate timestamps:", time_index.duplicated().sum())

# Inspect the daylight-saving transition
print("\n--- March 10, 2024 (DST transition) ---")
display(hourly_df.loc["2024-03-10"])

print("\nNumber of observations on March 10:",
      len(hourly_df.loc["2024-03-10"]))
```

    Index type: <class 'pandas.core.indexes.datetimes.DatetimeIndex'>
    Timezone: America/New_York
    Is monotonic increasing: True
    Has duplicate timestamps: False
    
    --- Time range ---
    Start: 2024-01-01 00:00:00-05:00
    End: 2024-03-31 23:00:00-04:00
    
    --- Time interval counts ---
    0 days 01:00:00    2182
    Name: count, dtype: int64
    
    Missing target values: 0
    Duplicate timestamps: 0
    
    --- March 10, 2024 (DST transition) ---
    


<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>trip_count</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>2024-03-10 00:00:00-05:00</th>
      <td>6369</td>
    </tr>
    <tr>
      <th>2024-03-10 01:00:00-05:00</th>
      <td>5302</td>
    </tr>
    <tr>
      <th>2024-03-10 03:00:00-04:00</th>
      <td>4559</td>
    </tr>
    <tr>
      <th>2024-03-10 04:00:00-04:00</th>
      <td>2764</td>
    </tr>
    <tr>
      <th>2024-03-10 05:00:00-04:00</th>
      <td>1009</td>
    </tr>
    <tr>
      <th>2024-03-10 06:00:00-04:00</th>
      <td>994</td>
    </tr>
    <tr>
      <th>2024-03-10 07:00:00-04:00</th>
      <td>1290</td>
    </tr>
    <tr>
      <th>2024-03-10 08:00:00-04:00</th>
      <td>1799</td>
    </tr>
    <tr>
      <th>2024-03-10 09:00:00-04:00</th>
      <td>2944</td>
    </tr>
    <tr>
      <th>2024-03-10 10:00:00-04:00</th>
      <td>4201</td>
    </tr>
    <tr>
      <th>2024-03-10 11:00:00-04:00</th>
      <td>4880</td>
    </tr>
    <tr>
      <th>2024-03-10 12:00:00-04:00</th>
      <td>5723</td>
    </tr>
    <tr>
      <th>2024-03-10 13:00:00-04:00</th>
      <td>6500</td>
    </tr>
    <tr>
      <th>2024-03-10 14:00:00-04:00</th>
      <td>7580</td>
    </tr>
    <tr>
      <th>2024-03-10 15:00:00-04:00</th>
      <td>6994</td>
    </tr>
    <tr>
      <th>2024-03-10 16:00:00-04:00</th>
      <td>6947</td>
    </tr>
    <tr>
      <th>2024-03-10 17:00:00-04:00</th>
      <td>6650</td>
    </tr>
    <tr>
      <th>2024-03-10 18:00:00-04:00</th>
      <td>6528</td>
    </tr>
    <tr>
      <th>2024-03-10 19:00:00-04:00</th>
      <td>5170</td>
    </tr>
    <tr>
      <th>2024-03-10 20:00:00-04:00</th>
      <td>4524</td>
    </tr>
    <tr>
      <th>2024-03-10 21:00:00-04:00</th>
      <td>4483</td>
    </tr>
    <tr>
      <th>2024-03-10 22:00:00-04:00</th>
      <td>4488</td>
    </tr>
    <tr>
      <th>2024-03-10 23:00:00-04:00</th>
      <td>2788</td>
    </tr>
  </tbody>
</table>
</div>


    
    Number of observations on March 10: 23
    

## ساخت مجموعه ویژگی‌ها(برای مدل سازی)


```python

import numpy as np
import pandas as pd

# --------------------------------------------------
# 1. Prepare the hourly target series
# --------------------------------------------------

y = hourly_df["trip_count"].sort_index().copy()

# The index represents the TARGET hour.
# Features at timestamp t predict trip_count at timestamp t.
# All historical features use observations strictly before t.

feature_df = pd.DataFrame(index=y.index)

# --------------------------------------------------
# 2. Calendar features (6)
# --------------------------------------------------

feature_df["hour_of_day"] = y.index.hour
feature_df["day_of_week"] = y.index.dayofweek
feature_df["month"] = y.index.month
feature_df["day_of_month"] = y.index.day
feature_df["is_weekend"] = (y.index.dayofweek >= 5).astype(int)
feature_df["is_weekday"] = (y.index.dayofweek < 5).astype(int)

# --------------------------------------------------
# 3. Cyclical time features (6)
# --------------------------------------------------

feature_df["hour_sin"] = np.sin(2 * np.pi * y.index.hour / 24)
feature_df["hour_cos"] = np.cos(2 * np.pi * y.index.hour / 24)

feature_df["day_sin"] = np.sin(2 * np.pi * y.index.dayofweek / 7)
feature_df["day_cos"] = np.cos(2 * np.pi * y.index.dayofweek / 7)

feature_df["month_sin"] = np.sin(
    2 * np.pi * (y.index.month - 1) / 12
)
feature_df["month_cos"] = np.cos(
    2 * np.pi * (y.index.month - 1) / 12
)

# --------------------------------------------------
# 4. Lag features (5)
# --------------------------------------------------

for lag in [1, 2, 3, 24, 168]:
    feature_df[f"lag_{lag}"] = y.shift(lag)

# --------------------------------------------------
# 5. Past-only rolling features (6)
# --------------------------------------------------

past_counts = y.shift(1)

for window in [3, 24, 168]:
    feature_df[f"rolling_mean_{window}"] = (
        past_counts.rolling(window=window).mean()
    )
    feature_df[f"rolling_std_{window}"] = (
        past_counts.rolling(window=window).std()
    )

# --------------------------------------------------
# 6. Align features with the prediction target
# --------------------------------------------------

modeling_df = feature_df.join(
    y.rename("target_trip_count")
)

# Remove rows unavailable due to insufficient history
modeling_df = modeling_df.dropna().copy()

X = modeling_df.drop(columns=["target_trip_count"])
y_model = modeling_df["target_trip_count"]

# --------------------------------------------------
# 7. Initial diagnostics
# --------------------------------------------------

print("Feature matrix shape:", X.shape)
print("Target shape:", y_model.shape)

print("\nNumber of features:", X.shape[1])
print("\nFeature columns:")
print(X.columns.tolist())

print("\nFirst 5 modeling observations:")
display(modeling_df.head())

print("\nLast 5 modeling observations:")
display(modeling_df.tail())

print("\nMissing values in features:", X.isna().sum().sum())
print("Missing values in target:", y_model.isna().sum())

print("\nModeling time range:")
print("Start:", modeling_df.index.min())
print("End:", modeling_df.index.max())

```

    Feature matrix shape: (2015, 23)
    Target shape: (2015,)
    
    Number of features: 23
    
    Feature columns:
    ['hour_of_day', 'day_of_week', 'month', 'day_of_month', 'is_weekend', 'is_weekday', 'hour_sin', 'hour_cos', 'day_sin', 'day_cos', 'month_sin', 'month_cos', 'lag_1', 'lag_2', 'lag_3', 'lag_24', 'lag_168', 'rolling_mean_3', 'rolling_std_3', 'rolling_mean_24', 'rolling_std_24', 'rolling_mean_168', 'rolling_std_168']
    
    First 5 modeling observations:
    


<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>hour_of_day</th>
      <th>day_of_week</th>
      <th>month</th>
      <th>day_of_month</th>
      <th>is_weekend</th>
      <th>is_weekday</th>
      <th>hour_sin</th>
      <th>hour_cos</th>
      <th>day_sin</th>
      <th>day_cos</th>
      <th>...</th>
      <th>lag_3</th>
      <th>lag_24</th>
      <th>lag_168</th>
      <th>rolling_mean_3</th>
      <th>rolling_std_3</th>
      <th>rolling_mean_24</th>
      <th>rolling_std_24</th>
      <th>rolling_mean_168</th>
      <th>rolling_std_168</th>
      <th>target_trip_count</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>2024-01-08 00:00:00-05:00</th>
      <td>0</td>
      <td>0</td>
      <td>1</td>
      <td>8</td>
      <td>0</td>
      <td>1</td>
      <td>0.000000</td>
      <td>1.000000</td>
      <td>0.0</td>
      <td>1.0</td>
      <td>...</td>
      <td>2965.0</td>
      <td>3876.0</td>
      <td>6596.0</td>
      <td>2325.000000</td>
      <td>706.430464</td>
      <td>2814.291667</td>
      <td>1447.554113</td>
      <td>3629.154762</td>
      <td>2144.189477</td>
      <td>992</td>
    </tr>
    <tr>
      <th>2024-01-08 01:00:00-05:00</th>
      <td>1</td>
      <td>0</td>
      <td>1</td>
      <td>8</td>
      <td>0</td>
      <td>1</td>
      <td>0.258819</td>
      <td>0.965926</td>
      <td>0.0</td>
      <td>1.0</td>
      <td>...</td>
      <td>2443.0</td>
      <td>2735.0</td>
      <td>7355.0</td>
      <td>1667.333333</td>
      <td>730.684839</td>
      <td>2694.125000</td>
      <td>1475.030709</td>
      <td>3595.797619</td>
      <td>2141.346718</td>
      <td>425</td>
    </tr>
    <tr>
      <th>2024-01-08 02:00:00-05:00</th>
      <td>2</td>
      <td>0</td>
      <td>1</td>
      <td>8</td>
      <td>0</td>
      <td>1</td>
      <td>0.500000</td>
      <td>0.866025</td>
      <td>0.0</td>
      <td>1.0</td>
      <td>...</td>
      <td>1567.0</td>
      <td>1929.0</td>
      <td>6220.0</td>
      <td>994.666667</td>
      <td>571.004670</td>
      <td>2597.875000</td>
      <td>1545.911559</td>
      <td>3554.547619</td>
      <td>2135.236984</td>
      <td>212</td>
    </tr>
    <tr>
      <th>2024-01-08 03:00:00-05:00</th>
      <td>3</td>
      <td>0</td>
      <td>1</td>
      <td>8</td>
      <td>0</td>
      <td>1</td>
      <td>0.707107</td>
      <td>0.707107</td>
      <td>0.0</td>
      <td>1.0</td>
      <td>...</td>
      <td>992.0</td>
      <td>1120.0</td>
      <td>4936.0</td>
      <td>543.000000</td>
      <td>403.166219</td>
      <td>2526.333333</td>
      <td>1616.337074</td>
      <td>3518.785714</td>
      <td>2140.632995</td>
      <td>204</td>
    </tr>
    <tr>
      <th>2024-01-08 04:00:00-05:00</th>
      <td>4</td>
      <td>0</td>
      <td>1</td>
      <td>8</td>
      <td>0</td>
      <td>1</td>
      <td>0.866025</td>
      <td>0.500000</td>
      <td>0.0</td>
      <td>1.0</td>
      <td>...</td>
      <td>425.0</td>
      <td>541.0</td>
      <td>3188.0</td>
      <td>280.333333</td>
      <td>125.348847</td>
      <td>2488.166667</td>
      <td>1661.181420</td>
      <td>3490.619048</td>
      <td>2152.969999</td>
      <td>241</td>
    </tr>
  </tbody>
</table>
<p>5 rows × 24 columns</p>
</div>


    
    Last 5 modeling observations:
    


<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>hour_of_day</th>
      <th>day_of_week</th>
      <th>month</th>
      <th>day_of_month</th>
      <th>is_weekend</th>
      <th>is_weekday</th>
      <th>hour_sin</th>
      <th>hour_cos</th>
      <th>day_sin</th>
      <th>day_cos</th>
      <th>...</th>
      <th>lag_3</th>
      <th>lag_24</th>
      <th>lag_168</th>
      <th>rolling_mean_3</th>
      <th>rolling_std_3</th>
      <th>rolling_mean_24</th>
      <th>rolling_std_24</th>
      <th>rolling_mean_168</th>
      <th>rolling_std_168</th>
      <th>target_trip_count</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>2024-03-31 19:00:00-04:00</th>
      <td>19</td>
      <td>6</td>
      <td>3</td>
      <td>31</td>
      <td>1</td>
      <td>0</td>
      <td>-0.965926</td>
      <td>0.258819</td>
      <td>-0.781831</td>
      <td>0.62349</td>
      <td>...</td>
      <td>5550.0</td>
      <td>7076.0</td>
      <td>5915.0</td>
      <td>5564.666667</td>
      <td>126.638593</td>
      <td>4660.208333</td>
      <td>2224.956804</td>
      <td>4713.232143</td>
      <td>2691.908968</td>
      <td>5410</td>
    </tr>
    <tr>
      <th>2024-03-31 20:00:00-04:00</th>
      <td>20</td>
      <td>6</td>
      <td>3</td>
      <td>31</td>
      <td>1</td>
      <td>0</td>
      <td>-0.866025</td>
      <td>0.500000</td>
      <td>-0.781831</td>
      <td>0.62349</td>
      <td>...</td>
      <td>5698.0</td>
      <td>8295.0</td>
      <td>5866.0</td>
      <td>5518.000000</td>
      <td>156.920362</td>
      <td>4590.791667</td>
      <td>2171.659794</td>
      <td>4710.226190</td>
      <td>2690.840709</td>
      <td>5698</td>
    </tr>
    <tr>
      <th>2024-03-31 21:00:00-04:00</th>
      <td>21</td>
      <td>6</td>
      <td>3</td>
      <td>31</td>
      <td>1</td>
      <td>0</td>
      <td>-0.707107</td>
      <td>0.707107</td>
      <td>-0.781831</td>
      <td>0.62349</td>
      <td>...</td>
      <td>5446.0</td>
      <td>6382.0</td>
      <td>5049.0</td>
      <td>5518.000000</td>
      <td>156.920362</td>
      <td>4482.583333</td>
      <td>2039.758914</td>
      <td>4709.226190</td>
      <td>2690.439803</td>
      <td>5070</td>
    </tr>
    <tr>
      <th>2024-03-31 22:00:00-04:00</th>
      <td>22</td>
      <td>6</td>
      <td>3</td>
      <td>31</td>
      <td>1</td>
      <td>0</td>
      <td>-0.500000</td>
      <td>0.866025</td>
      <td>-0.781831</td>
      <td>0.62349</td>
      <td>...</td>
      <td>5410.0</td>
      <td>6666.0</td>
      <td>3666.0</td>
      <td>5392.666667</td>
      <td>314.358606</td>
      <td>4427.916667</td>
      <td>2003.906292</td>
      <td>4709.351190</td>
      <td>2690.456171</td>
      <td>3720</td>
    </tr>
    <tr>
      <th>2024-03-31 23:00:00-04:00</th>
      <td>23</td>
      <td>6</td>
      <td>3</td>
      <td>31</td>
      <td>1</td>
      <td>0</td>
      <td>-0.258819</td>
      <td>0.965926</td>
      <td>-0.781831</td>
      <td>0.62349</td>
      <td>...</td>
      <td>5698.0</td>
      <td>7075.0</td>
      <td>2436.0</td>
      <td>4829.333333</td>
      <td>1010.723173</td>
      <td>4305.166667</td>
      <td>1950.364931</td>
      <td>4709.672619</td>
      <td>2690.333999</td>
      <td>2231</td>
    </tr>
  </tbody>
</table>
<p>5 rows × 24 columns</p>
</div>


    
    Missing values in features: 0
    Missing values in target: 0
    
    Modeling time range:
    Start: 2024-01-08 00:00:00-05:00
    End: 2024-03-31 23:00:00-04:00
    


```python

# --------------------------------------------------
# 1. Verify target alignment
# --------------------------------------------------

assert modeling_df["target_trip_count"].equals(
    y.loc[modeling_df.index].rename("target_trip_count")
)

# --------------------------------------------------
# 2. Verify lag features use past observations only
# --------------------------------------------------

for lag in [1, 2, 3, 24, 168]:
    expected = y.shift(lag).loc[modeling_df.index]
    actual = X[f"lag_{lag}"]

    assert np.allclose(actual, expected), (
        f"Leakage/alignment issue detected in lag_{lag}"
    )

# --------------------------------------------------
# 3. Verify rolling features use past observations only
# --------------------------------------------------

past_counts = y.shift(1)

for window in [3, 24, 168]:
    expected_mean = (
        past_counts.rolling(window=window)
        .mean()
        .loc[modeling_df.index]
    )

    expected_std = (
        past_counts.rolling(window=window)
        .std()
        .loc[modeling_df.index]
    )

    assert np.allclose(
        X[f"rolling_mean_{window}"], expected_mean
    )

    assert np.allclose(
        X[f"rolling_std_{window}"], expected_std
    )

# --------------------------------------------------
# 4. Verify calendar features match target timestamps
# --------------------------------------------------

assert (X["hour_of_day"].to_numpy() ==
        modeling_df.index.hour).all()

assert (X["day_of_week"].to_numpy() ==
        modeling_df.index.dayofweek).all()

# --------------------------------------------------
# 5. Final checks
# --------------------------------------------------

assert X.index.equals(y_model.index)
assert not X.isna().any().any()
assert not y_model.isna().any()

print("All leakage and alignment checks passed.")
print("Forecast horizon: 1 hour ahead")
print("Historical information: up to the previous hour")
print("Number of features:", X.shape[1])
print("Number of observations:", X.shape[0])

```

    All leakage and alignment checks passed.
    Forecast horizon: 1 hour ahead
    Historical information: up to the previous hour
    Number of features: 23
    Number of observations: 2015
    


```python

# Save Phase 3 Modeling Dataset

PHASE3_DATA_PATH = (
    DATA_DIR / "processed" / "phase3_modeling_dataset.parquet"
)

# Ensure the output directory exists
PHASE3_DATA_PATH.parent.mkdir(parents=True, exist_ok=True)

# Save the modeling dataset
modeling_df.to_parquet(PHASE3_DATA_PATH, index=True)

# Reload and verify
saved_modeling_df = pd.read_parquet(PHASE3_DATA_PATH)

assert saved_modeling_df.shape == modeling_df.shape
assert saved_modeling_df.equals(modeling_df)

print("Modeling dataset saved and verified successfully.")
print("File:", PHASE3_DATA_PATH)
print("Shape:", saved_modeling_df.shape)
print("Features:", saved_modeling_df.shape[1] - 1)
print("Target column:", "target_trip_count")
print("First timestamp:", saved_modeling_df.index.min())
print("Last timestamp:", saved_modeling_df.index.max())

```

    Modeling dataset saved and verified successfully.
    File: D:\کارشناسی\تحلیل داده\data\processed\phase3_modeling_dataset.parquet
    Shape: (2015, 24)
    Features: 23
    Target column: target_trip_count
    First timestamp: 2024-01-08 00:00:00-05:00
    Last timestamp: 2024-03-31 23:00:00-04:00
    

## تقسیم زمانی داده‌ها 


```python
# 1. Chronological Train / Validation / Test Split

import pandas as pd

modeling_df = pd.read_parquet(
    DATA_DIR / "processed" / "phase3_modeling_dataset.parquet"
)

modeling_df = modeling_df.sort_index()

X = modeling_df.drop(columns=["target_trip_count"])
y = modeling_df["target_trip_count"]

n = len(modeling_df)

train_end = int(n * 0.70)
validation_end = int(n * 0.85)

X_train = X.iloc[:train_end].copy()
y_train = y.iloc[:train_end].copy()

X_val = X.iloc[train_end:validation_end].copy()
y_val = y.iloc[train_end:validation_end].copy()

X_test = X.iloc[validation_end:].copy()
y_test = y.iloc[validation_end:].copy()

assert len(X_train) + len(X_val) + len(X_test) == n
assert X_train.index.max() < X_val.index.min()
assert X_val.index.max() < X_test.index.min()

assert X_train.index.equals(y_train.index)
assert X_val.index.equals(y_val.index)
assert X_test.index.equals(y_test.index)

print("Chronological split completed successfully.")
print(f"Total observations: {n}")
print(f"Train: {len(X_train)}")
print(f"Validation: {len(X_val)}")
print(f"Test: {len(X_test)}")

print("\nDate ranges:")
print(f"Train:      {X_train.index.min()} -> {X_train.index.max()}")
print(f"Validation: {X_val.index.min()} -> {X_val.index.max()}")
print(f"Test:       {X_test.index.min()} -> {X_test.index.max()}")
```

    Chronological split completed successfully.
    Total observations: 2015
    Train: 1410
    Validation: 302
    Test: 303
    
    Date ranges:
    Train:      2024-01-08 00:00:00-05:00 -> 2024-03-06 17:00:00-05:00
    Validation: 2024-03-06 18:00:00-05:00 -> 2024-03-19 08:00:00-04:00
    Test:       2024-03-19 09:00:00-04:00 -> 2024-03-31 23:00:00-04:00
    

# مقایسه چند خانواده مدل

##  (Baseline Models) ارزیابی مدل‌های پایه


```python
# 2. Baseline Models Evaluation on Validation Set

import pandas as pd
from sklearn.metrics import mean_absolute_error, mean_squared_error, r2_score

# Baseline predictions
baseline_predictions = {
    "Training Mean": pd.Series(
        y_train.mean(),
        index=y_val.index
    ),
    "Persistence (lag_1)": X_val["lag_1"],
    "Daily Seasonal Naive (lag_24)": X_val["lag_24"],
    "Weekly Seasonal Naive (lag_168)": X_val["lag_168"],
}

# Evaluate baselines
baseline_results = []

for model_name, predictions in baseline_predictions.items():

    mae = mean_absolute_error(y_val, predictions)

    rmse = mean_squared_error(
        y_val,
        predictions
    ) ** 0.5

    r2 = r2_score(y_val, predictions)

    baseline_results.append({
        "Model": model_name,
        "MAE": mae,
        "RMSE": rmse,
        "R2": r2
    })

baseline_results_df = pd.DataFrame(baseline_results)

baseline_results_df = baseline_results_df.sort_values(
    by="MAE"
).reset_index(drop=True)

print("Baseline Performance on Validation Set:")
display(baseline_results_df.round(3))
```

    Baseline Performance on Validation Set:
    


<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Model</th>
      <th>MAE</th>
      <th>RMSE</th>
      <th>R2</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>Weekly Seasonal Naive (lag_168)</td>
      <td>691.974</td>
      <td>1000.413</td>
      <td>0.873</td>
    </tr>
    <tr>
      <th>1</th>
      <td>Persistence (lag_1)</td>
      <td>758.497</td>
      <td>1008.354</td>
      <td>0.871</td>
    </tr>
    <tr>
      <th>2</th>
      <td>Daily Seasonal Naive (lag_24)</td>
      <td>1056.305</td>
      <td>1650.305</td>
      <td>0.656</td>
    </tr>
    <tr>
      <th>3</th>
      <td>Training Mean</td>
      <td>2523.315</td>
      <td>2886.325</td>
      <td>-0.054</td>
    </tr>
  </tbody>
</table>
</div>


## Ridge  آموزش و ارزیابی مدل


```python
# 3. Ridge Regression: Training and Validation

from sklearn.pipeline import Pipeline
from sklearn.preprocessing import StandardScaler
from sklearn.linear_model import Ridge
from sklearn.metrics import mean_absolute_error, mean_squared_error, r2_score

ridge_model = Pipeline([
    ("scaler", StandardScaler()),
    ("model", Ridge(alpha=1.0))
])

# Train only on Train
ridge_model.fit(X_train, y_train)

# Predict on Validation
ridge_predictions = ridge_model.predict(X_val)

# Evaluate
ridge_mae = mean_absolute_error(y_val, ridge_predictions)
ridge_rmse = mean_squared_error(y_val, ridge_predictions) ** 0.5
ridge_r2 = r2_score(y_val, ridge_predictions)

ridge_results = pd.DataFrame([{
    "Model": "Ridge",
    "MAE": ridge_mae,
    "RMSE": ridge_rmse,
    "R2": ridge_r2
}])

print("Ridge Performance on Validation Set:")
display(ridge_results.round(3))
```

    Ridge Performance on Validation Set:
    


<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Model</th>
      <th>MAE</th>
      <th>RMSE</th>
      <th>R2</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>Ridge</td>
      <td>438.127</td>
      <td>592.945</td>
      <td>0.956</td>
    </tr>
  </tbody>
</table>
</div>


## Decision tree آموزش و ارزیابی مدل


```python
# 4. Decision Tree: Training and Validation

from sklearn.tree import DecisionTreeRegressor
from sklearn.metrics import mean_absolute_error, mean_squared_error, r2_score

tree_model = DecisionTreeRegressor(
    random_state=42
)

tree_model.fit(X_train, y_train)

tree_predictions = tree_model.predict(X_val)

tree_results = pd.DataFrame([{
    "Model": "Decision Tree",
    "MAE": mean_absolute_error(y_val, tree_predictions),
    "RMSE": mean_squared_error(y_val, tree_predictions) ** 0.5,
    "R2": r2_score(y_val, tree_predictions)
}])

print("Decision Tree Performance on Validation Set:")
display(tree_results.round(3))
```

    Decision Tree Performance on Validation Set:
    


<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Model</th>
      <th>MAE</th>
      <th>RMSE</th>
      <th>R2</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>Decision Tree</td>
      <td>596.586</td>
      <td>841.532</td>
      <td>0.91</td>
    </tr>
  </tbody>
</table>
</div>


## Random Forest آموزش و ارزیابی مدل 


```python
# 5. Random Forest: Training and Validation

from sklearn.ensemble import RandomForestRegressor
from sklearn.metrics import mean_absolute_error, mean_squared_error, r2_score

rf_model = RandomForestRegressor(
    n_estimators=100,
    random_state=42,
    n_jobs=-1
)

rf_model.fit(X_train, y_train)

rf_predictions = rf_model.predict(X_val)

rf_results = pd.DataFrame([{
    "Model": "Random Forest",
    "MAE": mean_absolute_error(y_val, rf_predictions),
    "RMSE": mean_squared_error(y_val, rf_predictions) ** 0.5,
    "R2": r2_score(y_val, rf_predictions)
}])

print("Random Forest Performance on Validation Set:")
display(rf_results.round(3))
```

    Random Forest Performance on Validation Set:
    


<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Model</th>
      <th>MAE</th>
      <th>RMSE</th>
      <th>R2</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>Random Forest</td>
      <td>489.884</td>
      <td>712.006</td>
      <td>0.936</td>
    </tr>
  </tbody>
</table>
</div>


##  HistGradientBoostin آموزش و ارزیابی مدل 


```python
# Training and Evaluation of HistGradientBoosting

from sklearn.ensemble import HistGradientBoostingRegressor
from sklearn.metrics import mean_absolute_error, mean_squared_error, r2_score

hgb_model = HistGradientBoostingRegressor(
    random_state=42
)

hgb_model.fit(X_train, y_train)

hgb_predictions = hgb_model.predict(X_val)

hgb_results = pd.DataFrame([{
    "Model": "HistGradientBoosting",
    "MAE": mean_absolute_error(y_val, hgb_predictions),
    "RMSE": mean_squared_error(y_val, hgb_predictions) ** 0.5,
    "R2": r2_score(y_val, hgb_predictions)
}])

print("HistGradientBoosting Performance on Validation Set:")
display(hgb_results.round(3))
```

    C:\Users\Asus\anaconda3\Lib\site-packages\joblib\externals\loky\backend\context.py:136: UserWarning: Could not find the number of physical cores for the following reason:
    [WinError 2] The system cannot find the file specified
    Returning the number of logical cores instead. You can silence this warning by setting LOKY_MAX_CPU_COUNT to the number of cores you want to use.
      warnings.warn(
      File "C:\Users\Asus\anaconda3\Lib\site-packages\joblib\externals\loky\backend\context.py", line 257, in _count_physical_cores
        cpu_info = subprocess.run(
                   ^^^^^^^^^^^^^^^
      File "C:\Users\Asus\anaconda3\Lib\subprocess.py", line 548, in run
        with Popen(*popenargs, **kwargs) as process:
             ^^^^^^^^^^^^^^^^^^^^^^^^^^^
      File "C:\Users\Asus\anaconda3\Lib\subprocess.py", line 1026, in __init__
        self._execute_child(args, executable, preexec_fn, close_fds,
      File "C:\Users\Asus\anaconda3\Lib\subprocess.py", line 1538, in _execute_child
        hp, ht, pid, tid = _winapi.CreateProcess(executable, args,
                           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    

    HistGradientBoosting Performance on Validation Set:
    


<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Model</th>
      <th>MAE</th>
      <th>RMSE</th>
      <th>R2</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>HistGradientBoosting</td>
      <td>432.896</td>
      <td>635.324</td>
      <td>0.949</td>
    </tr>
  </tbody>
</table>
</div>


## ساخت جدول جامع مقایسه


```python

# Initial Benchmark: Baselines and Main Models

# Combine the already calculated validation results
benchmark_results = pd.concat(
    [
        baseline_results_df,
        ridge_results,
        tree_results,
        rf_results,
        hgb_results
    ],
    ignore_index=True
)

# Sort models by MAE
benchmark_results = (
    benchmark_results
    .sort_values("MAE")
    .reset_index(drop=True)
)

# Display the complete benchmark table
display(benchmark_results.round(3))

```


<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Model</th>
      <th>MAE</th>
      <th>RMSE</th>
      <th>R2</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>HistGradientBoosting</td>
      <td>432.896</td>
      <td>635.324</td>
      <td>0.949</td>
    </tr>
    <tr>
      <th>1</th>
      <td>Ridge</td>
      <td>438.127</td>
      <td>592.945</td>
      <td>0.956</td>
    </tr>
    <tr>
      <th>2</th>
      <td>Random Forest</td>
      <td>489.884</td>
      <td>712.006</td>
      <td>0.936</td>
    </tr>
    <tr>
      <th>3</th>
      <td>Decision Tree</td>
      <td>596.586</td>
      <td>841.532</td>
      <td>0.910</td>
    </tr>
    <tr>
      <th>4</th>
      <td>Weekly Seasonal Naive (lag_168)</td>
      <td>691.974</td>
      <td>1000.413</td>
      <td>0.873</td>
    </tr>
    <tr>
      <th>5</th>
      <td>Persistence (lag_1)</td>
      <td>758.497</td>
      <td>1008.354</td>
      <td>0.871</td>
    </tr>
    <tr>
      <th>6</th>
      <td>Daily Seasonal Naive (lag_24)</td>
      <td>1056.305</td>
      <td>1650.305</td>
      <td>0.656</td>
    </tr>
    <tr>
      <th>7</th>
      <td>Training Mean</td>
      <td>2523.315</td>
      <td>2886.325</td>
      <td>-0.054</td>
    </tr>
  </tbody>
</table>
</div>


#  تنظیم ابرپارامترها

## آماده‌سازی اعتبارسنجی زمانی


```python

from sklearn.model_selection import TimeSeriesSplit

# Time-based cross-validation using training data only
tscv = TimeSeriesSplit(n_splits=5)

# Inspect the temporal folds
for fold, (train_idx, val_idx) in enumerate(tscv.split(X_train), start=1):
    print(f"Fold {fold}")
    print(f"  Training observations: {len(train_idx)}")
    print(f"  Validation observations: {len(val_idx)}")
    print(f"  Training period: {X_train.index[train_idx[0]]} -> {X_train.index[train_idx[-1]]}")
    print(f"  Validation period: {X_train.index[val_idx[0]]} -> {X_train.index[val_idx[-1]]}")
    print("-" * 70)

```

    Fold 1
      Training observations: 235
      Validation observations: 235
      Training period: 2024-01-08 00:00:00-05:00 -> 2024-01-17 18:00:00-05:00
      Validation period: 2024-01-17 19:00:00-05:00 -> 2024-01-27 13:00:00-05:00
    ----------------------------------------------------------------------
    Fold 2
      Training observations: 470
      Validation observations: 235
      Training period: 2024-01-08 00:00:00-05:00 -> 2024-01-27 13:00:00-05:00
      Validation period: 2024-01-27 14:00:00-05:00 -> 2024-02-06 08:00:00-05:00
    ----------------------------------------------------------------------
    Fold 3
      Training observations: 705
      Validation observations: 235
      Training period: 2024-01-08 00:00:00-05:00 -> 2024-02-06 08:00:00-05:00
      Validation period: 2024-02-06 09:00:00-05:00 -> 2024-02-16 03:00:00-05:00
    ----------------------------------------------------------------------
    Fold 4
      Training observations: 940
      Validation observations: 235
      Training period: 2024-01-08 00:00:00-05:00 -> 2024-02-16 03:00:00-05:00
      Validation period: 2024-02-16 04:00:00-05:00 -> 2024-02-25 22:00:00-05:00
    ----------------------------------------------------------------------
    Fold 5
      Training observations: 1175
      Validation observations: 235
      Training period: 2024-01-08 00:00:00-05:00 -> 2024-02-25 22:00:00-05:00
      Validation period: 2024-02-25 23:00:00-05:00 -> 2024-03-06 17:00:00-05:00
    ----------------------------------------------------------------------
    

## Ridge تنظیم مدل 


```python

from sklearn.pipeline import Pipeline
from sklearn.preprocessing import StandardScaler
from sklearn.linear_model import Ridge
from sklearn.model_selection import GridSearchCV

ridge_pipeline = Pipeline([
    ("scaler", StandardScaler()),
    ("model", Ridge())
])

ridge_param_grid = {
    "model__alpha": [0.01, 0.1, 1, 10, 100, 1000]
}

ridge_search = GridSearchCV(
    estimator=ridge_pipeline,
    param_grid=ridge_param_grid,
    scoring="neg_mean_absolute_error",
    cv=tscv,
    n_jobs=-1,
    return_train_score=True
)

ridge_search.fit(X_train, y_train)

print("Best Ridge Parameters:")
print(ridge_search.best_params_)

print("\nBest Mean CV MAE:")
print(-ridge_search.best_score_)

```

    Best Ridge Parameters:
    {'model__alpha': 10}
    
    Best Mean CV MAE:
    459.4359002874523
    

##  Decision Tree تنظیم مدل 


```python

from sklearn.tree import DecisionTreeRegressor
from sklearn.model_selection import GridSearchCV

tree_model = DecisionTreeRegressor(random_state=42)

tree_param_grid = {
    "max_depth": [3, 5, 10, 15, None],
    "min_samples_split": [2, 5, 10],
    "min_samples_leaf": [1, 2, 5]
}

tree_search = GridSearchCV(
    estimator=tree_model,
    param_grid=tree_param_grid,
    scoring="neg_mean_absolute_error",
    cv=tscv,
    n_jobs=-1,
    return_train_score=True
)

tree_search.fit(X_train, y_train)

print("Best Decision Tree Parameters:")
print(tree_search.best_params_)

print("\nBest Mean CV MAE:")
print(-tree_search.best_score_)

```

    Best Decision Tree Parameters:
    {'max_depth': 15, 'min_samples_leaf': 5, 'min_samples_split': 2}
    
    Best Mean CV MAE:
    433.64938601823707
    

##  Random Forest تنظیم مدل 


```python

from sklearn.ensemble import RandomForestRegressor
from sklearn.model_selection import GridSearchCV

rf_model = RandomForestRegressor(
    random_state=42,
    n_jobs=-1
)

rf_param_grid = {
    "n_estimators": [100, 200],
    "max_depth": [10, 20, None],
    "min_samples_split": [2, 5],
    "min_samples_leaf": [1, 2]
}

rf_search = GridSearchCV(
    estimator=rf_model,
    param_grid=rf_param_grid,
    scoring="neg_mean_absolute_error",
    cv=tscv,
    n_jobs=-1,
    return_train_score=True
)

rf_search.fit(X_train, y_train)

print("Best Random Forest Parameters:")
print(rf_search.best_params_)

print("\nBest Mean CV MAE:")
print(-rf_search.best_score_)

```

    Best Random Forest Parameters:
    {'max_depth': 20, 'min_samples_leaf': 1, 'min_samples_split': 2, 'n_estimators': 200}
    
    Best Mean CV MAE:
    333.8358618131796
    

## HistGradientBoosting تنظیم مدل 


```python

from sklearn.ensemble import HistGradientBoostingRegressor
from sklearn.model_selection import GridSearchCV

hgb_model = HistGradientBoostingRegressor(
    random_state=42
)

hgb_param_grid = {
    "learning_rate": [0.03, 0.05, 0.1],
    "max_iter": [100, 200],
    "max_leaf_nodes": [15, 31],
    "l2_regularization": [0.0, 1.0]
}

hgb_search = GridSearchCV(
    estimator=hgb_model,
    param_grid=hgb_param_grid,
    scoring="neg_mean_absolute_error",
    cv=tscv,
    n_jobs=-1,
    return_train_score=True
)

hgb_search.fit(X_train, y_train)

print("Best HistGradientBoosting Parameters:")
print(hgb_search.best_params_)

print("\nBest Mean CV MAE:")
print(-hgb_search.best_score_)

```

    Best HistGradientBoosting Parameters:
    {'l2_regularization': 0.0, 'learning_rate': 0.03, 'max_iter': 200, 'max_leaf_nodes': 31}
    
    Best Mean CV MAE:
    317.7842306293711
    

# اصلی Validation  ارزیابی مدل های تنظیم شده روی 


```python
# Evaluation of four tuned models on the validation set and their comparison using MAE, RMSE, and R² metrics.
from sklearn.metrics import mean_absolute_error, mean_squared_error, r2_score
import pandas as pd

tuned_models = {
    "Ridge (Tuned)": ridge_search.best_estimator_,
    "Decision Tree (Tuned)": tree_search.best_estimator_,
    "Random Forest (Tuned)": rf_search.best_estimator_,
    "HistGradientBoosting (Tuned)": hgb_search.best_estimator_
}

tuned_validation_results = []

for name, model in tuned_models.items():
    predictions = model.predict(X_val)

    tuned_validation_results.append({
        "Model": name,
        "MAE": mean_absolute_error(y_val, predictions),
        "RMSE": mean_squared_error(y_val, predictions) ** 0.5,
        "R2": r2_score(y_val, predictions)
    })

tuned_validation_df = pd.DataFrame(tuned_validation_results)

tuned_validation_df = (
    tuned_validation_df
    .sort_values("MAE")
    .reset_index(drop=True)
)

display(tuned_validation_df.round(3))

```


<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Model</th>
      <th>MAE</th>
      <th>RMSE</th>
      <th>R2</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>HistGradientBoosting (Tuned)</td>
      <td>433.872</td>
      <td>632.846</td>
      <td>0.949</td>
    </tr>
    <tr>
      <th>1</th>
      <td>Ridge (Tuned)</td>
      <td>451.176</td>
      <td>614.110</td>
      <td>0.952</td>
    </tr>
    <tr>
      <th>2</th>
      <td>Random Forest (Tuned)</td>
      <td>486.964</td>
      <td>702.413</td>
      <td>0.938</td>
    </tr>
    <tr>
      <th>3</th>
      <td>Decision Tree (Tuned)</td>
      <td>626.267</td>
      <td>886.981</td>
      <td>0.901</td>
    </tr>
  </tbody>
</table>
</div>


# زمانی Fold تحلیل پایداری مدل ها در پنج 

### Fold استخراج نتایج پنج 


```python

import pandas as pd

search_objects = {
    "Ridge": ridge_search,
    "Decision Tree": tree_search,
    "Random Forest": rf_search,
    "HistGradientBoosting": hgb_search
}

stability_results = []

for model_name, search in search_objects.items():
    best_index = search.best_index_
    
    fold_maes = [
        -search.cv_results_[f"split{i}_test_score"][best_index]
        for i in range(5)
    ]

    stability_results.append({
        "Model": model_name,
        "Fold 1 MAE": fold_maes[0],
        "Fold 2 MAE": fold_maes[1],
        "Fold 3 MAE": fold_maes[2],
        "Fold 4 MAE": fold_maes[3],
        "Fold 5 MAE": fold_maes[4],
        "Mean CV MAE": sum(fold_maes) / len(fold_maes),
        "Std CV MAE": pd.Series(fold_maes).std()
    })

stability_df = pd.DataFrame(stability_results)

display(stability_df.round(3))

```


<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Model</th>
      <th>Fold 1 MAE</th>
      <th>Fold 2 MAE</th>
      <th>Fold 3 MAE</th>
      <th>Fold 4 MAE</th>
      <th>Fold 5 MAE</th>
      <th>Mean CV MAE</th>
      <th>Std CV MAE</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>Ridge</td>
      <td>584.725</td>
      <td>445.732</td>
      <td>433.521</td>
      <td>376.113</td>
      <td>457.089</td>
      <td>459.436</td>
      <td>76.656</td>
    </tr>
    <tr>
      <th>1</th>
      <td>Decision Tree</td>
      <td>427.169</td>
      <td>337.624</td>
      <td>472.436</td>
      <td>461.357</td>
      <td>469.660</td>
      <td>433.649</td>
      <td>56.639</td>
    </tr>
    <tr>
      <th>2</th>
      <td>Random Forest</td>
      <td>329.587</td>
      <td>251.147</td>
      <td>371.528</td>
      <td>314.712</td>
      <td>402.205</td>
      <td>333.836</td>
      <td>57.698</td>
    </tr>
    <tr>
      <th>3</th>
      <td>HistGradientBoosting</td>
      <td>343.458</td>
      <td>234.619</td>
      <td>360.616</td>
      <td>280.129</td>
      <td>370.099</td>
      <td>317.784</td>
      <td>58.235</td>
    </tr>
  </tbody>
</table>
</div>


### مقایسه‌ی عملکرد مدل‌ها در پنج بازه‌ی زمانی (Fold)


```python

# Step 2: Compare all models across the five temporal folds

fold_mae_results = {}

for model_name, search in search_objects.items():
    best_index = search.best_index_

    fold_maes = [
        -search.cv_results_[f"split{i}_test_score"][best_index]
        for i in range(5)
    ]

    fold_mae_results[model_name] = fold_maes

fold_mae_df = pd.DataFrame(
    fold_mae_results,
    index=[f"Fold {i}" for i in range(1, 6)]
)

print("MAE of all models in each temporal fold:")
display(fold_mae_df.round(3))

# Compare every model with HistGradientBoosting
reference_model = "HistGradientBoosting"

comparison_results = {}

for model_name in fold_mae_df.columns:
    if model_name != reference_model:
        comparison_results[f"{model_name} - HGB"] = (
            fold_mae_df[model_name] - fold_mae_df[reference_model]
        )

comparison_df = pd.DataFrame(comparison_results)

print("Fold-by-fold MAE differences compared with HistGradientBoosting:")
display(comparison_df.round(3))

# Count folds in which HistGradientBoosting had lower MAE
print("Number of folds where HistGradientBoosting had lower MAE:")

for model_name in comparison_df.columns:
    better_folds = (comparison_df[model_name] > 0).sum()

    print(
        f"{model_name}: "
        f"HistGradientBoosting was better in {better_folds} out of 5 folds"
    )

```

    MAE of all models in each temporal fold:
    


<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Ridge</th>
      <th>Decision Tree</th>
      <th>Random Forest</th>
      <th>HistGradientBoosting</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>Fold 1</th>
      <td>584.725</td>
      <td>427.169</td>
      <td>329.587</td>
      <td>343.458</td>
    </tr>
    <tr>
      <th>Fold 2</th>
      <td>445.732</td>
      <td>337.624</td>
      <td>251.147</td>
      <td>234.619</td>
    </tr>
    <tr>
      <th>Fold 3</th>
      <td>433.521</td>
      <td>472.436</td>
      <td>371.528</td>
      <td>360.616</td>
    </tr>
    <tr>
      <th>Fold 4</th>
      <td>376.113</td>
      <td>461.357</td>
      <td>314.712</td>
      <td>280.129</td>
    </tr>
    <tr>
      <th>Fold 5</th>
      <td>457.089</td>
      <td>469.660</td>
      <td>402.205</td>
      <td>370.099</td>
    </tr>
  </tbody>
</table>
</div>


    Fold-by-fold MAE differences compared with HistGradientBoosting:
    


<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Ridge - HGB</th>
      <th>Decision Tree - HGB</th>
      <th>Random Forest - HGB</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>Fold 1</th>
      <td>241.266</td>
      <td>83.711</td>
      <td>-13.871</td>
    </tr>
    <tr>
      <th>Fold 2</th>
      <td>211.114</td>
      <td>103.006</td>
      <td>16.528</td>
    </tr>
    <tr>
      <th>Fold 3</th>
      <td>72.904</td>
      <td>111.820</td>
      <td>10.912</td>
    </tr>
    <tr>
      <th>Fold 4</th>
      <td>95.985</td>
      <td>181.228</td>
      <td>34.584</td>
    </tr>
    <tr>
      <th>Fold 5</th>
      <td>86.990</td>
      <td>99.561</td>
      <td>32.106</td>
    </tr>
  </tbody>
</table>
</div>


    Number of folds where HistGradientBoosting had lower MAE:
    Ridge - HGB: HistGradientBoosting was better in 5 out of 5 folds
    Decision Tree - HGB: HistGradientBoosting was better in 5 out of 5 folds
    Random Forest - HGB: HistGradientBoosting was better in 4 out of 5 folds
    

## تحلیل و ارزیابی عملکرد مدل‌ها در گروه‌های زمانی

## آماده‌سازی جدول پیش‌بینی‌ها


```python

import pandas as pd

hourly_error_df = pd.DataFrame(index=X_val.index)

hourly_error_df["actual"] = y_val

for name, model in tuned_models.items():
    hourly_error_df[name] = model.predict(X_val)

display(hourly_error_df.head())

```


<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>actual</th>
      <th>Ridge (Tuned)</th>
      <th>Decision Tree (Tuned)</th>
      <th>Random Forest (Tuned)</th>
      <th>HistGradientBoosting (Tuned)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>2024-03-06 18:00:00-05:00</th>
      <td>11671</td>
      <td>9936.764643</td>
      <td>10434.857143</td>
      <td>10297.645</td>
      <td>9619.899008</td>
    </tr>
    <tr>
      <th>2024-03-06 19:00:00-05:00</th>
      <td>10963</td>
      <td>9631.982200</td>
      <td>8785.857143</td>
      <td>9072.140</td>
      <td>8648.175097</td>
    </tr>
    <tr>
      <th>2024-03-06 20:00:00-05:00</th>
      <td>8792</td>
      <td>8860.972470</td>
      <td>8785.857143</td>
      <td>8848.785</td>
      <td>8269.711104</td>
    </tr>
    <tr>
      <th>2024-03-06 21:00:00-05:00</th>
      <td>9017</td>
      <td>7672.566965</td>
      <td>8549.400000</td>
      <td>8025.415</td>
      <td>8668.433104</td>
    </tr>
    <tr>
      <th>2024-03-06 22:00:00-05:00</th>
      <td>7541</td>
      <td>8065.114403</td>
      <td>8785.857143</td>
      <td>7853.385</td>
      <td>8564.483850</td>
    </tr>
  </tbody>
</table>
</div>


## تحلیل عملکرد مدل‌ها بر اساس ساعات شبانه‌روز


```python

from sklearn.metrics import mean_absolute_error, mean_squared_error, r2_score

hourly_metrics = []

for hour, group in hourly_error_df.groupby(hourly_error_df.index.hour):
    for model_name in tuned_models:
        actual = group["actual"]
        predicted = group[model_name]

        hourly_metrics.append({
            "Hour": hour,
            "Model": model_name,
            "MAE": mean_absolute_error(actual, predicted),
            "RMSE": mean_squared_error(actual, predicted) ** 0.5,
            "R2": (
                r2_score(actual, predicted)
                if len(actual) >= 2 and actual.nunique() > 1
                else float("nan")
            ),
            "Number of observations": len(group)
        })

hourly_metrics_df = pd.DataFrame(hourly_metrics)

display(hourly_metrics_df.round(3))

```


<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Hour</th>
      <th>Model</th>
      <th>MAE</th>
      <th>RMSE</th>
      <th>R2</th>
      <th>Number of observations</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>0</td>
      <td>Ridge (Tuned)</td>
      <td>451.102</td>
      <td>524.012</td>
      <td>0.949</td>
      <td>13</td>
    </tr>
    <tr>
      <th>1</th>
      <td>0</td>
      <td>Decision Tree (Tuned)</td>
      <td>817.770</td>
      <td>997.694</td>
      <td>0.815</td>
      <td>13</td>
    </tr>
    <tr>
      <th>2</th>
      <td>0</td>
      <td>Random Forest (Tuned)</td>
      <td>875.826</td>
      <td>1060.240</td>
      <td>0.791</td>
      <td>13</td>
    </tr>
    <tr>
      <th>3</th>
      <td>0</td>
      <td>HistGradientBoosting (Tuned)</td>
      <td>792.846</td>
      <td>1035.060</td>
      <td>0.801</td>
      <td>13</td>
    </tr>
    <tr>
      <th>4</th>
      <td>1</td>
      <td>Ridge (Tuned)</td>
      <td>401.194</td>
      <td>447.553</td>
      <td>0.954</td>
      <td>13</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>91</th>
      <td>22</td>
      <td>HistGradientBoosting (Tuned)</td>
      <td>664.541</td>
      <td>736.658</td>
      <td>0.856</td>
      <td>13</td>
    </tr>
    <tr>
      <th>92</th>
      <td>23</td>
      <td>Ridge (Tuned)</td>
      <td>1023.829</td>
      <td>1232.080</td>
      <td>0.710</td>
      <td>13</td>
    </tr>
    <tr>
      <th>93</th>
      <td>23</td>
      <td>Decision Tree (Tuned)</td>
      <td>1149.339</td>
      <td>1413.118</td>
      <td>0.619</td>
      <td>13</td>
    </tr>
    <tr>
      <th>94</th>
      <td>23</td>
      <td>Random Forest (Tuned)</td>
      <td>1013.527</td>
      <td>1320.072</td>
      <td>0.667</td>
      <td>13</td>
    </tr>
    <tr>
      <th>95</th>
      <td>23</td>
      <td>HistGradientBoosting (Tuned)</td>
      <td>989.082</td>
      <td>1312.751</td>
      <td>0.671</td>
      <td>13</td>
    </tr>
  </tbody>
</table>
<p>96 rows × 6 columns</p>
</div>


## مقایسه روزهای کاری و آخر هفته


```python
from sklearn.metrics import mean_absolute_error, mean_squared_error, r2_score
import pandas as pd

# Separate weekdays and weekends
hourly_error_df["day_type"] = [
    "Weekend" if timestamp.dayofweek >= 5 else "Weekday"
    for timestamp in hourly_error_df.index
]

# Calculate metrics for each model
day_type_metrics = []

for day_type, group in hourly_error_df.groupby("day_type"):
    for model_name in tuned_models:
        actual = group["actual"]
        predicted = group[model_name]

        day_type_metrics.append({
            "Day Type": day_type,
            "Model": model_name,
            "MAE": mean_absolute_error(actual, predicted),
            "RMSE": mean_squared_error(actual, predicted) ** 0.5,
            "R2": r2_score(actual, predicted),
            "Number of observations": len(group)
        })

day_type_metrics_df = pd.DataFrame(day_type_metrics)

display(day_type_metrics_df.round(3))
```


<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Day Type</th>
      <th>Model</th>
      <th>MAE</th>
      <th>RMSE</th>
      <th>R2</th>
      <th>Number of observations</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>Weekday</td>
      <td>Ridge (Tuned)</td>
      <td>473.406</td>
      <td>648.229</td>
      <td>0.951</td>
      <td>207</td>
    </tr>
    <tr>
      <th>1</th>
      <td>Weekday</td>
      <td>Decision Tree (Tuned)</td>
      <td>577.687</td>
      <td>831.645</td>
      <td>0.919</td>
      <td>207</td>
    </tr>
    <tr>
      <th>2</th>
      <td>Weekday</td>
      <td>Random Forest (Tuned)</td>
      <td>458.852</td>
      <td>689.636</td>
      <td>0.944</td>
      <td>207</td>
    </tr>
    <tr>
      <th>3</th>
      <td>Weekday</td>
      <td>HistGradientBoosting (Tuned)</td>
      <td>403.788</td>
      <td>614.242</td>
      <td>0.956</td>
      <td>207</td>
    </tr>
    <tr>
      <th>4</th>
      <td>Weekend</td>
      <td>Ridge (Tuned)</td>
      <td>402.739</td>
      <td>532.246</td>
      <td>0.956</td>
      <td>95</td>
    </tr>
    <tr>
      <th>5</th>
      <td>Weekend</td>
      <td>Decision Tree (Tuned)</td>
      <td>732.120</td>
      <td>996.974</td>
      <td>0.846</td>
      <td>95</td>
    </tr>
    <tr>
      <th>6</th>
      <td>Weekend</td>
      <td>Random Forest (Tuned)</td>
      <td>548.220</td>
      <td>729.478</td>
      <td>0.918</td>
      <td>95</td>
    </tr>
    <tr>
      <th>7</th>
      <td>Weekend</td>
      <td>HistGradientBoosting (Tuned)</td>
      <td>499.422</td>
      <td>671.599</td>
      <td>0.930</td>
      <td>95</td>
    </tr>
  </tbody>
</table>
</div>


## بررسی ساختار داده‌های موجود


```python
print("Shape:", hourly_error_df.shape)

print("\nColumns:")
print(hourly_error_df.columns.tolist())

print("\nFirst rows:")
display(hourly_error_df.head())

print("\nIndex information:")
print(hourly_error_df.index)
```

    Shape: (302, 6)
    
    Columns:
    ['actual', 'Ridge (Tuned)', 'Decision Tree (Tuned)', 'Random Forest (Tuned)', 'HistGradientBoosting (Tuned)', 'day_type']
    
    First rows:
    


<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>actual</th>
      <th>Ridge (Tuned)</th>
      <th>Decision Tree (Tuned)</th>
      <th>Random Forest (Tuned)</th>
      <th>HistGradientBoosting (Tuned)</th>
      <th>day_type</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>2024-03-06 18:00:00-05:00</th>
      <td>11671</td>
      <td>9936.764643</td>
      <td>10434.857143</td>
      <td>10297.645</td>
      <td>9619.899008</td>
      <td>Weekday</td>
    </tr>
    <tr>
      <th>2024-03-06 19:00:00-05:00</th>
      <td>10963</td>
      <td>9631.982200</td>
      <td>8785.857143</td>
      <td>9072.140</td>
      <td>8648.175097</td>
      <td>Weekday</td>
    </tr>
    <tr>
      <th>2024-03-06 20:00:00-05:00</th>
      <td>8792</td>
      <td>8860.972470</td>
      <td>8785.857143</td>
      <td>8848.785</td>
      <td>8269.711104</td>
      <td>Weekday</td>
    </tr>
    <tr>
      <th>2024-03-06 21:00:00-05:00</th>
      <td>9017</td>
      <td>7672.566965</td>
      <td>8549.400000</td>
      <td>8025.415</td>
      <td>8668.433104</td>
      <td>Weekday</td>
    </tr>
    <tr>
      <th>2024-03-06 22:00:00-05:00</th>
      <td>7541</td>
      <td>8065.114403</td>
      <td>8785.857143</td>
      <td>7853.385</td>
      <td>8564.483850</td>
      <td>Weekday</td>
    </tr>
  </tbody>
</table>
</div>


    
    Index information:
    DatetimeIndex(['2024-03-06 18:00:00-05:00', '2024-03-06 19:00:00-05:00',
                   '2024-03-06 20:00:00-05:00', '2024-03-06 21:00:00-05:00',
                   '2024-03-06 22:00:00-05:00', '2024-03-06 23:00:00-05:00',
                   '2024-03-07 00:00:00-05:00', '2024-03-07 01:00:00-05:00',
                   '2024-03-07 02:00:00-05:00', '2024-03-07 03:00:00-05:00',
                   ...
                   '2024-03-18 23:00:00-04:00', '2024-03-19 00:00:00-04:00',
                   '2024-03-19 01:00:00-04:00', '2024-03-19 02:00:00-04:00',
                   '2024-03-19 03:00:00-04:00', '2024-03-19 04:00:00-04:00',
                   '2024-03-19 05:00:00-04:00', '2024-03-19 06:00:00-04:00',
                   '2024-03-19 07:00:00-04:00', '2024-03-19 08:00:00-04:00'],
                  dtype='datetime64[ns, America/New_York]', length=302, freq=None)
    

## تحلیل چهار بازه زمانی


```python
import numpy as np
import pandas as pd
from sklearn.metrics import mean_absolute_error, mean_squared_error, r2_score

# Check that Validation observations are in chronological order.
assert hourly_error_df.index.is_monotonic_increasing

# Divide the Validation period into four consecutive time blocks.
validation_blocks = np.array_split(
    np.arange(len(hourly_error_df)),
    4
)

temporal_block_results = []

for block_number, positions in enumerate(validation_blocks, start=1):
    block_data = hourly_error_df.iloc[positions]

    actual = block_data["actual"]

    for model_name in tuned_models:
        predicted = block_data[model_name]

        temporal_block_results.append({
            "Time Block": f"Block {block_number}",
            "Start": block_data.index.min(),
            "End": block_data.index.max(),
            "Model": model_name,
            "MAE": mean_absolute_error(actual, predicted),
            "RMSE": np.sqrt(mean_squared_error(actual, predicted)),
            "R2": (
                r2_score(actual, predicted)
                if actual.nunique() > 1
                else np.nan
            ),
            "Observations": len(block_data)
        })

temporal_block_metrics_df = pd.DataFrame(temporal_block_results)

display(temporal_block_metrics_df.round(3))
```


<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Time Block</th>
      <th>Start</th>
      <th>End</th>
      <th>Model</th>
      <th>MAE</th>
      <th>RMSE</th>
      <th>R2</th>
      <th>Observations</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>Block 1</td>
      <td>2024-03-06 18:00:00-05:00</td>
      <td>2024-03-09 21:00:00-05:00</td>
      <td>Ridge (Tuned)</td>
      <td>447.012</td>
      <td>621.305</td>
      <td>0.957</td>
      <td>76</td>
    </tr>
    <tr>
      <th>1</th>
      <td>Block 1</td>
      <td>2024-03-06 18:00:00-05:00</td>
      <td>2024-03-09 21:00:00-05:00</td>
      <td>Decision Tree (Tuned)</td>
      <td>558.125</td>
      <td>819.457</td>
      <td>0.925</td>
      <td>76</td>
    </tr>
    <tr>
      <th>2</th>
      <td>Block 1</td>
      <td>2024-03-06 18:00:00-05:00</td>
      <td>2024-03-09 21:00:00-05:00</td>
      <td>Random Forest (Tuned)</td>
      <td>411.310</td>
      <td>609.208</td>
      <td>0.958</td>
      <td>76</td>
    </tr>
    <tr>
      <th>3</th>
      <td>Block 1</td>
      <td>2024-03-06 18:00:00-05:00</td>
      <td>2024-03-09 21:00:00-05:00</td>
      <td>HistGradientBoosting (Tuned)</td>
      <td>424.925</td>
      <td>634.843</td>
      <td>0.955</td>
      <td>76</td>
    </tr>
    <tr>
      <th>4</th>
      <td>Block 2</td>
      <td>2024-03-09 22:00:00-05:00</td>
      <td>2024-03-13 02:00:00-04:00</td>
      <td>Ridge (Tuned)</td>
      <td>500.014</td>
      <td>650.930</td>
      <td>0.932</td>
      <td>76</td>
    </tr>
    <tr>
      <th>5</th>
      <td>Block 2</td>
      <td>2024-03-09 22:00:00-05:00</td>
      <td>2024-03-13 02:00:00-04:00</td>
      <td>Decision Tree (Tuned)</td>
      <td>664.148</td>
      <td>904.248</td>
      <td>0.868</td>
      <td>76</td>
    </tr>
    <tr>
      <th>6</th>
      <td>Block 2</td>
      <td>2024-03-09 22:00:00-05:00</td>
      <td>2024-03-13 02:00:00-04:00</td>
      <td>Random Forest (Tuned)</td>
      <td>501.973</td>
      <td>688.831</td>
      <td>0.923</td>
      <td>76</td>
    </tr>
    <tr>
      <th>7</th>
      <td>Block 2</td>
      <td>2024-03-09 22:00:00-05:00</td>
      <td>2024-03-13 02:00:00-04:00</td>
      <td>HistGradientBoosting (Tuned)</td>
      <td>445.947</td>
      <td>622.540</td>
      <td>0.937</td>
      <td>76</td>
    </tr>
    <tr>
      <th>8</th>
      <td>Block 3</td>
      <td>2024-03-13 03:00:00-04:00</td>
      <td>2024-03-16 05:00:00-04:00</td>
      <td>Ridge (Tuned)</td>
      <td>548.482</td>
      <td>729.122</td>
      <td>0.941</td>
      <td>75</td>
    </tr>
    <tr>
      <th>9</th>
      <td>Block 3</td>
      <td>2024-03-13 03:00:00-04:00</td>
      <td>2024-03-16 05:00:00-04:00</td>
      <td>Decision Tree (Tuned)</td>
      <td>803.260</td>
      <td>1058.545</td>
      <td>0.875</td>
      <td>75</td>
    </tr>
    <tr>
      <th>10</th>
      <td>Block 3</td>
      <td>2024-03-13 03:00:00-04:00</td>
      <td>2024-03-16 05:00:00-04:00</td>
      <td>Random Forest (Tuned)</td>
      <td>693.470</td>
      <td>935.466</td>
      <td>0.902</td>
      <td>75</td>
    </tr>
    <tr>
      <th>11</th>
      <td>Block 3</td>
      <td>2024-03-13 03:00:00-04:00</td>
      <td>2024-03-16 05:00:00-04:00</td>
      <td>HistGradientBoosting (Tuned)</td>
      <td>568.396</td>
      <td>794.838</td>
      <td>0.930</td>
      <td>75</td>
    </tr>
    <tr>
      <th>12</th>
      <td>Block 4</td>
      <td>2024-03-16 06:00:00-04:00</td>
      <td>2024-03-19 08:00:00-04:00</td>
      <td>Ridge (Tuned)</td>
      <td>308.601</td>
      <td>407.965</td>
      <td>0.974</td>
      <td>75</td>
    </tr>
    <tr>
      <th>13</th>
      <td>Block 4</td>
      <td>2024-03-16 06:00:00-04:00</td>
      <td>2024-03-19 08:00:00-04:00</td>
      <td>Decision Tree (Tuned)</td>
      <td>479.937</td>
      <td>733.738</td>
      <td>0.917</td>
      <td>75</td>
    </tr>
    <tr>
      <th>14</th>
      <td>Block 4</td>
      <td>2024-03-16 06:00:00-04:00</td>
      <td>2024-03-19 08:00:00-04:00</td>
      <td>Random Forest (Tuned)</td>
      <td>341.913</td>
      <td>504.675</td>
      <td>0.961</td>
      <td>75</td>
    </tr>
    <tr>
      <th>15</th>
      <td>Block 4</td>
      <td>2024-03-16 06:00:00-04:00</td>
      <td>2024-03-19 08:00:00-04:00</td>
      <td>HistGradientBoosting (Tuned)</td>
      <td>296.177</td>
      <td>423.987</td>
      <td>0.972</td>
      <td>75</td>
    </tr>
  </tbody>
</table>
</div>


## تحلیل خطا 

## استخراج نمونه های خطای بزرگ و دسته بندی خطاها


```python
# Step 1: Extracting and Categorizing Large Prediction Errors

import pandas as pd

error_records = []

for model_name in tuned_models:
    for timestamp, row in hourly_error_df.iterrows():

        actual = row["actual"]
        predicted = row[model_name]

        error_records.append({
            "Timestamp": timestamp,
            "Model": model_name,
            "Actual": actual,
            "Predicted": predicted,
            "Error": predicted - actual,
            "Absolute Error": abs(predicted - actual),
            "Hour": timestamp.hour,
            "Day Type": (
                "Weekend" if timestamp.dayofweek >= 5 else "Weekday"
            ),
            "Error Direction": (
                "Overprediction"
                if predicted > actual
                else "Underprediction"
                if predicted < actual
                else "Exact"
            )
        })

error_analysis_df = pd.DataFrame(error_records)

# Display the 10 largest errors for each model
for model_name in tuned_models:

    print(f"\nTop 10 largest errors: {model_name}")

    model_errors = (
        error_analysis_df[
            error_analysis_df["Model"] == model_name
        ]
        .nlargest(10, "Absolute Error")
        .sort_values("Absolute Error", ascending=False)
    )

    display(model_errors.round(3))
```

    
    Top 10 largest errors: Ridge (Tuned)
    


<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Timestamp</th>
      <th>Model</th>
      <th>Actual</th>
      <th>Predicted</th>
      <th>Error</th>
      <th>Absolute Error</th>
      <th>Hour</th>
      <th>Day Type</th>
      <th>Error Direction</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>172</th>
      <td>2024-03-13 23:00:00-04:00</td>
      <td>Ridge (Tuned)</td>
      <td>4146</td>
      <td>6657.033</td>
      <td>2511.033</td>
      <td>2511.033</td>
      <td>23</td>
      <td>Weekday</td>
      <td>Overprediction</td>
    </tr>
    <tr>
      <th>5</th>
      <td>2024-03-06 23:00:00-05:00</td>
      <td>Ridge (Tuned)</td>
      <td>3734</td>
      <td>5593.024</td>
      <td>1859.024</td>
      <td>1859.024</td>
      <td>23</td>
      <td>Weekday</td>
      <td>Overprediction</td>
    </tr>
    <tr>
      <th>148</th>
      <td>2024-03-12 23:00:00-04:00</td>
      <td>Ridge (Tuned)</td>
      <td>3654</td>
      <td>5404.929</td>
      <td>1750.929</td>
      <td>1750.929</td>
      <td>23</td>
      <td>Weekday</td>
      <td>Overprediction</td>
    </tr>
    <tr>
      <th>156</th>
      <td>2024-03-13 07:00:00-04:00</td>
      <td>Ridge (Tuned)</td>
      <td>4410</td>
      <td>2671.733</td>
      <td>-1738.267</td>
      <td>1738.267</td>
      <td>7</td>
      <td>Weekday</td>
      <td>Underprediction</td>
    </tr>
    <tr>
      <th>0</th>
      <td>2024-03-06 18:00:00-05:00</td>
      <td>Ridge (Tuned)</td>
      <td>11671</td>
      <td>9936.765</td>
      <td>-1734.235</td>
      <td>1734.235</td>
      <td>18</td>
      <td>Weekday</td>
      <td>Underprediction</td>
    </tr>
    <tr>
      <th>190</th>
      <td>2024-03-14 17:00:00-04:00</td>
      <td>Ridge (Tuned)</td>
      <td>9662</td>
      <td>7995.608</td>
      <td>-1666.392</td>
      <td>1666.392</td>
      <td>17</td>
      <td>Weekday</td>
      <td>Underprediction</td>
    </tr>
    <tr>
      <th>73</th>
      <td>2024-03-09 19:00:00-05:00</td>
      <td>Ridge (Tuned)</td>
      <td>10068</td>
      <td>8428.252</td>
      <td>-1639.748</td>
      <td>1639.748</td>
      <td>19</td>
      <td>Weekend</td>
      <td>Underprediction</td>
    </tr>
    <tr>
      <th>132</th>
      <td>2024-03-12 07:00:00-04:00</td>
      <td>Ridge (Tuned)</td>
      <td>4244</td>
      <td>2644.803</td>
      <td>-1599.197</td>
      <td>1599.197</td>
      <td>7</td>
      <td>Weekday</td>
      <td>Underprediction</td>
    </tr>
    <tr>
      <th>25</th>
      <td>2024-03-07 19:00:00-05:00</td>
      <td>Ridge (Tuned)</td>
      <td>7826</td>
      <td>9423.346</td>
      <td>1597.346</td>
      <td>1597.346</td>
      <td>19</td>
      <td>Weekday</td>
      <td>Overprediction</td>
    </tr>
    <tr>
      <th>108</th>
      <td>2024-03-11 07:00:00-04:00</td>
      <td>Ridge (Tuned)</td>
      <td>3828</td>
      <td>2253.224</td>
      <td>-1574.776</td>
      <td>1574.776</td>
      <td>7</td>
      <td>Weekday</td>
      <td>Underprediction</td>
    </tr>
  </tbody>
</table>
</div>


    
    Top 10 largest errors: Decision Tree (Tuned)
    


<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Timestamp</th>
      <th>Model</th>
      <th>Actual</th>
      <th>Predicted</th>
      <th>Error</th>
      <th>Absolute Error</th>
      <th>Hour</th>
      <th>Day Type</th>
      <th>Error Direction</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>550</th>
      <td>2024-03-17 03:00:00-04:00</td>
      <td>Decision Tree (Tuned)</td>
      <td>2496</td>
      <td>5988.400</td>
      <td>3492.400</td>
      <td>3492.400</td>
      <td>3</td>
      <td>Weekend</td>
      <td>Overprediction</td>
    </tr>
    <tr>
      <th>370</th>
      <td>2024-03-09 14:00:00-05:00</td>
      <td>Decision Tree (Tuned)</td>
      <td>7569</td>
      <td>10434.857</td>
      <td>2865.857</td>
      <td>2865.857</td>
      <td>14</td>
      <td>Weekend</td>
      <td>Overprediction</td>
    </tr>
    <tr>
      <th>378</th>
      <td>2024-03-09 22:00:00-05:00</td>
      <td>Decision Tree (Tuned)</td>
      <td>8549</td>
      <td>5737.400</td>
      <td>-2811.600</td>
      <td>2811.600</td>
      <td>22</td>
      <td>Weekend</td>
      <td>Underprediction</td>
    </tr>
    <tr>
      <th>379</th>
      <td>2024-03-09 23:00:00-05:00</td>
      <td>Decision Tree (Tuned)</td>
      <td>8369</td>
      <td>5737.400</td>
      <td>-2631.600</td>
      <td>2631.600</td>
      <td>23</td>
      <td>Weekend</td>
      <td>Underprediction</td>
    </tr>
    <tr>
      <th>474</th>
      <td>2024-03-13 23:00:00-04:00</td>
      <td>Decision Tree (Tuned)</td>
      <td>4146</td>
      <td>6704.167</td>
      <td>2558.167</td>
      <td>2558.167</td>
      <td>23</td>
      <td>Weekday</td>
      <td>Overprediction</td>
    </tr>
    <tr>
      <th>375</th>
      <td>2024-03-09 19:00:00-05:00</td>
      <td>Decision Tree (Tuned)</td>
      <td>10068</td>
      <td>7562.000</td>
      <td>-2506.000</td>
      <td>2506.000</td>
      <td>19</td>
      <td>Weekend</td>
      <td>Underprediction</td>
    </tr>
    <tr>
      <th>495</th>
      <td>2024-03-14 20:00:00-04:00</td>
      <td>Decision Tree (Tuned)</td>
      <td>9954</td>
      <td>7562.000</td>
      <td>-2392.000</td>
      <td>2392.000</td>
      <td>20</td>
      <td>Weekday</td>
      <td>Underprediction</td>
    </tr>
    <tr>
      <th>496</th>
      <td>2024-03-14 21:00:00-04:00</td>
      <td>Decision Tree (Tuned)</td>
      <td>9912</td>
      <td>7562.000</td>
      <td>-2350.000</td>
      <td>2350.000</td>
      <td>21</td>
      <td>Weekday</td>
      <td>Underprediction</td>
    </tr>
    <tr>
      <th>482</th>
      <td>2024-03-14 07:00:00-04:00</td>
      <td>Decision Tree (Tuned)</td>
      <td>4458</td>
      <td>2241.429</td>
      <td>-2216.571</td>
      <td>2216.571</td>
      <td>7</td>
      <td>Weekday</td>
      <td>Underprediction</td>
    </tr>
    <tr>
      <th>303</th>
      <td>2024-03-06 19:00:00-05:00</td>
      <td>Decision Tree (Tuned)</td>
      <td>10963</td>
      <td>8785.857</td>
      <td>-2177.143</td>
      <td>2177.143</td>
      <td>19</td>
      <td>Weekday</td>
      <td>Underprediction</td>
    </tr>
  </tbody>
</table>
</div>


    
    Top 10 largest errors: Random Forest (Tuned)
    


<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Timestamp</th>
      <th>Model</th>
      <th>Actual</th>
      <th>Predicted</th>
      <th>Error</th>
      <th>Absolute Error</th>
      <th>Hour</th>
      <th>Day Type</th>
      <th>Error Direction</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>776</th>
      <td>2024-03-13 23:00:00-04:00</td>
      <td>Random Forest (Tuned)</td>
      <td>4146</td>
      <td>7079.600</td>
      <td>2933.600</td>
      <td>2933.600</td>
      <td>23</td>
      <td>Weekday</td>
      <td>Overprediction</td>
    </tr>
    <tr>
      <th>752</th>
      <td>2024-03-12 23:00:00-04:00</td>
      <td>Random Forest (Tuned)</td>
      <td>3654</td>
      <td>5902.675</td>
      <td>2248.675</td>
      <td>2248.675</td>
      <td>23</td>
      <td>Weekday</td>
      <td>Overprediction</td>
    </tr>
    <tr>
      <th>777</th>
      <td>2024-03-14 00:00:00-04:00</td>
      <td>Random Forest (Tuned)</td>
      <td>1947</td>
      <td>4106.705</td>
      <td>2159.705</td>
      <td>2159.705</td>
      <td>0</td>
      <td>Weekday</td>
      <td>Overprediction</td>
    </tr>
    <tr>
      <th>677</th>
      <td>2024-03-09 19:00:00-05:00</td>
      <td>Random Forest (Tuned)</td>
      <td>10068</td>
      <td>8101.295</td>
      <td>-1966.705</td>
      <td>1966.705</td>
      <td>19</td>
      <td>Weekend</td>
      <td>Underprediction</td>
    </tr>
    <tr>
      <th>801</th>
      <td>2024-03-15 00:00:00-04:00</td>
      <td>Random Forest (Tuned)</td>
      <td>3909</td>
      <td>5873.460</td>
      <td>1964.460</td>
      <td>1964.460</td>
      <td>0</td>
      <td>Weekday</td>
      <td>Overprediction</td>
    </tr>
    <tr>
      <th>760</th>
      <td>2024-03-13 07:00:00-04:00</td>
      <td>Random Forest (Tuned)</td>
      <td>4410</td>
      <td>2472.765</td>
      <td>-1937.235</td>
      <td>1937.235</td>
      <td>7</td>
      <td>Weekday</td>
      <td>Underprediction</td>
    </tr>
    <tr>
      <th>605</th>
      <td>2024-03-06 19:00:00-05:00</td>
      <td>Random Forest (Tuned)</td>
      <td>10963</td>
      <td>9072.140</td>
      <td>-1890.860</td>
      <td>1890.860</td>
      <td>19</td>
      <td>Weekday</td>
      <td>Underprediction</td>
    </tr>
    <tr>
      <th>784</th>
      <td>2024-03-14 07:00:00-04:00</td>
      <td>Random Forest (Tuned)</td>
      <td>4458</td>
      <td>2587.045</td>
      <td>-1870.955</td>
      <td>1870.955</td>
      <td>7</td>
      <td>Weekday</td>
      <td>Underprediction</td>
    </tr>
    <tr>
      <th>827</th>
      <td>2024-03-16 02:00:00-04:00</td>
      <td>Random Forest (Tuned)</td>
      <td>3524</td>
      <td>5347.415</td>
      <td>1823.415</td>
      <td>1823.415</td>
      <td>2</td>
      <td>Weekend</td>
      <td>Overprediction</td>
    </tr>
    <tr>
      <th>852</th>
      <td>2024-03-17 03:00:00-04:00</td>
      <td>Random Forest (Tuned)</td>
      <td>2496</td>
      <td>4299.330</td>
      <td>1803.330</td>
      <td>1803.330</td>
      <td>3</td>
      <td>Weekend</td>
      <td>Overprediction</td>
    </tr>
  </tbody>
</table>
</div>


    
    Top 10 largest errors: HistGradientBoosting (Tuned)
    


<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Timestamp</th>
      <th>Model</th>
      <th>Actual</th>
      <th>Predicted</th>
      <th>Error</th>
      <th>Absolute Error</th>
      <th>Hour</th>
      <th>Day Type</th>
      <th>Error Direction</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>1078</th>
      <td>2024-03-13 23:00:00-04:00</td>
      <td>HistGradientBoosting (Tuned)</td>
      <td>4146</td>
      <td>6914.230</td>
      <td>2768.230</td>
      <td>2768.230</td>
      <td>23</td>
      <td>Weekday</td>
      <td>Overprediction</td>
    </tr>
    <tr>
      <th>907</th>
      <td>2024-03-06 19:00:00-05:00</td>
      <td>HistGradientBoosting (Tuned)</td>
      <td>10963</td>
      <td>8648.175</td>
      <td>-2314.825</td>
      <td>2314.825</td>
      <td>19</td>
      <td>Weekday</td>
      <td>Underprediction</td>
    </tr>
    <tr>
      <th>1054</th>
      <td>2024-03-12 23:00:00-04:00</td>
      <td>HistGradientBoosting (Tuned)</td>
      <td>3654</td>
      <td>5958.619</td>
      <td>2304.619</td>
      <td>2304.619</td>
      <td>23</td>
      <td>Weekday</td>
      <td>Overprediction</td>
    </tr>
    <tr>
      <th>1103</th>
      <td>2024-03-15 00:00:00-04:00</td>
      <td>HistGradientBoosting (Tuned)</td>
      <td>3909</td>
      <td>5979.156</td>
      <td>2070.156</td>
      <td>2070.156</td>
      <td>0</td>
      <td>Weekday</td>
      <td>Overprediction</td>
    </tr>
    <tr>
      <th>906</th>
      <td>2024-03-06 18:00:00-05:00</td>
      <td>HistGradientBoosting (Tuned)</td>
      <td>11671</td>
      <td>9619.899</td>
      <td>-2051.101</td>
      <td>2051.101</td>
      <td>18</td>
      <td>Weekday</td>
      <td>Underprediction</td>
    </tr>
    <tr>
      <th>1102</th>
      <td>2024-03-14 23:00:00-04:00</td>
      <td>HistGradientBoosting (Tuned)</td>
      <td>6396</td>
      <td>8372.064</td>
      <td>1976.064</td>
      <td>1976.064</td>
      <td>23</td>
      <td>Weekday</td>
      <td>Overprediction</td>
    </tr>
    <tr>
      <th>984</th>
      <td>2024-03-10 00:00:00-05:00</td>
      <td>HistGradientBoosting (Tuned)</td>
      <td>6369</td>
      <td>8205.318</td>
      <td>1836.318</td>
      <td>1836.318</td>
      <td>0</td>
      <td>Weekend</td>
      <td>Overprediction</td>
    </tr>
    <tr>
      <th>980</th>
      <td>2024-03-09 20:00:00-05:00</td>
      <td>HistGradientBoosting (Tuned)</td>
      <td>8830</td>
      <td>7039.855</td>
      <td>-1790.145</td>
      <td>1790.145</td>
      <td>20</td>
      <td>Weekend</td>
      <td>Underprediction</td>
    </tr>
    <tr>
      <th>979</th>
      <td>2024-03-09 19:00:00-05:00</td>
      <td>HistGradientBoosting (Tuned)</td>
      <td>10068</td>
      <td>8359.529</td>
      <td>-1708.471</td>
      <td>1708.471</td>
      <td>19</td>
      <td>Weekend</td>
      <td>Underprediction</td>
    </tr>
    <tr>
      <th>1129</th>
      <td>2024-03-16 02:00:00-04:00</td>
      <td>HistGradientBoosting (Tuned)</td>
      <td>3524</td>
      <td>5192.818</td>
      <td>1668.818</td>
      <td>1668.818</td>
      <td>2</td>
      <td>Weekend</td>
      <td>Overprediction</td>
    </tr>
  </tbody>
</table>
</div>


## تحلیل سوگیری کلی پیش بینی ها


```python
# Step 2: Analyze overall prediction bias on Validation

residual_analysis = pd.DataFrame(index=X_val.index)

for name, model in tuned_models.items():
    residual_analysis[name] = model.predict(X_val) - y_val

bias_summary = pd.DataFrame({
    "Mean_Bias": residual_analysis.mean(),
    "Median_Bias": residual_analysis.median(),
    "Overprediction_Count": (residual_analysis > 0).sum(),
    "Underprediction_Count": (residual_analysis < 0).sum(),
    "Total_Observations": len(residual_analysis)
})

print("Overall Prediction Bias Analysis:")
display(bias_summary.round(3))
```

    Overall Prediction Bias Analysis:
    


<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Mean_Bias</th>
      <th>Median_Bias</th>
      <th>Overprediction_Count</th>
      <th>Underprediction_Count</th>
      <th>Total_Observations</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>Ridge (Tuned)</th>
      <td>-0.165</td>
      <td>46.597</td>
      <td>165</td>
      <td>137</td>
      <td>302</td>
    </tr>
    <tr>
      <th>Decision Tree (Tuned)</th>
      <td>-95.737</td>
      <td>-45.500</td>
      <td>133</td>
      <td>169</td>
      <td>302</td>
    </tr>
    <tr>
      <th>Random Forest (Tuned)</th>
      <td>20.706</td>
      <td>19.988</td>
      <td>161</td>
      <td>141</td>
      <td>302</td>
    </tr>
    <tr>
      <th>HistGradientBoosting (Tuned)</th>
      <td>52.707</td>
      <td>41.282</td>
      <td>170</td>
      <td>132</td>
      <td>302</td>
    </tr>
  </tbody>
</table>
</div>


## ثبت هایپرپارامترها 


```python

import json
import pandas as pd

# Define all model searches
model_searches = {
    "Ridge": ridge_search,
    "Decision Tree": tree_search,
    "Random Forest": rf_search,
    "HistGradientBoosting": hgb_search
}

# Create reports directory
PHASE3_REPORTS_DIR.mkdir(parents=True, exist_ok=True)

# 1. Save the best hyperparameters and best CV scores
best_model_configs = {}

for model_name, search in model_searches.items():
    best_model_configs[model_name] = {
        "best_params": search.best_params_,
        "best_cv_mae": float(-search.best_score_),
        "scoring": "neg_mean_absolute_error",
        "cv_splits": search.n_splits_
    }

config_path = (
    PHASE3_REPORTS_DIR / "best_model_configurations.json"
)

with open(config_path, "w", encoding="utf-8") as file:
    json.dump(
        best_model_configs,
        file,
        indent=4,
        ensure_ascii=False
    )

# 2. Save the complete GridSearchCV results
all_search_results = []

for model_name, search in model_searches.items():
    results = pd.DataFrame(search.cv_results_)
    results.insert(0, "model", model_name)
    all_search_results.append(results)

hyperparameter_results = pd.concat(
    all_search_results,
    ignore_index=True
)

results_path = (
    PHASE3_REPORTS_DIR / "hyperparameter_search_results.csv"
)

hyperparameter_results.to_csv(
    results_path,
    index=False
)

# 3. Confirm saved files
print("Hyperparameter records saved successfully.")
print("\nBest configurations:")
print(config_path)

print("\nComplete GridSearchCV results:")
print(results_path)

print("\nTotal hyperparameter configurations evaluated:",
      len(hyperparameter_results))

```

    Hyperparameter records saved successfully.
    
    Best configurations:
    D:\کارشناسی\تحلیل داده\reports\phase3\best_model_configurations.json
    
    Complete GridSearchCV results:
    D:\کارشناسی\تحلیل داده\reports\phase3\hyperparameter_search_results.csv
    
    Total hyperparameter configurations evaluated: 99
    

##   ها و مدل های اصلی  baseline  ثبت جدول 


```python
# تهیه نسخه پشتیبان 
from pathlib import Path
import shutil

benchmark_path = Path(
    r"D:\کارشناسی\تحلیل داده\reports\phase3\phase3_baseline_and_main_models_benchmark.xlsx"
)

backup_path = benchmark_path.with_name(
    "phase3_baseline_and_main_models_benchmark_backup.xlsx"
)

if benchmark_path.exists():
    if not backup_path.exists():
        shutil.copy2(benchmark_path, backup_path)
        print("Backup created successfully:")
        print(backup_path)
    else:
        print("Backup already exists:")
        print(backup_path)
else:
    print("Original Excel file not found.")
```

    Backup already exists:
    D:\کارشناسی\تحلیل داده\reports\phase3\phase3_baseline_and_main_models_benchmark_backup.xlsx
    


```python

import pandas as pd
from pathlib import Path

benchmark_path = Path(
    r"D:\کارشناسی\تحلیل داده\reports\phase3\phase3_baseline_and_main_models_benchmark.xlsx"
)

# 1. Initial comparison: Baselines and main models
initial_models_df = pd.DataFrame([
    ["HistGradientBoosting", "Main model", 432.896, 635.324, 0.949],
    ["Ridge", "Main model", 438.127, 592.945, 0.956],
    ["Random Forest", "Main model", 489.884, 712.006, 0.936],
    ["Decision Tree", "Main model", 596.586, 841.532, 0.910],
    ["Weekly Seasonal Naive (lag_168)", "Baseline", 691.974, 1000.413, 0.873],
    ["Persistence (lag_1)", "Baseline", 758.497, 1008.354, 0.871],
    ["Daily Seasonal Naive (lag_24)", "Baseline", 1056.305, 1650.305, 0.656],
], columns=["Model", "Category", "MAE", "RMSE", "R2"])

# 2. Tuned model comparison on Validation
tuned_models_df = pd.DataFrame([
    ["HistGradientBoosting", 433.872, 632.846, 0.949],
    ["Ridge", 451.176, 614.110, 0.952],
    ["Random Forest", 486.964, 702.413, 0.938],
    ["Decision Tree", 626.267, 886.981, 0.901],
], columns=["Model", "MAE", "RMSE", "R2"])

# 3. Five-fold cross-validation stability
cv_stability_df = pd.DataFrame([
    ["Ridge", 584.725, 445.732, 433.521, 376.113, 457.089, 459.436, 76.656],
    ["Decision Tree", 427.169, 337.624, 472.436, 461.357, 469.660, 433.649, 56.639],
    ["Random Forest", 329.587, 251.147, 371.528, 314.712, 402.205, 333.836, 57.698],
    ["HistGradientBoosting", 343.458, 234.619, 360.616, 280.129, 370.099, 317.784, 58.235],
], columns=[
    "Model", "Fold 1 MAE", "Fold 2 MAE", "Fold 3 MAE",
    "Fold 4 MAE", "Fold 5 MAE", "Mean CV MAE", "Std CV MAE"
])

# Save all three sheets while preserving the original file as backup.
with pd.ExcelWriter(benchmark_path, engine="openpyxl", mode="w") as writer:
    initial_models_df.to_excel(
        writer, sheet_name="Initial Model Comparison", index=False
    )
    tuned_models_df.to_excel(
        writer, sheet_name="Tuned Model Comparison", index=False
    )
    cv_stability_df.to_excel(
        writer, sheet_name="Cross-Validation Stability", index=False
    )

print("Model comparison tables saved successfully.")
print("Sheets:", pd.ExcelFile(benchmark_path).sheet_names)

```

    Model comparison tables saved successfully.
    Sheets: ['Initial Model Comparison', 'Tuned Model Comparison', 'Cross-Validation Stability']
    


```python
# کنترل محتوای فایل
import pandas as pd

excel_file = pd.ExcelFile(benchmark_path)

print("Sheet names:", excel_file.sheet_names)

for sheet in excel_file.sheet_names:
    print(f"\n{'=' * 60}")
    print(sheet)

    df = pd.read_excel(benchmark_path, sheet_name=sheet)

    print("Shape:", df.shape)
    display(df)
```

    Sheet names: ['Initial Model Comparison', 'Tuned Model Comparison', 'Cross-Validation Stability']
    
    ============================================================
    Initial Model Comparison
    Shape: (7, 5)
    


<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Model</th>
      <th>Category</th>
      <th>MAE</th>
      <th>RMSE</th>
      <th>R2</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>HistGradientBoosting</td>
      <td>Main model</td>
      <td>432.896</td>
      <td>635.324</td>
      <td>0.949</td>
    </tr>
    <tr>
      <th>1</th>
      <td>Ridge</td>
      <td>Main model</td>
      <td>438.127</td>
      <td>592.945</td>
      <td>0.956</td>
    </tr>
    <tr>
      <th>2</th>
      <td>Random Forest</td>
      <td>Main model</td>
      <td>489.884</td>
      <td>712.006</td>
      <td>0.936</td>
    </tr>
    <tr>
      <th>3</th>
      <td>Decision Tree</td>
      <td>Main model</td>
      <td>596.586</td>
      <td>841.532</td>
      <td>0.910</td>
    </tr>
    <tr>
      <th>4</th>
      <td>Weekly Seasonal Naive (lag_168)</td>
      <td>Baseline</td>
      <td>691.974</td>
      <td>1000.413</td>
      <td>0.873</td>
    </tr>
    <tr>
      <th>5</th>
      <td>Persistence (lag_1)</td>
      <td>Baseline</td>
      <td>758.497</td>
      <td>1008.354</td>
      <td>0.871</td>
    </tr>
    <tr>
      <th>6</th>
      <td>Daily Seasonal Naive (lag_24)</td>
      <td>Baseline</td>
      <td>1056.305</td>
      <td>1650.305</td>
      <td>0.656</td>
    </tr>
  </tbody>
</table>
</div>


    
    ============================================================
    Tuned Model Comparison
    Shape: (4, 4)
    


<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Model</th>
      <th>MAE</th>
      <th>RMSE</th>
      <th>R2</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>HistGradientBoosting</td>
      <td>433.872</td>
      <td>632.846</td>
      <td>0.949</td>
    </tr>
    <tr>
      <th>1</th>
      <td>Ridge</td>
      <td>451.176</td>
      <td>614.110</td>
      <td>0.952</td>
    </tr>
    <tr>
      <th>2</th>
      <td>Random Forest</td>
      <td>486.964</td>
      <td>702.413</td>
      <td>0.938</td>
    </tr>
    <tr>
      <th>3</th>
      <td>Decision Tree</td>
      <td>626.267</td>
      <td>886.981</td>
      <td>0.901</td>
    </tr>
  </tbody>
</table>
</div>


    
    ============================================================
    Cross-Validation Stability
    Shape: (4, 8)
    


<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Model</th>
      <th>Fold 1 MAE</th>
      <th>Fold 2 MAE</th>
      <th>Fold 3 MAE</th>
      <th>Fold 4 MAE</th>
      <th>Fold 5 MAE</th>
      <th>Mean CV MAE</th>
      <th>Std CV MAE</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>Ridge</td>
      <td>584.725</td>
      <td>445.732</td>
      <td>433.521</td>
      <td>376.113</td>
      <td>457.089</td>
      <td>459.436</td>
      <td>76.656</td>
    </tr>
    <tr>
      <th>1</th>
      <td>Decision Tree</td>
      <td>427.169</td>
      <td>337.624</td>
      <td>472.436</td>
      <td>461.357</td>
      <td>469.660</td>
      <td>433.649</td>
      <td>56.639</td>
    </tr>
    <tr>
      <th>2</th>
      <td>Random Forest</td>
      <td>329.587</td>
      <td>251.147</td>
      <td>371.528</td>
      <td>314.712</td>
      <td>402.205</td>
      <td>333.836</td>
      <td>57.698</td>
    </tr>
    <tr>
      <th>3</th>
      <td>HistGradientBoosting</td>
      <td>343.458</td>
      <td>234.619</td>
      <td>360.616</td>
      <td>280.129</td>
      <td>370.099</td>
      <td>317.784</td>
      <td>58.235</td>
    </tr>
  </tbody>
</table>
</div>



```python

from openpyxl import load_workbook
from openpyxl.styles import Font, PatternFill, Alignment, Border, Side
from openpyxl.utils import get_column_letter

# Open the existing Excel file
wb = load_workbook(benchmark_path)

sheet_descriptions = {
    "Initial Model Comparison": (
        "Comparison of baseline methods and initial main models on Validation data."
    ),
    "Tuned Model Comparison": (
        "Performance of hyperparameter-tuned models on Validation data."
    ),
    "Cross-Validation Stability": (
        "Five-fold time-series cross-validation results. Lower mean MAE and "
        "lower standard deviation indicate better accuracy and greater stability."
    )
}

# Formatting styles
title_fill = PatternFill("solid", fgColor="1F4E78")
header_fill = PatternFill("solid", fgColor="D9EAF7")
title_font = Font(name="Arial", size=14, bold=True, color="FFFFFF")
header_font = Font(name="Arial", size=10, bold=True, color="1F1F1F")
body_font = Font(name="Arial", size=10, color="333333")
thin_gray = Side(style="thin", color="D9E1F2")

for sheet_name, description in sheet_descriptions.items():
    ws = wb[sheet_name]

    # Insert title and description rows
    ws.insert_rows(1, 2)

    ws.merge_cells(
        start_row=1, start_column=1,
        end_row=1, end_column=ws.max_column
    )
    title_cell = ws.cell(row=1, column=1)
    title_cell.value = sheet_name
    title_cell.fill = title_fill
    title_cell.font = title_font
    title_cell.alignment = Alignment(
        horizontal="center", vertical="center"
    )

    ws.merge_cells(
        start_row=2, start_column=1,
        end_row=2, end_column=ws.max_column
    )
    description_cell = ws.cell(row=2, column=1)
    description_cell.value = description
    description_cell.font = Font(
        name="Arial", size=9, italic=True, color="666666"
    )
    description_cell.alignment = Alignment(
        horizontal="left", vertical="center", wrap_text=True
    )

    # Format column headers (now row 3)
    for cell in ws[3]:
        cell.fill = header_fill
        cell.font = header_font
        cell.alignment = Alignment(
            horizontal="center", vertical="center", wrap_text=True
        )
        cell.border = Border(bottom=thin_gray)

    # Format data cells
    for row in ws.iter_rows(min_row=4):
        for cell in row:
            cell.font = body_font
            cell.alignment = Alignment(
                horizontal="center", vertical="center"
            )
            cell.border = Border(bottom=thin_gray)

            if isinstance(cell.value, (int, float)):
                cell.number_format = "0.000"

    # Adjust column widths
    for column_cells in ws.columns:
        column_letter = get_column_letter(column_cells[0].column)
        max_length = max(
            len(str(cell.value)) if cell.value is not None else 0
            for cell in column_cells
        )
        ws.column_dimensions[column_letter].width = min(
            max(max_length + 3, 14), 34
        )

    ws.row_dimensions[1].height = 30
    ws.row_dimensions[2].height = 32
    ws.row_dimensions[3].height = 28

    # Freeze title, description and column headers
    ws.freeze_panes = "A4"
    ws.sheet_view.showGridLines = False

# Save the formatted workbook
wb.save(benchmark_path)

print("Excel formatting completed successfully.")
print("File:", benchmark_path)
print("Sheets:", wb.sheetnames)

```

    Excel formatting completed successfully.
    File: D:\کارشناسی\تحلیل داده\reports\phase3\phase3_baseline_and_main_models_benchmark.xlsx
    Sheets: ['Initial Model Comparison', 'Tuned Model Comparison', 'Cross-Validation Stability']
    


```python
from openpyxl import load_workbook

wb = load_workbook(benchmark_path, data_only=True)

for ws in wb.worksheets:
    print(f"\n--- {ws.title} ---")
    print("Title:", ws["A1"].value)
    print("Description:", ws["A2"].value)
    print("Headers:", [cell.value for cell in ws[3]])
    print("Data rows:", ws.max_row - 3)
    print("Freeze panes:", ws.freeze_panes)
```

    
    --- Initial Model Comparison ---
    Title: Initial Model Comparison
    Description: Comparison of baseline methods and initial main models on Validation data.
    Headers: ['Model', 'Category', 'MAE', 'RMSE', 'R2']
    Data rows: 7
    Freeze panes: A4
    
    --- Tuned Model Comparison ---
    Title: Tuned Model Comparison
    Description: Performance of hyperparameter-tuned models on Validation data.
    Headers: ['Model', 'MAE', 'RMSE', 'R2']
    Data rows: 4
    Freeze panes: A4
    
    --- Cross-Validation Stability ---
    Title: Cross-Validation Stability
    Description: Five-fold time-series cross-validation results. Lower mean MAE and lower standard deviation indicate better accuracy and greater stability.
    Headers: ['Model', 'Fold 1 MAE', 'Fold 2 MAE', 'Fold 3 MAE', 'Fold 4 MAE', 'Fold 5 MAE', 'Mean CV MAE', 'Std CV MAE']
    Data rows: 4
    Freeze panes: A4
    


```python
from openpyxl import load_workbook

wb = load_workbook(benchmark_path)
ws = wb["Initial Model Comparison"]

existing_models = [
    ws.cell(row=r, column=1).value
    for r in range(4, ws.max_row + 1)
]

if "Training Mean" not in existing_models:
    ws.append([
        "Training Mean",
        "Baseline",
        2523.315,
        2886.325,
        -0.054
    ])

wb.save(benchmark_path)

print("Training Mean checked/added.")
print("Data rows:", ws.max_row - 3)
```

    Training Mean checked/added.
    Data rows: 8
    


```python
import shutil
from pathlib import Path
from openpyxl import load_workbook

new_path = benchmark_path.with_name("phase3_model_comparison.xlsx")

# Create a copy under the new filename
shutil.copy2(benchmark_path, new_path)

# Verify the copied workbook
wb_check = load_workbook(new_path, read_only=True, data_only=True)

print("New file:", new_path)
print("File exists:", new_path.exists())
print("File size:", new_path.stat().st_size)
print("Sheets:", wb_check.sheetnames)

wb_check.close()
```

    New file: D:\کارشناسی\تحلیل داده\reports\phase3\phase3_model_comparison.xlsx
    File exists: True
    File size: 7940
    Sheets: ['Initial Model Comparison', 'Tuned Model Comparison', 'Cross-Validation Stability']
    


```python
benchmark_path = new_path

print("Active workbook:", benchmark_path)
```

    Active workbook: D:\کارشناسی\تحلیل داده\reports\phase3\phase3_model_comparison.xlsx
    

## تثبیت مدل منتخب


```python
print("Selected model:")
print(type(hgb_search.best_estimator_).__name__)

print("\nBest hyperparameters:")
for param, value in hgb_search.best_params_.items():
    print(f"{param}: {value}")

print("\nEstimator configuration:")
print(hgb_search.best_estimator_)
```

    Selected model:
    HistGradientBoostingRegressor
    
    Best hyperparameters:
    l2_regularization: 0.0
    learning_rate: 0.03
    max_iter: 200
    max_leaf_nodes: 31
    
    Estimator configuration:
    HistGradientBoostingRegressor(learning_rate=0.03, max_iter=200, random_state=42)
    


```python
# مدل نهایی را تثبیت میکنیم

final_model = hgb_search.best_estimator_

print("Final model locked.")
print("Model:", type(final_model).__name__)
print("Training observations:", len(X_train))
print("Test observations:", len(X_test))
print("Test period:")
print(X_test.index.min(), "to", X_test.index.max())
```

    Final model locked.
    Model: HistGradientBoostingRegressor
    Training observations: 1410
    Test observations: 303
    Test period:
    2024-03-19 09:00:00-04:00 to 2024-03-31 23:00:00-04:00
    

## Test ارزیابی نهایی روی 


```python
from sklearn.metrics import mean_absolute_error
from sklearn.metrics import mean_squared_error
from sklearn.metrics import r2_score

# Predict on the untouched Test set
y_test_pred = final_model.predict(X_test)

# Calculate final evaluation metrics
test_mae = mean_absolute_error(y_test, y_test_pred)
test_rmse = mean_squared_error(y_test, y_test_pred) ** 0.5
test_r2 = r2_score(y_test, y_test_pred)

print("Final Test Results")
print("------------------")
print(f"MAE:  {test_mae:.3f}")
print(f"RMSE: {test_rmse:.3f}")
print(f"R2:   {test_r2:.3f}")
```

    Final Test Results
    ------------------
    MAE:  350.398
    RMSE: 513.693
    R2:   0.963
    


```python

```
