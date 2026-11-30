<!-- Translation sync: this file is up to date with the Finnish source 2026/TäydentäväLuentokooste20261125.md as of commit 26f1e932f40d9564b3e7d348d10608318e0d7990. To catch up, translate the changes shown by: git diff 26f1e932f40d9564b3e7d348d10608318e0d7990 HEAD -- 2026/TäydentäväLuentokooste20261125.md (then update the commit hash here). -->
# Lecture summary 25.11.2026: Digital images, color channels, hyperspectral imaging, and analyzing satellite data with Python

In this lecture, we explored how digital images are formed, how different color and wavelength bands of satellite images can be examined separately, and how remote sensing data can be utilized in practical agricultural applications. In addition, we practiced using Python to analyze satellite imagery and machine data.

## 1. How a digital image is formed

A digital image consists of pixels. Each pixel has a numerical value that describes its color. On ordinary displays, an image is formed from three color channels:
- Red (R)
- Green (G)
- Blue (B)

A display (such as a computer monitor or phone screen) forms the final image by combining these three channels in every pixel. When the channels are examined separately, we can see how different surfaces and objects reflect different wavelengths.
This way of thinking also serves as the foundation for processing satellite imagery.

![](assets/Luento5-Kuva1.png) \
Nishidate, I., Maeda, T., Niizeki, K., & Aizu, Y. (2013). Estimation of Melanin and Hemoglobin Using Spectral Reflectance Images Reconstructed from a Digital RGB. Image by the Wiener Estimation Method. Sensors, 13(6), 7902-7915. https://doi.org/10.3390/s130607902. Creative Commons Attribution license (http://creativecommons.org/licenses/by/3.0/)

![](assets/Luento5-Kuva2.png) \
Image public domain.

![](assets/Luento5-Kuva3.jpg) \
By DrBob at the English-language Wikipedia, CC BY-SA 3.0, https://commons.wikimedia.org/wiki/Special:Redirect/page/17916048

## 2. From RGB images to multichannel satellite imagery and hyperspectral images

An ordinary photograph contains three color channels, whereas satellites measure reflected radiation across multiple wavelength ranges.
For example, Sentinel-2 satellite data include, among others:
- the red band (B04)
- the near-infrared band (B08)
- the short-wave infrared band (B11)

Using these bands, we can compute index images that reveal more about vegetation and moisture than an ordinary RGB image.

![](assets/Luento5-Kuva4.png) \
Schmitt, B., Souidi, Z., Duquesnoy, F. et al. From RGB camera to hyperspectral imaging: a breakthrough in Neolithic rock painting analysis. Herit Sci 11, 91 (2023). https://doi.org/10.1186/s40494-023-00940-5. Creative Commons Attribution 4.0 International License.

RGB images have three channels, whereas in hyperspectral imaging there can be tens or even hundreds of channels.
Each pixel then has a spectral fingerprint that can be used to identify, for example:
- vegetation condition
- moisture
- soil characteristics
- water bodies
- different plant species

An advantage of hyperspectral imaging is the ability to distinguish between targets that look similar in an ordinary RGB image.

## 3. Copernicus Browser and downloading satellite data

During the session, we searched for Sentinel data in the Copernicus Browser service and downloaded individual bands for further processing. We also practiced delineating an area of interest using a polygon. The polygon was drawn in Copernicus Browser, and its coordinates were copied in GeoJSON format for Python analysis.

## 4. NDVI for describing vegetation and NDMI for describing moisture

The formula for NDVI is NDVI = (NIR - Red)/(NIR + Red).
In the Python exercise, we read the Sentinel-2 red (B04) and near-infrared (B08) bands and calculated the NDVI (Normalized Difference Vegetation Index) from them.
NDVI is used to assess vegetation vigor.
Common interpretations:
- close to 1 → dense and healthy vegetation
- around 0 → bare soil
- negative → water or other non-vegetated surface

The formula for NDMI is NDMI = (B08 - B11)/(B08 + B11).
In addition, we calculated NDMI (Normalized Difference Moisture Index) using the near-infrared and SWIR bands.
NDMI describes the moisture content of vegetation and soil:
- high values → moister vegetation or soil
- low values → drier vegetation or soil

NDVI and NDMI were calculated from raster satellite imagery and saved as separate GeoTIFF files.

### Python example

**This example assumes that you have downloaded the satellite images `2026-08-21-B04.tiff`, `2026-08-21-B08.tiff`, `2026-08-21-B8A.tiff`, and `2026-08-21-B11.tiff` found in the `assets` folder.
In my setup they had different filenames, so if you repeat the exercise, remember to specify the actual filenames in your prompts.**

