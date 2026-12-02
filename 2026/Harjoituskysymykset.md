# Harjoituskysymykset tenttiin – Ohjelmoinnin perusteet ja tekoälyn hyödyntäminen

Näiden monivalintakysymysten avulla voit harjoitella kurssin tenttiä varten ja testata, oletko ymmärtänyt ohjelmoinnin ja tekoälyn hyödyntämisen perusasiat. Tarkoituksena ei ole muistaa Python-komentoja ulkoa, vaan ymmärtää, miten ohjelmakoodi toimii ja miten tekoälyä käytetään tehokkaasti ja vastuullisesti ohjelmoinnin apuna.

Mieti ensin oma vastauksesi kuhunkin kysymykseen ja avaa sen jälkeen oikea vastaus ja selitys klikkaamalla **Näytä oikea vastaus ja selitys**.

---

## Kysymys 1

```python
tila = "Koivula"
lehmat = 45
keskituotos = 32.5
```

**Mikä yllä olevassa ohjelmakoodissa on merkkijono (engl. *string*)?**

- a. `lehmat`
- b. `"Koivula"`
- c. `32.5`

<details>
<summary>Näytä oikea vastaus ja selitys</summary>

**Oikea vastaus: b.**

Lainausmerkeissä oleva teksti `"Koivula"` on merkkijono. Yhtäsuuruusmerkin vasemmalla puolella olevat `tila`, `lehmat` ja `keskituotos` ovat muuttujia, `45` on kokonaisluku ja `32.5` on desimaaliluku.

</details>

---

## Kysymys 2

**Tavallisten tekoälychattien rinnalle on tullut itsenäisesti ohjelmia kehittäviä tekoälyagentteja (engl. *AI agents*). Mikä on keskeisin ero ohjelmointiin tarkoitetun AI-agentin ja perinteisen pelkkää tekstiä tuottavan AI-chatin välillä?**

- a. AI-agentti pystyy luomaan lähdekooditiedostoja, ajamaan koodia, testaamaan ohjelman toimintaa ja korjaamaan havaitsemiaan virheitä itsenäisesti, kun taas pelkkä chat antaa koodiehdotuksen käyttäjän kopioitavaksi ja suoritettavaksi.
- b. AI-agentille täytyy aina kirjoittaa valmista Python-koodia, kun taas AI-chatille voi kirjoittaa luonnollisella kielellä.
- c. AI-agentti toimii ilman ohjelmointikieliä, eikä sen tekemää analyysiä voi tarkistaa koodista.

<details>
<summary>Näytä oikea vastaus ja selitys</summary>

**Oikea vastaus: a.**

Perinteinen AI-chat tuottaa keskustelussa tekstiä ja koodileikkeitä, jotka käyttäjä itse kopioi ja ajaa. AI-agentti pystyy tämän lisäksi toimimaan kehitysympäristössä itsenäisemmin: se luo ja muokkaa kooditiedostoja, suorittaa ohjelman, tarkastelee tulosteita tai virheilmoituksia ja korjaa bugeja niiden perusteella.

</details>

---

## Kysymys 3

```python
pinta_ala = 8
# Siemeniä tarvitaan 210 kg hehtaarille
siemenmaara_ha = 210
print("Siemeniä tarvitaan", pinta_ala * siemenmaara_ha, "kg")
```

**Mitä yllä oleva ohjelmakoodi antaa tulosteeksi?**

- a. `Siemeniä tarvitaan 210 kg hehtaarille`
- b. `Siemeniä tarvitaan pinta_ala * siemenmaara_ha kg`
- c. `Siemeniä tarvitaan 1680 kg`

<details>
<summary>Näytä oikea vastaus ja selitys</summary>

**Oikea vastaus: c.**

`#`-merkillä alkava rivi on kommentti, jota Python ei suorita eikä tulosta. `print`-funktiossa lainausmerkeissä olevat tekstit tulostuvat sellaisenaan, ja lainausmerkkien ulkopuolella oleva kertolasku `pinta_ala * siemenmaara_ha` lasketaan muuttujien arvoista (`8 * 210 = 1680`).

</details>

---

## Kysymys 4

```python
lampotila = 6
lampotila = 14
lampotila = lampotila - 4
print(lampotila)
```

**Mitä yllä oleva ohjelmakoodi tulostaa?**

