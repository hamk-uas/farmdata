# Luentokooste 25.11.2026: Digitaaliset kuvat, värikanavat, hyperspektrikuvaus ja satelliittiaineistojen analysointi Pythonilla

Luentokerralla tutustuttiin siihen, miten digitaaliset kuvat muodostuvat, miten satelliittikuvien eri väri- ja aallonpituuskaistoja voidaan tarkastella erikseen sekä miten kaukokartoitusaineistoja voidaan hyödyntää käytännön maataloussovelluksissa. Lisäksi harjoiteltiin Pythonin käyttöä satelliittikuvien ja konedatan analysoinnissa.

## 1. Digitaalisen kuvan muodostuminen

Digitaalinen kuva koostuu pikseleistä. Jokaisella pikselillä on numeerinen arvo, joka kuvaa sen väriä. Tavallisissa näytöissä kuva muodostetaan kolmesta värikanavasta:
- Red (R)
- Green (G)
- Blue (B)

Näyttö (esim. tietokoneen tai puhelimen) muodostaa lopullisen kuvan yhdistämällä nämä kolme kanavaa jokaisessa pikselissä. Kun kanavia tarkastellaan erikseen, voidaan nähdä miten eri kohteet heijastavat eri aallonpituuksia.
Tämä ajattelutapa toimii perustana myös satelliittikuvien käsittelylle.

![](assets/Luento5-Kuva1.png) \
Nishidate, I., Maeda, T., Niizeki, K., & Aizu, Y. (2013). Estimation of Melanin and Hemoglobin Using Spectral Reflectance Images Reconstructed from a Digital RGB. Image by the Wiener Estimation Method. Sensors, 13(6), 7902-7915. https://doi.org/10.3390/s130607902. Creative Commons Attribution license (http://creativecommons.org/licenses/by/3.0/)

![](assets/Luento5-Kuva2.png) \
Image public domain.

![](assets/Luento5-Kuva3.jpg) \
By DrBob at the English-language Wikipedia, CC BY-SA 3.0, https://commons.wikimedia.org/wiki/Special:Redirect/page/17916048

## 2. RGB-kuvista monikanavaisiin satelliittikuviin eli hyperspektrikuvat

Tavallinen valokuva sisältää kolme värikanavaa, mutta satelliitit mittaavat heijastunutta säteilyä useilla eri aallonpituusalueilla.
Esimerkiksi Sentinel-2-satelliitin aineisto sisältää muun muassa:
- punaisen kaistan (B04)
- lähi-infrapunakaistan (B08)
- lyhytaaltoisen infrapunakaistan (B11)

Näiden avulla voidaan muodostaa indeksikuvia, jotka kertovat enemmän kasvillisuudesta ja kosteudesta kuin tavallinen RGB-kuva.

![](assets/Luento5-Kuva4.png) \
Schmitt, B., Souidi, Z., Duquesnoy, F. et al. From RGB camera to hyperspectral imaging: a breakthrough in Neolithic rock painting analysis. Herit Sci 11, 91 (2023). https://doi.org/10.1186/s40494-023-00940-5. Creative Commons Attribution 4.0 International License.

RGB-kuvissa on kolme kanavaa, mutta hyperspektrikuvauksessa kanavia voi olla kymmeniä tai jopa satoja.
Jokaiselle pikselille syntyy tällöin spektrinen sormenjälki, jonka avulla voidaan tunnistaa esimerkiksi:
- kasvillisuuden kuntoa
- kosteutta
- maaperää
- vesialueita
- erilaisia kasvilajeja

Hyperspektrikuvauksen etuna on kyky erottaa toisistaan kohteita, jotka näyttävät tavallisessa RGB-kuvassa samanlaisilta.

## 3. Copernicus Browser ja satelliittiaineistojen lataaminen

Tunnilla haettiin Sentinel-aineistoa Copernicus Browser -palvelusta ja ladattiin yksittäisiä kaistoja jatkokäsittelyä varten. Lisäksi harjoiteltiin alueen rajaamista monikulmion avulla. Monikulmio piirrettiin Copernicus Browserissa ja sen koordinaatit kopioitiin GeoJSON-muotoon Python-analyysiä varten.