Prompt:
> I have the files B04.tiff, B08.tiff, and B11.tiff containing the corresponding bands from Sentinel-2 satellite imagery. Let's calculate NDVI and NDMI from them.

This produced the following code, which calculated the requested indices from the images and saved each to its own file:

```python
import rasterio
import numpy as np

# Read bands
with rasterio.open("B04.tiff") as src:
    b04 = src.read(1).astype(np.float32)
    profile = src.profile

with rasterio.open("B08.tiff") as src:
    b08 = src.read(1).astype(np.float32)

with rasterio.open("B11.tiff") as src:
    b11 = src.read(1).astype(np.float32)

# Avoid division by zero
eps = 1e-10

# NDVI
ndvi = (b08 - b04) / (b08 + b04 + eps)

# NDMI
ndmi = (b08 - b11) / (b08 + b11 + eps)

# Output profile settings
profile.update(
    dtype=rasterio.float32,
    count=1,
    compress="lzw"
)

# Write NDVI
with rasterio.open("NDVI.tif", "w", **profile) as dst:
    dst.write(ndvi.astype(rasterio.float32), 1)

# Write NDMI
with rasterio.open("NDMI.tif", "w", **profile) as dst:
    dst.write(ndmi.astype(rasterio.float32), 1)

print("NDVI and NDMI saved.")
```

In addition, I received the following code for visualization:

```python
import matplotlib.pyplot as plt

plt.figure(figsize=(12,5))

plt.subplot(1,2,1)
plt.imshow(ndvi, cmap="RdYlGn", vmin=-1, vmax=1)
plt.colorbar(label="NDVI")
plt.title("NDVI")

plt.subplot(1,2,2)
plt.imshow(ndmi, cmap="BrBG", vmin=-1, vmax=1)
plt.colorbar(label="NDMI")
plt.title("NDMI")

plt.tight_layout()
plt.show()
```

![](assets/Luento5-Kuva5.png)

Here I also asked for the image dimensions and the values in the top-left corner to get a sense of what kind of data we are working with:

> show the dimensions of the B04.tiff image and the first 20 rows and columns as a table

![](assets/Luento5-Kuva6.png)

### Exercise started during the lecture

Using the provided spectral band images, calculate NDVI and the moisture index NDMI in Colab. Next, explore how to clip a specific field area in Mustiala and calculate the mean NDVI and NDMI for that area.
Tip: You can obtain the polygon needed to define the field area in the Copernicus Browser, for example with the polygon drawing tool (use the pen icon), and copy the coordinates using the copy button.

![](assets/Luento5-kuva7.png)

Using a polygon copied from Copernicus Browser, I gave the following prompt to calculate NDVI:

> Calculate the mean NDVI of this area {"type":"Polygon","coordinates":[[[23.757613,60.822344],[23.757205,60.821716],[23.762097,60.820795],[23.762634,60.821685],[23.757613,60.822344]]]}

```python
import rasterio
from rasterio.mask import mask
import geopandas as gpd
import numpy as np
from shapely.geometry import shape

polygon = {
    "type": "Polygon",
    "coordinates": [[
        [23.757613,60.822344],
        [23.757205,60.821716],
        [23.762097,60.820795],
        [23.762634,60.821685],
        [23.757613,60.822344]
    ]]
}

with rasterio.open("B04.tiff") as src:
    red = src.read(1).astype(float)
    profile = src.profile.copy()

with rasterio.open("B08.tiff") as src:
    nir = src.read(1).astype(float)

ndvi = (nir - red) / (nir + red + 1e-10)

# Convert the GeoJSON dictionary directly into a Shapely geometry
geom = shape(polygon)
gdf = gpd.GeoDataFrame(geometry=[geom], crs="EPSG:4326")

# Update profile settings to avoid duplicate arguments
profile.update(
    dtype="float32",
    count=1
)

with rasterio.open("NDVI.tif", "w", **profile) as dst:
    dst.write(ndvi.astype("float32"), 1)

with rasterio.open("NDVI.tif") as src:
    out, _ = mask(src, [polygon], crop=True)

values = out[0]
values = values[np.isfinite(values)]

print("Mean NDVI:", values.mean())
```

For the example area, the mean NDVI value obtained was approximately 0.40.

This method makes it possible, for example, to:
- compare field blocks
- monitor crop development
- produce yield maps