- a. `10`
- b. `6`
- c. `16`

<details>
<summary>Näytä oikea vastaus ja selitys</summary>

**Oikea vastaus: a.**

Python suorittaa koodin rivi kerrallaan ylhäältä alas, ja muuttujan arvo on aina se, joka siihen on viimeksi sijoitettu. Toisella rivillä vanha arvo `6` korvautuu arvolla `14`, ja kolmannella rivillä vanhasta arvosta lasketaan uusi arvo `14 - 4 = 10`, joka tallennetaan samaan muuttujaan.

</details>

---

## Kysymys 5

**Sait analysoitavaksesi yhteistyötilan luottamuksellista tuotanto- ja talousdataa, jota ei saa luovuttaa ulkopuolisille. Haluaisit kuitenkin hyödyntää yleistä tekoälypalvelua apuna Python-koodin kirjoittamisessa. Miten sinun tulee toimia?**

- a. Voit lähettää koko luottamuksellisen aineiston vapaasti mihin tahansa ilmaiseen tekoälypalveluun, koska tekoälypalvelut eivät tallenna tai käsittele käyttäjien lähettämiä tietoja.
- b. Et voi käyttää Pythonia lainkaan luottamuksellisen aineiston analysointiin.
- c. Varmistat ensin luvan sekä tekoälypalvelun käyttöehdot ja tietosuojakäytännöt, tai pyydät tekoälyltä koodin pelkkien sarakkeiden nimien ja keksityn esimerkkidatan avulla lähettämättä itse luottamuksellista dataa palveluun.

<details>
<summary>Näytä oikea vastaus ja selitys</summary>

**Oikea vastaus: c.**

Salassa pidettävää tai yksityistä tietoa ei pidä lähettää tekoälypalveluun varmistamatta ensin lupaa sekä palvelun käyttöehtoja ja tietosuojakäytäntöjä. Python-koodin laatimiseen tekoäly ei yleensä edes tarvitse oikeaa aineistoa: riittää, että kerrot sille tehtävän tavoitteen, taulukon rakenteen ja sarakkeiden nimet tai annat muutaman rivin keksittyä esimerkkidataa.

</details>

---

## Kysymys 6

```python
kokonaissade = sade_ma + sade_ti
sade_ma = 5
sade_ti = 3
print(kokonaissade)
```

**Mitä tapahtuu, kun yllä oleva koodi suoritetaan uudessa, tyhjässä Python Notebookissa?**

- a. Ohjelma tulostaa `8`, koska molempien päivien sademäärät löytyvät samasta koodisolusta.
- b. Ohjelma pysähtyy virheilmoitukseen, koska muuttujia `sade_ma` ja `sade_ti` yritetään käyttää ennen kuin niille on annettu arvot.
- c. Ohjelma tulostaa `0`, koska muuttujilla ei ole vielä arvoja ensimmäisellä rivillä.

<details>
<summary>Näytä oikea vastaus ja selitys</summary>

**Oikea vastaus: b.**

Python-tulkki lukee ja suorittaa koodin rivi kerrallaan ylhäältä alas. Ensimmäisellä rivillä muuttujia `sade_ma` ja `sade_ti` ei ole vielä olemassa, joten suoritus keskeytyy heti virheilmoitukseen (`NameError`). Muuttujille on annettava arvot ennen kuin niitä käytetään laskutoimituksissa.

</details>

---

## Kysymys 7

**Suoritat koodisolun Google Colabissa ja saat virheilmoituksen. Colabin oman Geminin ilmainen käyttökiintiö on täynnä, joten avaat toisen tekoälychatin (esimerkiksi ChatGPT:n tai Clauden) erillisessä selainvälilehdessä. Miten toimit, jotta ulkoinen tekoäly pystyy parhaiten auttamaan virheen korjaamisessa?**

- a. Kirjoitat tekoälylle pelkästään: *"Python-koodini ei toimi Colabissa, korjaa virhe."*
- b. Tyhjennät koko Notebookin ja pyydät tekoälyä kirjoittamaan ohjelman alusta asti uudelleen kertomatta sille käyttämästäsi datasta.
- c. Kopioit tekoälylle suorittamasi koodin, koko virheilmoituksen sellaisenaan sekä tarvittavat tiedot datasta (kuten muuttujien ja taulukon sarakkeiden nimet).