## 4. NDVI-indeksi kasvillisuuden kuvaamiseen ja NDMI-indeksi kosteuden kuvaamiseen

NDVI:n kaava on NDVI = (NIR - Red)/(NIR + Red).
Python-harjoituksessa luettiin Sentinel-2:n punainen (B04) ja lähi-infrapunakaista (B08) ja laskettiin niistä NDVI-indeksi:
NDVI:tä käytetään kasvillisuuden elinvoimaisuuden arviointiin.
Yleisiä tulkintoja:
- lähellä 1 → voimakas ja terve kasvillisuus
- noin 0 → paljas maa
- negatiivinen → vesi tai muu kasviton pinta

NDMI:n kaava on NDMI = (B08 - B11)/(B08 + B11)
Lisäksi laskettiin NDMI (Normalized Difference Moisture Index) käyttäen lähi-infrapuna- ja SWIR-kaistoja:
NDMI kuvaa kasvillisuuden ja maan kosteutta.
- korkeat arvot → kosteampi kasvillisuus tai maaperä
- matalat arvot → kuivempi kasvillisuus tai maaperä

NDVI ja NDMI laskettiin rasterimuotoisesta satelliittikuvasta ja tallennettiin omiksi GeoTIFF-tiedostoikseen.

### Python esimerkki

**Tässä esimerkissä oletetaan, että olet ladannut `assets`-kansiosta löytyvät satelliittikuvat `2026-08-21-B04.tiff`, `2026-08-21-B08.tiff`, `2026-08-21-B8A.tiff` ja `2026-08-21-B11.tiff`.
Minulla ne olivat eri nimisinä, joten jos toistat harjoituksen, muista kertoa oikeat nimet prompteissa.**

Prompti:
> Minulla on tiedostot B04.tiff, B08.tiff ja B11.tiff, jotka sisältävät vastaavat kaistat sentinel 2 satelliittikuvista. Lasketaan niistä NDVI ja NDMI

Tämä antoi seuraavan koodin, joka laski kuvista pyydetyt indeksit omiksi tiedostoikseen:

```python
import rasterio
import numpy as np

# Lue kaistat
with rasterio.open("B04.tiff") as src:
    b04 = src.read(1).astype(np.float32)
    profile = src.profile

with rasterio.open("B08.tiff") as src:
    b08 = src.read(1).astype(np.float32)

with rasterio.open("B11.tiff") as src:
    b11 = src.read(1).astype(np.float32)

# Vältä nollalla jako
eps = 1e-10

# NDVI
ndvi = (b08 - b04) / (b08 + b04 + eps)

# NDMI
ndmi = (b08 - b11) / (b08 + b11 + eps)

# Tallennusasetukset
profile.update(
    dtype=rasterio.float32,
    count=1,
    compress="lzw"
)

# Kirjoita NDVI
with rasterio.open("NDVI.tif", "w", **profile) as dst:
    dst.write(ndvi.astype(rasterio.float32), 1)

# Kirjoita NDMI
with rasterio.open("NDMI.tif", "w", **profile) as dst:
    dst.write(ndmi.astype(rasterio.float32), 1)

print("NDVI ja NDMI tallennettu.")
```

Lisäksi sain visualisointia varten koodin:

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

Tässä olen vielä pyytänyt kuvan dimensioita ja vasemman ylänurkan arvoja hahmottamaan mitä aineistoa meillä on käytössä.

> näytä B04.tiff kuvan dimensiot ja taulukkona ensimmäiset 20 riviä ja saraketta

![](assets/Luento5-Kuva6.png)

### Luennolla aloitettu harjoitus

Laske annettujen taajuskaistakuvien avulla NDVI ja kosteusindeksi NDMI Colabissa. Tutki seuraavaksi, miten saat rajattua jonkin tietyn Mustialan pellon alueen ja laske sen osan keskimäärinen NDVI ja NDMI.
Vinkki: Pellon alueen määrittämiseen tarvittavan polygonin eli monikulmion saa esim. Copernicus palvelussa viisikulmiotyökalulla (käytä kynää) ja koordinaatit kopiointipainikkeella.

![](assets/Luento5-kuva7.png)

