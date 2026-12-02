## Lecture notes / Luentomuistiinpanot

- [Exploiting agricultural data - Programmatic data analysis (English)](2026/Lectures.md)
- [Maatalouden datan hyödyntäminen - Ohjelmallinen data-analyysi (Finnish)](2026/Luennot.md)

Lecture notes link to weekly exercises.\
Luentomateriaaleissa on linkit viikkotehtäviin.

## Data attribution / Aineistojen lähteet ja lisenssit

### Finnish Meteorological Institute (FMI) / Ilmatieteen laitos

The weather station observation CSV files and FMI-derived plots in [`2026/assets/`](2026/assets/) contain subsets of **Finnish Meteorological Institute Open Data (weather and radiation observations)**, licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/) ([FMI open data licence](https://en.ilmatieteenlaitos.fi/open-data-licence)):

- `2026/assets/Jokioinen Ilmala_ 1.1.2019 - 31.12.2019.csv`
- `2026/assets/Jokioinen Ilmala_ 1.1.2020 - 27.10.2026.csv`
- `2026/assets/Seinäjoki Pelmaa_ 1.1.2020 - 27.10.2026.csv`
- `2026/assets/Hämeenlinna Katinen 1.1.2022 - 31.12.2023.csv`
- `2026/assets/fmi_weather.png`, `2026/assets/fmi_radiation.png` (visualizations of FMI Open Data weather and radiation observations)

Kansiossa [`2026/assets/`](2026/assets/) olevat yllä listatut sääasema-aineistot ja kuvaajat perustuvat **Ilmatieteen laitoksen avoimeen dataan (sää- ja säteilyhavainnot)**, joka on lisensoitu [Creative Commons Nimeä 4.0 Kansainvälinen (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/deed.fi) -lisenssillä ([Ilmatieteen laitoksen avoimen datan lisenssi](https://www.ilmatieteenlaitos.fi/avoin-data-lisenssi)). Tiedostot ovat asemakohtaisia poimintoja alkuperäisestä aineistosta.

## For teachers

### Linking documents

You can link from one Markdown file to another. GitHub also enables deeplinking to section headings, and this works both for linking from Moodle to a section as well as for linking between Markdown files. You might want to keep the section headings simple so that they do not need to be modified, and give detail the text.

You can obtain the deep links from GitHub by pointing at the heading, and obtaining the deep-link by right-clicking the chain icon on its left side and by copying the link. The link is of form like `https://github.com/hamk-uas/farmdata/blob/main/2026/Luennot.md#1-luento-28102026`. If you link from another Markdown file in the same folder, you can use a relative link `Luennot.md#1-luento-28102026`. Relative links are better in the sense that even if the repository is moved or renamed, the links continue to work. You can also link to a subfolder, for example the repo's README (the current file) would use the relative link `2026/Luennot.md#1-luento-28102026`. Linking through a parent folder would work as `../2026/Luennot.md#1-luento-28102026`, for example to link to the previous year's lecture notes in 2027.

### Adding images to Markdown

Store images in organized subdirectories under `2026/assets/` or in the current year's equivalent folder. Supported formats: PNG, JPG, GIF, SVG.

To include an image in a Markdown file, use the following syntax:

```markdown
![alt text](image_path)
```

**Important:** Image paths are relative to the location of the Markdown file itself, not the repository root.

**Examples:**

1. **For files in the repository root (e.g., README.md):**
   ```markdown
   ![A farm landscape](2026/assets/farm.png)
   <img src="2026/assets/analyzing-data/media/image5.png" style="width:5.83333in;height:3.36458in" />
   ```

2. **For files in `2026/` subdirectory (e.g., Lectures.md, Harjoitus1.md):**
   ```markdown
   ![A farm landscape](assets/farm.png)
   <img src="assets/analyzing-data/media/image5.png" style="width:5.83333in;height:3.36458in" />
   ```

3. **For files in nested subdirectories, use `../` to go up:**
   ```markdown
   ![Example](../assets/analyzing-data/media/image5.png)
   ```