<details>
<summary>Näytä oikea vastaus ja selitys</summary>

**Oikea vastaus: c.**

Ulkoinen tekoälypalvelu ei näe Google Colab -työkirjaasi automaattisesti. Siksi sille kannattaa antaa kontekstiksi sekä oma koodisi, muuttujien ja sarakkeiden nimet että koko virheilmoitus sellaisenaan — virheilmoitus sisältää tekoälylle suoraan käyttökelpoista tietoa virheen syystä ja rivistä, jolla virhe tapahtui.

</details>

---

## Kysymys 8

```python
lampotila = 3

if lampotila < 0:
    print("Pakkasta")
elif lampotila <= 5:
    print("Viileää")
else:
    print("Lämmintä")

print("Tarkistus tehty")
```

**Mitä yllä oleva ohjelmakoodi tulostaa?**

- a. `Viileää` ja seuraavalle riville `Tarkistus tehty`
- b. Pelkästään `Viileää`
- c. `Viileää`, `Lämmintä` ja `Tarkistus tehty`

<details>
<summary>Näytä oikea vastaus ja selitys</summary>

**Oikea vastaus: a.**

Ehtolauseen ehdot tarkistetaan järjestyksessä ylhäältä alas, ja vain ensimmäisen toteutuvan ehdon (`lampotila <= 5`) sisennetty koodilohko suoritetaan. Lopun `else`-lohko ohitetaan. Viimeinen rivi `print("Tarkistus tehty")` ei ole sisennetty, joten se ei kuulu ehtolauseeseen vaan suoritetaan aina.

</details>

---

## Kysymys 9

**Pyydät tekoälyä laskemaan suomalaisesta säädatasta heinäkuun keskilämpötilan. Tekoälyn tuottama Python-koodi suorittuu ilman virheilmoituksia ja tulostaa vastaukseksi `-42.8 °C`. Mitä tästä voi päätellä ja miten tulee toimia?**

- a. Koska Python ei antanut virheilmoitusta, laskutoimitus ja tulos ovat varmasti oikein.
- b. Vaikka koodi meni teknisesti läpi ilman virheilmoitusta, tulos ei ole järkevä: lähtödata ja tekoälyn tekemä koodi täytyy tarkistaa (esimerkiksi virhelukemien tai puuttuvien arvojen osalta), ja tekoälyä voi pyytää selittämään koodin toiminnan.
- c. Python ei pysty käsittelemään negatiivisia ja positiivisia desimaalilukuja samassa sarakkeessa.

<details>
<summary>Näytä oikea vastaus ja selitys</summary>

**Oikea vastaus: b.**

Virheettömästi suoritettu koodi tarkoittaa vain, että Python pystyi ajamaan käskyt — se ei takaa, että lopputulos on sisällöllisesti oikein. Esimerkiksi mittausdatassa olevat virhelukemat, väärä sarake tai tekoälyn tekemä oletus voivat vääristää tuloksen. Tuloksen järkevyyttä on aina arvioitava kriittisesti, ja epäselvissä kohdissa tekoälyä voi pyytää selittämään koodin vaiheet.

</details>

---

## Kysymys 10

```python
lampotila = 18
tuuli = 7

if lampotila > 10 and tuuli < 5:
    print("Sopiva ruiskutussää")
else:
    print("Ei ruiskuteta")
```

**Mitä yllä oleva ohjelmakoodi tulostaa ja miksi?**

- a. `Sopiva ruiskutussää`, koska lämpötila on yli 10 astetta.
- b. Molemmat tekstit, koska toinen ehdoista toteutuu ja toinen ei.
- c. `Ei ruiskuteta`, koska `and`-sanalla yhdistetyistä ehdoista molempien täytyy olla tosia, mutta tuuli ei ole alle 5.

<details>
<summary>Näytä oikea vastaus ja selitys</summary>

**Oikea vastaus: c.**

Kun ehdot yhdistetään sanalla `and`, kokonaisehto on tosi vain silloin, kun molemmat ehdot toteutuvat yhtä aikaa. Vaikka `lampotila > 10` on tosi, `tuuli < 5` on epätosi (`7` ei ole pienempi kuin `5`), joten ohjelma suorittaa `else`-osan.

</details>