Copernicuksesta poimitulla polygonilla annoin syötteen NDVI:n laskemiseksi:

> Laske tämän alueen keskimääräinen NDVI {"type":"Polygon","coordinates":[[[23.757613,60.822344],[23.757205,60.821716],[23.762097,60.820795],[23.762634,60.821685],[23.757613,60.822344]]]}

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

# Muunnetaan GeoJSON-sanakirja suoraan Shapely-geometriaksi
geom = shape(polygon)
gdf = gpd.GeoDataFrame(geometry=[geom], crs="EPSG:4326")

# Päivitetään profiilin asetukset, jotta vältetään tupla-argumentit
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

Esimerkkialueelle saatiin keskimääräiseksi NDVI-arvoksi noin 0,40. 

Tämä menetelmä mahdollistaisi esimerkiksi:
- lohkojen välisen vertailun
- kasvuston kehityksen seurannan
- satokarttojen tuottamisen

## 5. Traktorin sijainti- ja polttoainedata

Tässä jatkettiin harjoituksen 4 traktoriesimerkkiä.
Harjoituksessa 4 oli alla olevalla ohjelmakoodilla valmisteltu otot Valtran tarjoamasta aineistosta:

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

Nämä tiedostot on annettu valmiina GitHubissa ja niiden lukemiseen harjoituksessa 4 oli annettu alla oleva ohjelmakoodi:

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

Aineistoa voi visualisoida piirtämällä GPS-jäljen pisteitä sekä polttoaineen kulutuksen kertymistä:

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

Varmista, että sinulla on samassa suoritusympäristössä eli työtilassa traktorikoodin kanssa `NDMI.tif`, joka laskettiin yllä.
Nyt voidaan tutkia ajoreittien ja kosteusindeksin yhteyttä.

Prompti:

> lue NDMI.tif tiedoston sisältämä alue georeferensseistä ja etsi jokin traktorin ajoreitti, joka on tällä alueella

Sain ajoreittien pisteet alueelta, mutta en vielä niitä ajoreittejä, jotka ovat kokonaan tällä alueella. Vaatisi, että "ajo" määritellään jotenkin. Esim. sellaiset päivät, joina kaikki traktorin GPS-pisteet ovat rajatulla alueella. Mutta ei se mitään, mennään tällä tiedolla.

```python
import rasterio
import pandas as pd

# Luetaan NDMI.tif-tiedoston metatiedot ja rajat
with rasterio.open('/content/NDMI.tif') as src:
    bounds = src.bounds
    crs = src.crs
    print("NDMI.tif rajat (CRS: {}):".format(crs))
    print(f"Länsi (min_lon): {bounds.left}")
    print(f"Etelä (min_lat): {bounds.bottom}")
    print(f"Itä (max_lon): {bounds.right}")
    print(f"Pohjoinen (max_lat): {bounds.top}")

# Suodatetaan traktorin GPS-pisteet, jotka osuvat tälle alueelle
# NDMI.tif käyttää yleensä WGS 84 / UTM-projektioita tai suoraan WGS 84 (EPSG:4326) koordinaatteja.
# Oletetaan tässä, että rajat ovat maantieteellisissä koordinaateissa (EPSG:4326), kuten df_gps.
# Jos ne ovat metrisessä järjestelmässä, ne tulisi muuntaa, mutta tarkistetaan ensin yhteensopivuus:

min_lon, max_lon = min(bounds.left, bounds.right), max(bounds.left, bounds.right)
min_lat, max_lat = min(bounds.bottom, bounds.top), max(bounds.bottom, bounds.top)

points_in_area = df_gps[
    (df_gps['longitude_telemetry'] >= min_lon) &
    (df_gps['longitude_telemetry'] <= max_lon) &
    (df_gps['latitude_telemetry'] >= min_lat) &
    (df_gps['latitude_telemetry'] <= max_lat)
]

print(f"\nLöydetty {len(points_in_area)} reittipistettä kyseiseltä alueelta.")
if len(points_in_area) > 0:
    print(points_in_area.head())
```

joka tuottaa tulosteen:

