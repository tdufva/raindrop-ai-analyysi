# Raindrop AI analyysi

Interaktiivinen, suomenkielinen katsaus Tomi Slotte Dufvan kuratoimaan AI-kirjanmerkkikokoelmaan. Seitsemän näkymää yhdistävät tallennushistorian, temaattisen analyysin, muuttuvat väitteet, perustavat kysymykset, ehdolliset tulevaisuudet, menetelmät ja APA 7 -lähteet.

Julkinen sivusto: https://tdufva.github.io/raindrop-ai-analyysi/

## Aineisto ja rajat

Poiminta 8.12.2026, analyysi 9.12.2026. Yhteensä 874 kirjanmerkkiä: 2021: 41; 2022: 48; 2023: 125; 2024: 146; 2025: 298; 2026: 216. Vuosi tarkoittaa tallennusaikaa UTC-ajassa, ei julkaisuvuotta. Vuosi 2026 on kesken.

Kokoelma ei ole edustava otos tekoälystä tai sen käyttäjistä. Metadatan tarkastelu kattaa koko poiminnan; kokotekstien tarkistus on valikoiva. Teemoille ei esitetä kattavaan koodaukseen perustuvia yleisyyslukuja. Kirjanmerkin tallentaminen ei tarkoita sen väitteiden hyväksymistä. Lähteiden luonne ja tarkistuslähteiden lisääminen erotellaan sivustolla.

Datafeminismi ohjaa vallan, asiayhteyden, moniäänisyyden, kokemuksen ja työn näkyväksi tekemistä. Menetelmäsivu kertoo myös avustajan täydentämistä tageista, katveista ja korjauskanavasta. Raakaluetteloa, yksityisiä muistiinpanoja tai keskustelun muita henkilökohtaisia aiheita ei julkaista.

## Kehitys

Staattinen HTML/CSS/JavaScript, ei asennettavia riippuvuuksia, ulkoisia fontteja tai sovelluksen kävijäseurantaa.

Käynnistä paikallisesti projektikansiossa:

```sh
python3 -m http.server 8765
```

Avaa http://localhost:8765. GitHub Pages julkaisee `main`-haaran juuren. `.nojekyll` pitää julkaisun staattisena.

- `content.js`: analyysi ja bibliografia
- `app.js`: näkymät, vuosivalinta, rajaukset ja lähdehaku
- `styles.css`: responsiivinen toimituksellinen ulkoasu
- `summary.json` ja `years.csv`: vain julkiset koontiluvut
- `DESIGN.md`: ulkoasun ja saavutettavuuden ratkaisut
- `QA.md`: toteutuksen tarkistus

Korjaukset ja lisänäkökulmat: https://github.com/tdufva/raindrop-ai-analyysi/issues

Kuratointi: Tomi Slotte Dufva. Analyysin luonnostelu, lähdevertailu ja toteutus: ChatGPT käyttäjän toimeksiannosta. Alkuperäisten teosten ja tutkimusten tekijät nimetään sivuston lähteissä. Tämä on toimituksellinen katsaus, ei vertaisarvioitu systemaattinen kirjallisuuskatsaus.
