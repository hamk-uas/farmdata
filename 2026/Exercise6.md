<!-- Translation sync: this file is up to date with the Finnish source 2026/Harjoitus6.md as of commit ff30439126b33c908e73da956313111013953094. To catch up, translate the changes shown by: git diff ff30439126b33c908e73da956313111013953094 HEAD -- 2026/Harjoitus6.md (then update the commit hash here). -->
# Weekly exercise 6

Given in the [lecture on 2.12.2026](Lectures.md#6-lecture-2122026).

## Background and objective

In earlier exercises, we used weather data for Mustiala from the Finnish Meteorological Institute (FMI) weather station at Jokioinen Ilmala, located about 15 km west of Mustiala (source: Finnish Meteorological Institute Open Data, weather observations, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)). Now, **hourly** measurement data from Mustiala's own local **Netatmo weather station** covering 2024–2026 have been downloaded via its API and added to `2026/assets` (`Netatmo_Mustiala_hourly_2024-2026.csv`).

> **Note on indoor unit data:** The Netatmo indoor base unit is located in the coffee room, so its indoor environmental measurements (indoor temperature, indoor humidity, CO₂, and noise) are not farm data and are omitted from this dataset (and should not be used in farm analyses). The dataset includes only the outdoor weather modules (temperature, relative humidity, rainfall, wind, and gusts) plus atmospheric air pressure (`pressure_hpa`).

Your task is to investigate using Python (in Google Colab, freely using AI as an assistant) **how Mustiala's own hourly Netatmo weather data compare to the FMI Jokioinen Ilmala data, and how useful it is as additional data for farm data analyses** (for example, field operations and tractor telemetry, growing season and frost risk monitoring, or dairy barn conditions and cattle analytics).

## Analysis instructions

You may use plots and **interpret graphical results yourself** — you do not need to compute everything as purely numerical statistics, as long as your plots are clear and your findings are well reasoned based on them. Of course, you may also compute numerical summary metrics (such as mean bias, cumulative sums, or correlations) to support your interpretation.

You can, for example, proceed through the following steps. Note! Many of the items below are included simply for inspiration, and your comparison does not need to be this extensive.

1. **Inspecting the datasets, aligning timestamps, and checking data completeness**
   - First inspect the structure, variables, units, and date ranges of both files. Keep in mind the cleaning steps familiar from earlier exercises for the Jokioinen CSV (extra quotes/spaces in column names, missing values encoded as `-`, local time vs. UTC).
   - Examine **data coverage and potential outages** across 2024–2026: has the Mustiala Netatmo station experienced extended outages or dropouts of individual sensors compared to the official FMI weather station?
   - Merge the two hourly datasets on timestamp over their overlapping period (check timezone compatibility between `UTC` and `Europe/Helsinki`).

2. **Comparative analyses from a farm data analytics perspective**
   - **Temperature — seasonal and diurnal variation:** How do hourly temperatures from Netatmo and Jokioinen compare across seasons (winter vs. summer) and **across times of day (night vs. midday)**? Is there a systematic difference, what might explain it, and how does it affect **growing degree days (> +5 °C)** on one hand and **spring night frost detection** on the other?
   - **Precipitation in winter vs. the growing season:** How do precipitation measurements compare during freezing periods (winter) versus the growing seasons (2024–2026)? Are there noticeable local rainfall differences or hourly heavy-rain peaks between Mustiala and Jokioinen during summer months, and what would those mean for field operations, soil trafficability, or interpreting tractor telemetry?
   - **Air pressure:** How closely does Netatmo's air pressure (`pressure_hpa`) match Jokioinen's air pressure?
   - **Netatmo's additional variables (relative humidity, wind, and gusts):** The Netatmo dataset includes hourly relative humidity and wind, which are not in the Jokioinen CSV file. Examine their values, diurnal patterns, and possible **changes across 2024–2026** critically from the perspective of farm applications (e.g., hourly wind limits for pesticide spraying, or using temperature and humidity for the dairy heat stress index THI).
   - *Optional deeper dive:* If you also want to compare relative humidity, wind speed, and THI peaks (or late-2026 days) directly against Jokioinen Ilmala measurements, you can fetch the corresponding hourly FMI observations from the FMI Open Data API as shown in the [Lecture 4 weather data notebook](lecture4/fmi_weather_data.ipynb).

