# Viikkotehtävä 6

Annettu [luennolla 2.12.2026](Luennot.md#6-luento-2122026).

## Tausta ja tavoite

Aiemmissa harjoituksissa olemme hakeneet Mustialaa koskevia säätietoja Ilmatieteen laitoksen (FMI) Jokioisten Ilmalan sääasemalta, joka sijaitsee noin 15 kilometriä Mustialasta länteen (lähde: Ilmatieteen laitoksen avoin data, säähavainnot, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.fi)). Nyt `2026/assets`-kansioon on lisätty Mustialan oman paikallisen **Netatmo-sääaseman** rajapinnasta ladattu **tuntikohtainen** mittausaineisto vuosilta 2024–2026 (`Netatmo_Mustiala_hourly_2024-2026.csv`).

> **Huomio sisäyksikön datasta:** Netatmo-sääaseman sisäyksikkö sijaitsee kahvihuoneessa, joten sen sisäilmamittaukset (sisälämpötila, sisäkosteus, CO₂ ja melu) eivät ole maatiladataa eikä niitä ole mukana tässä aineistossa (eikä niitä tule käyttää maatila-analyyseissa). Aineistossa on mukana vain ulkoantureiden mittaukset (lämpötila, ilmankosteus, sademäärä, tuuli ja puuskat) sekä ulkoilmaa vastaava ilmanpaine (`pressure_hpa`).

Tehtävänäsi on tutkia Pythonilla (Google Colabissa, tekoälyä vapaasti apuna käyttäen), **miten Mustialan oman Netatmo-sääaseman tuntikohtainen data vertautuu Ilmatieteen laitoksen Jokioisten Ilmalan dataan ja kuinka hyödyllistä se on lisädatana maatilan data-analyyseissa** (esimerkiksi peltotöiden ja traktoridatan, kasvukauden ja hallariskin seurannan tai navettaolosuhteiden ja lypsykarjan tarkastelussa).

## Analyysin ohjeet

Voit hyödyntää analyysissa kuvaajia ja **tulkita graafisia tuloksia itse** — kaikkea ei ole pakko laskea täysin numeerisina tilastollisina tunnuslukuina, kunhan kuvaajat ovat selkeitä ja perustelet havaintosi niiden pohjalta. Halutessasi voit toki laskea myös numeerisia tunnuslukuja (esim. keskimääräinen ero, kumulatiiviset summat tai korrelaatio) tulkinnan tueksi.

Etene esimerkiksi seuraavien vaiheiden kautta: Huom! Tässä on paljon asioita ihan vain inspiraatioksi, eikä vertailun tarvitse olla näin laaja.

1. **Aineistojen tutkiminen, aikaleimojen yhteensovitus ja datan kattavuus**
   - Tutki ensin kummankin tiedoston rakenne, muuttujat, yksiköt ja aikavälit. Huomioi Jokioisten CSV-tiedostossa aiemmista harjoituksista tutut siivoustarpeet (sarakenimien lainausmerkit/välilyönnit, puuttuvat arvot `-`-merkillä, paikallinen aikaleima vs. UTC).
   - Tarkastele **aineiston kattavuutta ja mahdollisia katkoksia** vuosina 2024–2026: onko Mustialan Netatmo-asemassa ollut pidempiä käyttökatkoja tai yksittäisten antureiden puutoksia verrattuna viralliseen FMI-sääasemaan?
   - Yhdistä tuntikohtaiset aineistot aikaleiman perusteella yhteiselle tarkastelujaksolle (tarkista aikavyöhykkeiden `UTC` / `Europe/Helsinki` yhteensopivuus).

