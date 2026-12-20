# Derived data

Tables derived from Ookla Open Data (mobile network) and geoBoundaries ADM2, 2023-Q3 to 2026-Q1.

| File | Content | Rows |
|---|---|---|
| `2_data_kabupaten_kuartal.csv` | Regency/city by quarter: tests, tiles, mean download/upload (Mbps), latency (ms) | 5,661 |
| `1a_data_kotak_indonesia_2023Q3-2024Q4.csv.gz` | Tile-level data (quadkey, coordinates, speeds, latency, tests, devices, region), 2023-Q3 to 2024-Q4 | 954,252 |
| `1b_data_kotak_indonesia_2025Q1-2026Q1.csv.gz` | Same columns, 2025-Q1 to 2026-Q1 | 812,026 |
| `3_data_model.csv.gz` | Modelling table: tile features, regency aggregates, percentile, label and log features | 337,308 |

Files `1a` and `1b` together are the full tile table (1,766,278 rows); they are split only to stay under GitHub's upload size limits.

```python
import pandas as pd
tiles = pd.concat([pd.read_csv("derived_data/1a_data_kotak_indonesia_2023Q3-2024Q4.csv.gz"),
                   pd.read_csv("derived_data/1b_data_kotak_indonesia_2025Q1-2026Q1.csv.gz")])
model = pd.read_csv("derived_data/3_data_model.csv.gz")
```

## License

These tables are adapted from Ookla Open Data and are shared under CC BY-NC-SA 4.0: attribution to Ookla is required, use must be non-commercial, and derivatives must keep the same license. Source: Speedtest by Ookla Global Fixed and Mobile Network Performance Maps, based on analysis by Ookla of Speedtest Intelligence data. Boundaries: geoBoundaries (see its website for license).