```text
NDMI.tif rajat (CRS: EPSG:4326):
Länsi (min_lon): 23.733515739440918
Etelä (min_lat): 60.80995538605179
Itä (max_lon): 23.796257972717285
Pohjoinen (max_lat): 60.831589851944734

Löydetty 61230 reittipistettä kyseiseltä alueelta.
                    timestampKafka  latitude_telemetry  longitude_telemetry
0 2026-06-10 11:30:09.665000+00:00           60.819641            23.765924
1 2026-06-10 11:27:01.876000+00:00           60.819641            23.765919
2 2026-06-10 11:27:06.961000+00:00           60.819641            23.765919
3 2026-06-10 11:27:14.789000+00:00           60.819641            23.765919
4 2026-06-10 11:27:21.149000+00:00           60.819641            23.765919
```

Tutkitaan vielä hieman, miten aineistoa voisi käsitellä.

Prompti:
> rajaa traktorin gps pisteet aikavälille 17.-30.8. ja piirrä sirontakaavio, jossa on esitetty polttoaineen hetkellinen kulutus y-akselilla ja gps-sijainnen perusteella lähin kosteusindeksi x-akselilla

```python
import rasterio
import pandas as pd
import matplotlib.pyplot as plt

# 1. Rajataan GPS- ja polttoainedata aikavälille 17.8. - 30.8.2026
# Huom: Datan vuosi on ylempien solujen perusteella 2026
start_date = '2026-08-17 00:00:00+00:00'
end_date = '2026-08-30 23:59:59+00:00'

mask_gps = (df_gps['timestampKafka'] >= start_date) & (df_gps['timestampKafka'] <= end_date)
df_gps_filtered = df_gps[mask_gps].copy()

mask_fuel = (df_fuel['timestampKafka'] >= start_date) & (df_fuel['timestampKafka'] <= end_date)
df_fuel_filtered = df_fuel[mask_fuel].copy()

# Yhdistetään GPS ja polttoainetieto aikaleiman perusteella (lähin aikaleima tai suora yhdistäminen jos vastaavat)
# Koska mittaukset voivat olla hieman eri sekunneilla, käytetään asof-mergeä
df_gps_filtered = df_gps_filtered.sort_values('timestampKafka')
df_fuel_filtered = df_fuel_filtered.sort_values('timestampKafka')

merged_df = pd.merge_asof(
    df_gps_filtered,
    df_fuel_filtered,
    on='timestampKafka',
    direction='nearest'
)

# Poistetaan tyhjät polttoainearvot
merged_df = merged_df.dropna(subset=['FUEL_RATE'])

# 2. Luetaan NDMI-indeksi kullekin GPS-pisteelle NDMI.tif-rasterista
ndmi_values = []

with rasterio.open('/content/NDMI.tif') as src:
    # src.sample ottaa vastaan listan (x, y) eli (longitude, latitude) koordinaatteja
    coords = list(zip(merged_df['longitude_telemetry'], merged_df['latitude_telemetry']))

    # Kerätään rasterin arvot kullekin pisteelle
    for val in src.sample(coords):
        ndmi_values.append(val[0])

merged_df['NDMI'] = ndmi_values

# Suodatetaan pois mahdolliset virheelliset rasteriarvot (esim. nodata-arvot, yleensä < -1 tai NaN)
merged_df = merged_df[(merged_df['NDMI'] >= -1.0) & (merged_df['NDMI'] <= 1.0)]

# 3. Piirretään sirontakaavio
plt.figure(figsize=(10, 6))
plt.scatter(merged_df['NDMI'], merged_df['FUEL_RATE'], alpha=0.5, s=15, color='forestgreen')

plt.xlabel('Kosteusindeksi (NDMI)')
plt.ylabel('Polttoaineen hetkellinen kulutus (FUEL_RATE)')
plt.title('Polttoaineen kulutus vs. Lähin kosteusindeksi (17.-30.8.2026)')
plt.grid(True, linestyle='--', alpha=0.7)

plt.show()

print(f"Analysoitu yhteensä {len(merged_df)} pistettä valitulta aikaväliltä.")
```

![](assets/Luento5-Kuva10.png)

[Harjoitus 5](Harjoitus5.md) jatkaa tästä.