2. **Vertailevat analyysit maatilan data-analytiikan näkökulmasta**
   - **Lämpötila — vuodenaikojen ja vuorokaudenajan vaihtelu:** Miten Netatmon ja Jokioisten tuntikohtaiset lämpötilat vertautuvat eri vuodenaikoina (talvi vs. kesä) ja **eri kellonaikoina (yö vs. keskipäivä)**? Näkyykö lämpötiloissa systemaattista eroa, mistä se voisi johtua, ja miten se vaikuttaa toisaalta **tehoisaan lämpösummaan (> +5 °C)** ja toisaalta **kevään yöpakkasten (hallan)** havaitsemiseen?
   - **Sademäärä talvella ja kasvukaudella:** Miten sademäärät vertautuvat pakkasjaksoina (talvella) verrattuna kasvukausiin (2024–2026)? Löytyykö kesäkuukausilta selkeitä paikallisia sade-eroja tai tuntikohtaisia rankkasadehuippuja Mustialan ja Jokioisten välillä, ja mikä merkitys niillä on maatilan peltotöiden, pellon kantavuuden tai traktoridatan analysoinnin kannalta?
   - **Ilmanpaine:** Kuinka hyvin Netatmon ilmanpaine (`pressure_hpa`) vastaa Jokioisten ilmanpainetta?
   - **Netatmon lisämuuttujat (ilmankosteus, tuuli ja puuskat):** Netatmo-aineisto sisältää tuntikohtaisen ilmankosteuden ja tuulen, joita Jokioisten CSV-tiedostossa ei ole. Tarkastele niiden arvoja, vuorokausivaihtelua ja mahdollista **muutosta vuosien 2024–2026 välillä** kriittisesti maatilan sovellusten näkökulmasta (esim. kasvinsuojeluruiskutuksen tuntikohtaiset tuulirajat, tai lämpötilan ja kosteuden käyttö karjan tuntikohtaisessa lämpöstressi-indeksissä THI).
   - *Vapaavalintainen syvennys:* Jos haluat verrata myös ilmankosteutta, tuulennopeutta ja THI-huippuja (tai loppuvuoden 2026 päiviä) suoraan Jokioisten Ilmalan mittauksiin, voit hakea Jokioisten vastaavat tuntihavainnot Ilmatieteen laitoksen avoimen datan rajapinnasta [4. luennon säädatatyökirjan](lecture4/fmi_weather_data.ipynb) tavoin.

3. **Johtopäätökset lisädatan hyödyllisyydestä**
   - Missä tilanteissa ja minkä muuttujien osalta Mustialan oma Netatmo-asema tuo aidosti lisäarvoa virallisen FMI-aseman rinnalla?
   - Missä tilanteissa Netatmo-data voi johtaa harhaan, ja mitä rajoitteita (esim. antureiden sijoitus ja suojaus, mittaustekniikka, antureiden ikääntyminen/ryömintä, käyttökatkot, kalibrointitarve) on huomioitava ennen sen käyttöä maatilan data-analyyseissa?

## Esitys 7. luennolla ja palautus

Valmistele **noin 5 minuutin esitys**, jossa esittelet:
1. **Keskeiset havaintosi ja johtopäätöksesi** (tuottamiesi kuvaajien avulla) Netatmo-datan hyödyllisyydestä maatilan data-analyyseissa.
2. **Python-toteutuksesi**, jolla havainnot tuotettiin (keskeiset vaiheet datan lukemisesta ja siivouksesta vertailukuvaajiin).

