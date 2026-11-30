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
Nishidate, I., Maeda, T., Niizeki, K., & Aizu, Y. (2013). Estimation of Melanin and Hemoglobin Using Spectral Reflectance Images Reconstructed from a Digital RGB  

Image by the Wiener Estimation Method. Sensors, 13(6), 7902-7915. https://doi.org/10.3390/s130607902. Creative Commons Attribution license (http://creativecommons.org/licenses/by/3.0/)

Image public domain.

 
By DrBob at the English-language Wikipedia, CC BY-SA 3.0, https://commons.wikimedia.org/wiki/Special:Redirect/page/17916048 

## 2. RGB-kuvista monikanavaisiin satelliittikuviin
Tavallinen valokuva sisältää kolme värikanavaa, mutta satelliitit mittaavat heijastunutta säteilyä useilla eri aallonpituusalueilla.
Esimerkiksi Sentinel-2-satelliitin aineisto sisältää muun muassa:
-	punaisen kaistan (B04)
-	lähi-infrapunakaistan (B08)
-	lyhytaaltoisen infrapunakaistan (B11)
Näiden avulla voidaan muodostaa indeksikuvia, jotka kertovat enemmän kasvillisuudesta ja kosteudesta kuin tavallinen RGB-kuva.
 
Schmitt, B., Souidi, Z., Duquesnoy, F. et al. From RGB camera to hyperspectral imaging: a breakthrough in Neolithic rock painting analysis. Herit Sci 11, 91 (2023). https://doi.org/10.1186/s40494-023-00940-5. Creative Commons Attribution 4.0 International License.

## 3. Hyperspektrikuvauksen perusidea
RGB-kuvissa on kolme kanavaa, mutta hyperspektrikuvauksessa kanavia voi olla kymmeniä tai jopa satoja.
Jokaiselle pikselille syntyy tällöin spektrinen sormenjälki, jonka avulla voidaan tunnistaa esimerkiksi:
- kasvillisuuden kuntoa
- kosteutta
- maaperää
- vesialueita
- erilaisia kasvilajeja
Hyperspektrikuvauksen etuna on kyky erottaa toisistaan kohteita, jotka näyttävät tavallisessa RGB-kuvassa samanlaisilta.

## 4. Copernicus Browser ja satelliittiaineistojen lataaminen
Tunnilla haettiin Sentinel-aineistoa Copernicus Browser -palvelusta ja ladattiin yksittäisiä kaistoja jatkokäsittelyä varten. Lisäksi harjoiteltiin alueen rajaamista monikulmion avulla. Monikulmio piirrettiin Copernicus Browserissa ja sen koordinaatit kopioitiin GeoJSON-muotoon Python-analyysiä varten. 

## 5. NDVI-indeksi kasvillisuuden kuvaamiseen
Python-harjoituksessa luettiin Sentinel-2:n punainen (B04) ja lähi-infrapunakaista (B08) ja laskettiin niistä NDVI-indeksi:
NDVI:tä käytetään kasvillisuuden elinvoimaisuuden arviointiin.
Yleisiä tulkintoja:
- lähellä 1 → voimakas ja terve kasvillisuus
- noin 0 → paljas maa
- negatiivinen → vesi tai muu kasviton pinta
NDVI laskettiin rasterimuotoisesta satelliittikuvasta ja tallennettiin omaksi GeoTIFF-tiedostokseen. 

## 6. NDMI-indeksi kosteuden arviointiin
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
