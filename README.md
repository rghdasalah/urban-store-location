# Urban Mobility Analysis for Store Location

Exploratory code from our research on choosing retail locations from GPS mobility data in the Paris region, published at IEEE 3SCEA 2026.

- `notebooks/gps_exploration.ipynb`: cleans GPS traces, joins them to IRIS zones and aggregates weighted trips by day and hour
- `notebooks/read_gps_data.ipynb`: single-trace inspection and a PySpark version of the same aggregation

These notebooks cover the data preparation stage. The Opportunity Score and classification code is not included.

## Data

No data is included, and all notebook outputs were removed. The study used the NetMob25 dataset, which must be requested from its providers. Expected layout: `data/trips_dataset.csv`, `data/paris_iris.geojson`, `data/gps_dataset/*.csv`.

Requirements: `pandas geopandas shapely matplotlib numpy pyspark`
