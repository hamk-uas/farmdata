# Luentokooste: Digitaaliset kuvat, värikanavat, hyperspektrikuvaus ja satelliittiaineistojen analysointi Pythonilla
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


![](assets/Luento5-Kuva3.png) \
By DrBob at the English-language Wikipedia, CC BY-SA 3.0, https://commons.wikimedia.org/wiki/Special:Redirect/page/17916048 

## 2. RGB-kuvista monikanavaisiin satelliittikuviin eli hyperspektrikuvat
Tavallinen valokuva sisältää kolme värikanavaa, mutta satelliitit mittaavat heijastunutta säteilyä useilla eri aallonpituusalueilla.
Esimerkiksi Sentinel-2-satelliitin aineisto sisältää muun muassa:
-	punaisen kaistan (B04)
-	lähi-infrapunakaistan (B08)
-	lyhytaaltoisen infrapunakaistan (B11)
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

## 4. NDVI-indeksi kasvillisuuden kuvaamiseen
NDVI:n kaava on NDVI = (NIR - Red)/(NIR + Red).
Python-harjoituksessa luettiin Sentinel-2:n punainen (B04) ja lähi-infrapunakaista (B08) ja laskettiin niistä NDVI-indeksi:
NDVI:tä käytetään kasvillisuuden elinvoimaisuuden arviointiin. 
Yleisiä tulkintoja:
- lähellä 1 → voimakas ja terve kasvillisuus
- noin 0 → paljas maa
- negatiivinen → vesi tai muu kasviton pinta
NDVI laskettiin rasterimuotoisesta satelliittikuvasta ja tallennettiin omaksi GeoTIFF-tiedostokseen.

### Python esimerkki
*Tässä esimerkissä oletetaan, että olet ladannut assets kansiosta löytyvät satelliittikuvat 2026-08-21-B04.tiff, 2026-08-21-B08.tiff, 2026-08-21-B8A.tiff ja 2026-08-21-B11.tiff.
Minulla ne olivat eri nimisinä, joten jos toistat harjoituksen, muista kertoa oikeat nimet prompteissa.

Prompti. 
> Minulla on tiedostot B04.tiff, B08.tiff ja B11.tiff, jotka sisältävät vastaavat kaistat sentinel 2 satelliittikuvista. Lasketaan niistä NDVI ja NDMI
antoi seuraavan koodin, joka laski kuvista pyydetyt indeksit omiksi tiedostoikseen.

```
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

Lisäksi sain visualisointia varten koodin.

```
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
Vinkki: Pellon alueen määrittämiseen tarvittavan polygonin eli monikulmion saa esim. Copernicus palvelussa viisikulmiotyökalulla (käytä kynää ja koorindaatit kopiointipainikkeella.

![](assets/Luento5-Kuva7.png)

## 5. NDMI-indeksi kosteuden arviointiin
NDMI:n kaava on NDMI = (B08 - B11)/(B08 + B11)
Lisäksi laskettiin NDMI (Normalized Difference Moisture Index) käyttäen lähi-infrapuna- ja SWIR-kaistoja:
NDMI kuvaa kasvillisuuden ja maan kosteutta.
-korkeat arvot → kosteampi kasvillisuus tai maaperä
matalat arvot → kuivempi kasvillisuus tai maaperä
NDMI-indeksi visualisoitiin kuvana ja tallennettiin myöhempää analyysiä varten. 

## 7. Pellon rajaaminen ja keskiarvojen laskeminen
Harjoituksessa rajattiin Mustialan alueelta yksittäinen pelto käyttäen Copernicus Browserista saatua monikulmiota.
Rajatun alueen sisältä:
- leikattiin NDVI-rasteri
- poimittiin pellon pikseliarvot
- laskettiin keskimääräinen NDVI

Esimerkkialueelle saatiin keskimääräiseksi NDVI-arvoksi noin 0,40. 

Tämä menetelmä mahdollistaa esimerkiksi:
•	lohkojen välisen vertailun
•	kasvuston kehityksen seurannan
•	satokarttojen tuottamisen
8. Traktorin sijainti- ja polttoainedata
Toisessa harjoituksessa käytettiin aidosta maatalouskoneesta kerättyä dataa:
•	GPS-sijainti
•	hetkellinen polttoaineenkulutus (FUEL_RATE)
•	kokonaiskulutus (FUEL_TOTAL)
Aineisto suodatettiin yhden traktorin tiedoista ja luettiin Pythoniin analysoitavaksi. 
9. Traktorin ajoreittien visualisointi
GPS-pisteistä muodostettiin karttamainen kuva traktorin liikkeistä.
Tavoitteena oli havainnollistaa:
•	missä traktori on liikkunut
•	kuinka laajalla alueella toimintaa on tapahtunut
•	miten sijaintiaineisto voidaan esittää visuaalisesti
10. Satelliittikuvan ja konedatan yhdistäminen
Luentokerran keskeinen teema oli eri tietolähteiden yhdistäminen.
Harjoituksessa:
1.	Rajattiin satelliittikuvan kattama alue.
2.	Etsittiin traktorin GPS-pisteet kyseiseltä alueelta.
3.	Yhdistettiin GPS- ja polttoainedata aikaleimojen perusteella.
4.	Poimittiin jokaiselle GPS-pisteelle sitä vastaava NDMI-arvo rasterikuvasta.
Tällä tavalla jokaiselle traktorin havaintopisteelle saatiin tieto:
•	sijainnista
•	kosteudesta
•	polttoaineenkulutuksesta
11. Kosteuden ja polttoaineenkulutuksen välinen yhteys
Lopuksi tarkasteltiin mahdollista yhteyttä:
•	kosteuden (NDMI)
•	polttoaineenkulutuksen (FUEL_RATE)
välillä.
Tätä varten muodostettiin sirontakaavio, jossa:
•	x-akselilla oli NDMI
•	y-akselilla hetkellinen polttoaineenkulutus
Tavoitteena oli pohtia, näkyykö maaperän kosteuden vaikutus koneen energiankulutuksessa. Pelkkä hajontakaavio ei vielä todista syy-seuraussuhdetta, mutta se toimii hyvänä lähtökohtana jatkoanalyysille.
Jatkoharjoitus
Opiskelijoiden tehtävänä on:
•	määritellä mitä tarkoitetaan traktorin yksittäisellä "ajolla"
•	tarkastella vaihtoehtoisia määritelmiä
•	yhdistää ajoreitit satelliittikuvien kosteuskarttoihin
•	verrata kosteutta ja polttoaineenkulutusta eri päivinä
•	arvioida havaittujen yhteyksien luotettavuutta
Tavoitteena on harjoitella kaukokartoitusaineistojen, paikkatiedon ja konedatan yhdistämistä käytännön maataloussovelluksissa. 
Tämä kooste vastaa melko tarkasti sitä sisältöä, joka notebookien perusteella käytiin läpi luennolla, ja sopii sellaisenaan etäopiskelijoiden materiaaliksi.