## 5. Tractor location and fuel data

Here we continued with the tractor example from Exercise 4.
For Exercise 4, subsets had been prepared from the dataset provided by Valtra using the code below:

```python
import pandas as pd

file_path = r"C:\Users\olli3\Downloads\telemetry_cleaned.csv"
df_operation = pd.read_csv(file_path)

file_path = r"C:\Users\olli3\Downloads\country_cleaned.csv"
df_gpsdata = pd.read_csv(file_path)

# %%

cols = [
    "timestampKafka",
    "FUEL_RATE",
    "FUEL_TOTAL"
]

df_fuel = (
    df_operation[
        (df_operation["deviceSerialNumber"] == "352555108425783")
    ][cols]
    .copy()
)

# Convert timestamp to datetime if needed
df_fuel["timestampKafka"] = pd.to_datetime(df_fuel["timestampKafka"])

cols = [
    "timestampKafka",
    "latitude_telemetry",
    "longitude_telemetry"
]

df_gps = (
    df_gpsdata[
        (df_gpsdata["deviceSerialNumber"] == 352555108425783)
    ][cols]
    .copy()
)

# Convert timestamp to datetime if needed
df_gps["timestampKafka"] = pd.to_datetime(df_gps["timestampKafka"])

outfile_fuel = r"C:\Users\olli3\Downloads\tractor_fuel_352555108425783.csv"
outfile_gps = r"C:\Users\olli3\Downloads\tractor_gps_352555108425783.csv"
df_fuel.to_csv(outfile_fuel,index=False)
df_gps.to_csv(outfile_gps,index=False)
```

These files are provided ready-made on GitHub, and the code below was given in Exercise 4 to read them:

```python
import pandas as pd

df_fuel = pd.read_csv('https://raw.githubusercontent.com/hamk-uas/farmdata/refs/heads/main/2026/assets/tractor_fuel.csv')
df_gps = pd.read_csv('https://raw.githubusercontent.com/hamk-uas/farmdata/refs/heads/main/2026/assets/tractor_gps.csv')

# Convert timestamp to datetime if needed
df_fuel["timestampKafka"] = pd.to_datetime(df_fuel["timestampKafka"], format='ISO8601')
df_gps["timestampKafka"] = pd.to_datetime(df_gps["timestampKafka"], format='ISO8601')


print(df_fuel.head())
print("")
print(df_gps.head())
```

The dataset can be visualized by plotting the GPS track points and the cumulative fuel consumption:

```python
import matplotlib.pyplot as plt

plt.figure(figsize=(10, 10))

plt.plot(
    df_gps["longitude_telemetry"],
    df_gps["latitude_telemetry"],
    linewidth=0.8,
    color="blue"
)

plt.xlabel("Longitude")
plt.ylabel("Latitude")
plt.title("Tractor GPS Track")
plt.axis("equal")  # preserves map proportions
plt.grid(True)

plt.show()

plt.figure(figsize=(14, 5))

plt.scatter(
    df_fuel["timestampKafka"],
    df_fuel["FUEL_TOTAL"],
    s=5,
    alpha=0.5
)

plt.xlabel("Time")
plt.ylabel("Fuel")
plt.title("Fuel rate over time")
plt.grid(True)

plt.show()
```

![](assets/Luento5-Kuva8.png)

![](assets/Luento5-Kuva9.png)

Make sure that `NDMI.tif`, calculated above, is in the same runtime workspace as the tractor code.
Now we can examine the relationship between driving routes and the moisture index.

Prompt:

> read the geographic extent of NDMI.tif from its georeferencing metadata and find a tractor driving route within this area

I got the track points within the area, though not yet the individual driving routes that lie entirely inside this area. That would require defining what constitutes a "drive" — for example, days on which all of the tractor's GPS points stay within the bounded area. Still, that is fine for now; let's proceed with these points.