3. **Conclusions on usefulness as additional farm data**
   - In what situations and for which variables does Mustiala's own Netatmo station provide genuine added value alongside the official FMI station?
   - In what situations could Netatmo data be misleading, and what limitations (e.g., sensor siting and shielding, measurement hardware, sensor aging/drift, outages, calibration needs) must be considered before using it in farm data analyses?

## Presentation on Lecture 7 and submission

Prepare an **approximately 5-minute presentation** covering:
1. **Your main findings and conclusions** (illustrated with the charts you produced) regarding the usefulness of the Netatmo data for farm data analyses.
2. **Your Python analytics implementation** that produced those findings (key steps from loading and cleaning the data to the comparative plots).

**Presentations will be given in [Lecture 7 on 9.12.2026](Lectures.md#7-lecture-9122026).** Lecture 7 has no other content besides the Weekly exercise 6 presentations and related discussion. You may present directly from a clean Colab notebook or using a few slides alongside your code. If your group cannot attend the lecture to present, record a video of your presentation and submit it in Moodle.

## Starter code

You can use the starter code below to load both hourly datasets in Colab:

```python
import pandas as pd

url_netatmo = "https://raw.githubusercontent.com/hamk-uas/farmdata/refs/heads/main/2026/assets/Netatmo_Mustiala_hourly_2024-2026.csv"
url_fmi = "https://raw.githubusercontent.com/hamk-uas/farmdata/refs/heads/main/2026/assets/Jokioinen%20Ilmala_%201.1.2020%20-%2027.10.2026.csv"

df_netatmo = pd.read_csv(url_netatmo, parse_dates=["timestamp_utc"])
print("Netatmo Mustiala (hourly data):")
print(df_netatmo.info())
print(df_netatmo.head().to_string())

df_fmi = pd.read_csv(url_fmi, na_values=["-"])
df_fmi.columns = df_fmi.columns.str.replace('"', '', regex=False).str.strip()
print("\nJokioinen Ilmala (hourly data):")
print(list(df_fmi.columns))
print(df_fmi.head().to_string())
```

## Optional: Fetching Netatmo data directly from the API

Using the CSV file (`Netatmo_Mustiala_hourly_2024-2026.csv`) is completely sufficient for this exercise. If you are interested in fetching data directly from the **Netatmo Weather API** (for example, to retrieve the latest observations or even higher `30min` or `max` temporal resolution), you may use the code below instead of the CSV file. This is **completely voluntary**.

**The API key will be provided in Moodle.** Paste the key from Moodle at the top of the code before running (do not share API keys publicly, e.g., on GitHub).

The code below:
- fetches only the outdoor sensor measurements (temperature, humidity, rainfall, wind, and gusts) plus atmospheric air pressure — **coffee-room indoor measurements (indoor temperature, indoor humidity, CO₂, and noise) are excluded**,
- splits requests into API-safe time windows and handles empty outage periods as well as transient connection errors,
- cleans timestamps to match FMI's hour-ending convention (`HH+1:00`), converts the timezone (`Europe/Helsinki`), and converts wind speeds from `km/h` to `m/s`.

```python
import datetime
import json
import time
import urllib.parse
import urllib.request
import pandas as pd

# Paste the API key (Access token) provided in Moodle here (leave blank if using the CSV file)
NETATMO_ACCESS_TOKEN = ""

# Mustiala Netatmo station and outdoor module IDs
DEVICE_ID = "70:ee:50:a4:2d:10"  # Main unit (used only for air pressure, not coffee-room indoor data)
MODULES = [
    ("02:00:00:a2:78:10", "Temperature,Humidity", ["temp_c", "humidity_pct"]),
    ("05:00:00:0a:d0:da", "sum_rain", ["rain_mm"]),
    ("06:00:00:07:3e:8a", "WindStrength,WindAngle,GustStrength,GustAngle",
     ["wind_kmh", "wind_angle_deg", "gust_kmh", "gust_angle_deg"]),
    (None, "Pressure", ["pressure_hpa"]),
]

# Select date range and time resolution ("1hour", "30min", or "max")
START_UTC = datetime.datetime(2026, 1, 1, 0, 0, tzinfo=datetime.timezone.utc)
END_UTC = datetime.datetime(2026, 12, 2, 23, 0, tzinfo=datetime.timezone.utc)
SCALE = "1hour"


def fetch_netatmo_clean(start_utc, end_utc, token, scale="1hour"):
    """Fetch Mustiala outdoor weather data from the Netatmo API and clean it into a tidy DataFrame."""
    if not token:
        raise ValueError("Please add the NETATMO_ACCESS_TOKEN provided in Moodle before running.")

    # API returns at most 1024 measurements per call -> choose safe chunk size
    step_days = {"1hour": 40, "30min": 20, "max": 3}.get(scale, 30)
    dfs = []

    for module_id, types, cols in MODULES:
        # At "max" resolution the rain module parameter is "Rain", otherwise "sum_rain"
        req_types = "Rain" if (types == "sum_rain" and scale == "max") else types
        rows = {}
        cur = start_utc
        while cur < end_utc:
            nxt = min(cur + datetime.timedelta(days=step_days), end_utc)
            params = {
                "device_id": DEVICE_ID,
                "scale": scale,
                "type": req_types,
                "date_begin": int(cur.timestamp()),
                "date_end": int(nxt.timestamp()),
                "limit": 1024,
                "optimize": "false",
                "real_time": "false",
            }
            if module_id:
                params["module_id"] = module_id

            url = "https://api.netatmo.com/api/getmeasure?" + urllib.parse.urlencode(params)
            for attempt in range(5):
                try:
                    req = urllib.request.Request(
                        url, headers={"Authorization": f"Bearer {token}", "Accept": "application/json"}
                    )
                    with urllib.request.urlopen(req, timeout=30) as resp:
                        res = json.loads(resp.read().decode("utf-8"))
                    break
                except Exception:
                    if attempt == 4:
                        raise
                    time.sleep(2 * (attempt + 1))

            body = res.get("body", {})
            # Empty outage windows are returned as a list [] rather than a dict {}
            if isinstance(body, dict):
                for ts_str, vals in body.items():
                    ts = pd.Timestamp(int(ts_str), unit="s", tz="UTC")
                    # Cleanup: at 1hour scale Netatmo reports midpoint HH:30 -> align to FMI HH+1:00
                    if scale == "1hour":
                        ts = ts.floor("h") + pd.Timedelta(hours=1)
                    elif scale == "30min":
                        ts = ts.floor("30min") + pd.Timedelta(minutes=30)
                    rows[ts] = dict(zip(cols, vals))

            cur = nxt
            time.sleep(0.15)

        df_mod = pd.DataFrame.from_dict(rows, orient="index").sort_index()
        df_mod.index.name = "timestamp_utc"
        dfs.append(df_mod)

    # Merge modules and finalize cleanup (timezone, units, deduplication)
    df = pd.concat(dfs, axis=1, sort=True)
    df = df[~df.index.duplicated(keep="last")].sort_index()
    for col in df.columns:
        df[col] = pd.to_numeric(df[col], errors="coerce")

    df.insert(0, "timestamp_helsinki", df.index.tz_convert("Europe/Helsinki").strftime("%Y-%m-%d %H:%M:%S%z"))
    if "wind_kmh" in df.columns:
        df["wind_ms"] = (df["wind_kmh"] / 3.6).round(3)
    if "gust_kmh" in df.columns:
        df["gust_ms"] = (df["gust_kmh"] / 3.6).round(3)

    return df.reset_index()


df_netatmo_api = fetch_netatmo_clean(START_UTC, END_UTC, NETATMO_ACCESS_TOKEN, scale=SCALE)
print(df_netatmo_api.info())
print(df_netatmo_api.head().to_string())
```
