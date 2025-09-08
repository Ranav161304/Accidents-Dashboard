# Accidents Dashboard

An interactive **Dash** web app for exploring traffic accident data with filters, KPIs, time & weather analysis, a map view, and CSV export.

## Features

- **Dark themed UI** with KPI info bar (total accidents, top severity, average distance, average temp, last updated).
- **Rich filters**: date range, state, city, severity, weather condition, distance slider, and boolean flags (Amenity, Bump, Crossing, Traffic_Signal).
- **Tabs**:
  - **Overview**: pie (Severity), bar (Top States), bar (Top Weather Conditions).
  - **Time Analysis**: time series by date, hour vs. severity heatmap.
  - **Weather Analysis**: temperature/visibility by severity, temperature vs. visibility scatter (with OLS trendline).
  - **Map**: mapbox scatter of accident locations (auto samples up to 2000 points for speed).
  - **Data**: interactive table + **Download CSV** of the currently filtered data.
- **Resilient preprocessing**: safe parsing of dates and numerics, normalization of boolean columns, helper columns (date/hour/month).

## Project Structure

```
Accident Dashboard.py  # Dash app (run this file)
Acciedents.ipynb       # Jupyter notebook (optional / separate analysis)
```

> The app file may also be named `app.py` internally in code comments; the runnable file is `Accident Dashboard.py` in this project.

## Requirements

- Python 3.8+
- Recommended packages:
  - `dash`
  - `plotly`
  - `pandas`
  - `numpy`

Install them:

```bash
pip install dash plotly pandas numpy
```

## Data Source

By default, the app reads a CSV from this path (Windows example):

```
D:\DEPI\Technical\3- Preprocessing & Visualization\Accidents\sampled_data_1.csv
```

You can change the CSV path by editing the `CSV_PATH` constant near the top of the script:

```python
CSV_PATH = r"D:\path\to\your\accidents.csv"
```

### Expected Columns (typical subset)

`ID, Source, Severity, Start_Time, End_Time, Start_Lat, Start_Lng, Distance(mi), City, State, Weather_Condition, Temperature(F), Visibility(mi), Wind_Speed(mph), Humidity(%), Pressure(in), Description, ...`

> Missing columns are handled gracefully; certain charts/tabs will simply show a notice if data is unavailable.

## How to Run

1. Ensure your CSV exists and `CSV_PATH` points to it.
2. Run the app:

   ```bash
   python "Accident Dashboard.py"
   ```

3. Open your browser at: **http://127.0.0.1:7050**

> The port is set by `PORT = 7050` at the top of the file. Change it if needed.

## Usage Tips

- Use the **Reset filters** button to return to default selections.
- Date pickers automatically use the min/max dates detected in your data.
- The **Map** tab will sample up to 2,000 points to keep the UI responsive; remove sampling by deleting `_map_sample_flag` logic if your dataset is small.

## Troubleshooting

- **File not found / path errors**: Double‑check `CSV_PATH`. Use raw strings (`r"..."`) or escape backslashes on Windows.
- **Empty or missing charts**: Ensure the necessary columns exist (e.g., `Severity`, `Start_Time`, `Start_Lat`, `Start_Lng`, etc.).
- **Unicode/CSV parsing issues**: Save your CSV as UTF‑8 or pass encoding to `pd.read_csv` if you modify the loader.
- **Map not showing**: Verify that latitude/longitude columns are numeric and not entirely NaN.

## Customization

- Colors and theming are defined in the `colors` dict near the top of the script.
- To change tabs/plots, look in the `render_tab(...)` callback and adjust or add Plotly figures.
- To add filters, extend the **Filters** column in the layout and update `apply_filters(...)` accordingly.

## License

This project is provided **as‑is** for educational purposes. Use and modify freely within your organization or coursework.