```python
import rasterio
import pandas as pd

# Read metadata and bounds of NDMI.tif
with rasterio.open('/content/NDMI.tif') as src:
    bounds = src.bounds
    crs = src.crs
    print("NDMI.tif bounds (CRS: {}):".format(crs))
    print(f"West (min_lon): {bounds.left}")
    print(f"South (min_lat): {bounds.bottom}")
    print(f"East (max_lon): {bounds.right}")
    print(f"North (max_lat): {bounds.top}")

# Filter tractor GPS points that fall within this area
# NDMI.tif typically uses WGS 84 / UTM projections or directly WGS 84 (EPSG:4326) coordinates.
# Here we assume the bounds are in geographic coordinates (EPSG:4326), matching df_gps.
# If they are in a metric coordinate system, they should be transformed, so check compatibility first:

min_lon, max_lon = min(bounds.left, bounds.right), max(bounds.left, bounds.right)
min_lat, max_lat = min(bounds.bottom, bounds.top), max(bounds.bottom, bounds.top)

points_in_area = df_gps[
    (df_gps['longitude_telemetry'] >= min_lon) &
    (df_gps['longitude_telemetry'] <= max_lon) &
    (df_gps['latitude_telemetry'] >= min_lat) &
    (df_gps['latitude_telemetry'] <= max_lat)
]

print(f"\nFound {len(points_in_area)} track points within the area.")
if len(points_in_area) > 0:
    print(points_in_area.head())
```

which produces the output:

```text
NDMI.tif bounds (CRS: EPSG:4326):
West (min_lon): 23.733515739440918
South (min_lat): 60.80995538605179
East (max_lon): 23.796257972717285
North (max_lat): 60.831589851944734

Found 61230 track points within the area.
                    timestampKafka  latitude_telemetry  longitude_telemetry
0 2026-06-10 11:30:09.665000+00:00           60.819641            23.765924
1 2026-06-10 11:27:01.876000+00:00           60.819641            23.765919
2 2026-06-10 11:27:06.961000+00:00           60.819641            23.765919
3 2026-06-10 11:27:14.789000+00:00           60.819641            23.765919
4 2026-06-10 11:27:21.149000+00:00           60.819641            23.765919
```

Let's explore a bit further how the data can be processed.

Prompt:
> filter the tractor GPS points to the date range August 17–30 and plot a scatter plot with instantaneous fuel consumption on the y-axis and the nearest moisture index based on GPS location on the x-axis

```python
import rasterio
import pandas as pd
import matplotlib.pyplot as plt

# 1. Filter GPS and fuel data to the period 17.8. - 30.8.2026
# Note: Based on the cells above, the year in the dataset is 2026
start_date = '2026-08-17 00:00:00+00:00'
end_date = '2026-08-30 23:59:59+00:00'

mask_gps = (df_gps['timestampKafka'] >= start_date) & (df_gps['timestampKafka'] <= end_date)
df_gps_filtered = df_gps[mask_gps].copy()

mask_fuel = (df_fuel['timestampKafka'] >= start_date) & (df_fuel['timestampKafka'] <= end_date)
df_fuel_filtered = df_fuel[mask_fuel].copy()

# Merge GPS and fuel data by timestamp (nearest timestamp or exact match)
# Because measurements can be recorded at slightly different seconds, use an asof merge
df_gps_filtered = df_gps_filtered.sort_values('timestampKafka')
df_fuel_filtered = df_fuel_filtered.sort_values('timestampKafka')

merged_df = pd.merge_asof(
    df_gps_filtered,
    df_fuel_filtered,
    on='timestampKafka',
    direction='nearest'
)

# Drop missing fuel rate values
merged_df = merged_df.dropna(subset=['FUEL_RATE'])

# 2. Sample the NDMI index for each GPS point from the NDMI.tif raster
ndmi_values = []

with rasterio.open('/content/NDMI.tif') as src:
    # src.sample expects a list of (x, y), i.e., (longitude, latitude) coordinate pairs
    coords = list(zip(merged_df['longitude_telemetry'], merged_df['latitude_telemetry']))

    # Collect raster values for each point
    for val in src.sample(coords):
        ndmi_values.append(val[0])

merged_df['NDMI'] = ndmi_values

# Filter out invalid raster values (e.g., nodata values, typically < -1 or NaN)
merged_df = merged_df[(merged_df['NDMI'] >= -1.0) & (merged_df['NDMI'] <= 1.0)]

# 3. Plot scatter plot
plt.figure(figsize=(10, 6))
plt.scatter(merged_df['NDMI'], merged_df['FUEL_RATE'], alpha=0.5, s=15, color='forestgreen')

plt.xlabel('Moisture index (NDMI)')
plt.ylabel('Instantaneous fuel consumption (FUEL_RATE)')
plt.title('Fuel consumption vs. Nearest moisture index (17.-30.8.2026)')
plt.grid(True, linestyle='--', alpha=0.7)

plt.show()

print(f"Analyzed a total of {len(merged_df)} points from the selected time period.")
```

![](assets/Luento5-Kuva10.png)

[Exercise 5](Exercise5.md) continues from here.