**Esitykset pidetään [7. luennolla 9.12.2026](Luennot.md#7-luento-9122026).** 7. luennolla ei ole muuta sisältöä kuin viikkotehtävän 6 esitykset ja niihin liittyvä keskustelu. Esityksen voi pitää suoraan selkeästä Colab-työkirjasta tai muutaman dian ja koodinäkymän avulla. Jos ryhmänne ei pääse esittämään luennolle, tehkää esityksestä video ja palauttakaa se Moodlessa.

## Aloituskoodi

Alla olevalla aloituskoodilla pääset lukemaan molemmat tuntikohtaiset aineistot Colabissa:

```python
import pandas as pd

url_netatmo = "https://raw.githubusercontent.com/hamk-uas/farmdata/refs/heads/main/2026/assets/Netatmo_Mustiala_hourly_2024-2026.csv"
url_fmi = "https://raw.githubusercontent.com/hamk-uas/farmdata/refs/heads/main/2026/assets/Jokioinen%20Ilmala_%201.1.2020%20-%2027.10.2026.csv"

df_netatmo = pd.read_csv(url_netatmo, parse_dates=["timestamp_utc"])
print("Netatmo Mustiala (tuntidata):")
print(df_netatmo.info())
print(df_netatmo.head().to_string())

df_fmi = pd.read_csv(url_fmi, na_values=["-"])
df_fmi.columns = df_fmi.columns.str.replace('"', '', regex=False).str.strip()
print("\nJokioinen Ilmala (tuntidata):")
print(list(df_fmi.columns))
print(df_fmi.head().to_string())
```

## Vapaaehtoinen: Netatmo-datan hakeminen suoraan API-rajapinnasta

CSV-tiedoston (`Netatmo_Mustiala_hourly_2024-2026.csv`) käyttäminen riittää täysin tähän tehtävään. Jos olet kiinnostunut kokeilemaan datan hakemista suoraan **Netatmo Weather API -rajapinnasta** (esimerkiksi tuoreimpien mittausten tai vielä tiheämmän `30min`- tai `max`-aikaresoluution hakemiseksi), voit käyttää alla olevaa koodia CSV-tiedoston sijaan. Tämä on **täysin vapaaehtoista**.

**API-avain annetaan Moodlessa.** Syötä Moodlesta saamasi avain koodin alkuun ennen ajamista (älä jaa API-avaimia julkisesti, esim. GitHubissa).

Alla oleva koodi:
- hakee vain ulkoantureiden mittaukset (lämpötila, ilmankosteus, sademäärä, tuuli ja puuskat) sekä ilmanpaineen — **kahvihuoneen sisäilmamittaukset (sisälämpötila, sisäkosteus, CO₂ ja melu) jätetään pois**,
- jakaa haun API:n rajojen mukaisiin aikaikkunoihin ja käsittelee tyhjät katkosjaksot sekä tilapäiset yhteysvirheet,
- siivoaa aikaleimat vastaamaan Ilmatieteen laitoksen tuntimerkintää (tunnin loppuaika `HH+1:00`), muuntaa aikavyöhykkeen (`Europe/Helsinki`) ja muuntaa tuulennopeudet yksiköstä `km/h` yksikköön `m/s`.

```python
import datetime
import json
import time
import urllib.parse
import urllib.request
import pandas as pd

# Liitä Moodlessa annettu API-avain (Access token) tähän (jätä tyhjäksi, jos käytät CSV-tiedostoa)
NETATMO_ACCESS_TOKEN = ""

# Mustialan Netatmo-aseman ja ulkomoduulien tunnisteet
DEVICE_ID = "70:ee:50:a4:2d:10"  # Pääyksikkö (käytetään vain ilmanpaineeseen, ei kahvihuoneen sisädataan)
MODULES = [
    ("02:00:00:a2:78:10", "Temperature,Humidity", ["temp_c", "humidity_pct"]),
    ("05:00:00:0a:d0:da", "sum_rain", ["rain_mm"]),
    ("06:00:00:07:3e:8a", "WindStrength,WindAngle,GustStrength,GustAngle",
     ["wind_kmh", "wind_angle_deg", "gust_kmh", "gust_angle_deg"]),
    (None, "Pressure", ["pressure_hpa"]),
]

# Valitse haettava aikaväli ja aikaresoluutio ("1hour", "30min" tai "max")
START_UTC = datetime.datetime(2026, 1, 1, 0, 0, tzinfo=datetime.timezone.utc)
END_UTC = datetime.datetime(2026, 12, 2, 23, 0, tzinfo=datetime.timezone.utc)
SCALE = "1hour"


def fetch_netatmo_clean(start_utc, end_utc, token, scale="1hour"):
    """Hakee Mustialan ulkosäädatan Netatmo API:sta ja siivoaa sen valmiiksi DataFrameksi."""
    if not token:
        raise ValueError("Lisää Moodlessa annettu NETATMO_ACCESS_TOKEN ennen koodin ajamista.")

    # Rajapinta palauttaa enintään 1024 havaintoa/kutsu -> valitaan sopiva ikkunakoko
    step_days = {"1hour": 40, "30min": 20, "max": 3}.get(scale, 30)
    dfs = []

    for module_id, types, cols in MODULES:
        # "max"-resoluutiolla sademoduulin tyyppi on "Rain", muilla "sum_rain"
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
            # Tyhjät katkosjaksot palautuvat API:sta listana [], eivät sanakirjana {}
            if isinstance(body, dict):
                for ts_str, vals in body.items():
                    ts = pd.Timestamp(int(ts_str), unit="s", tz="UTC")
                    # Siivous: 1hour-tasolla Netatmo antaa keskipisteen HH:30 -> kohdistetaan FMI:n HH+1:00-tuntiin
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

    # Yhdistetään moduulit ja tehdään lopullinen siivous (aikavyöhyke, yksiköt, duplikaattien poisto)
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

