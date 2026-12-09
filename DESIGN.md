# Ulkoasun päätökset

Kolme ennen toteutusta tuotettua konseptikuvaa ohjaavat aikajanaa, väitteiden vertailua ja menetelmäsivua. Ne toimivat sommittelun vertailukohtina; konseptikuvien esimerkkiviitteet eivät ole lähdetietoa.

## Visuaalinen määrittely

- Valkoinen tausta `#ffffff`; tumma petrooli `#073c3e`; koralli `#b64c3c`; viivat `#aebabc`.
- Georgia otsikoissa, järjestelmäfontti leipätekstissä. Ei ulkoisia fonttipyyntöjä.
- Avoin toimituksellinen taitto, ohuet jakoviivat ja suorakulmaiset painikkeet. Ei korttiruudukkoa, kuvapankkikuvia tai koristeellisia grafiikoita.
- Suuri kysymysotsikko, pienempi johdanto, metatiedot, vuosivalinta, kolmiosainen vuosinosto ja avattavat lähderivit.
- Väitteet näkyvät rinnakkaisina sarakkeina; yksityiskohdat avautuvat natiivilla details-elementillä.
- Menetelmät esitetään aineiston rajauksena ja seitsemänä numeroituna käytännön ratkaisuna.

## Toteutus ja saavutettavuus

Kaikki tekstit, painikkeet ja kaaviot ovat aitoa HTML:ää tai SVG:tä. Tarkat datat eivät perustu generoituun kuvaan. Kaavion nolla-akseli ja sama sisältö taulukkona ovat näkyvissä tai avattavissa. Mobiilissa kolme saraketta pinoutuvat lukujärjestykseen, vuosipainikkeet kahteen riviin.

Vuosivalinnoilla ja rajauksilla on aria-pressed-tila, valikossa aria-current, haulla nimilappu, tuloksilla tilailmoitus ja jokaisella näkymällä oma otsikko. Painikkeet ja avattavat rivit toimivat näppäimistöllä. Kohdistus on näkyvä, siirtymälinkki ohittaa valikon ja vähennetyn liikkeen asetus huomioidaan.

Tekstimuutokset suhteessa konseptiin: lähdevirheet ja vuosiluvut korjattiin tarkistetuiksi; kokonaismäärän ja laskennan rajaukset täsmennettiin; oikeat tekstit ovat konseptin esimerkkitekstejä laajempia. Väitteiden määrä kasvoi neljästä kahteentoista. Nämä ovat tarkoituksellisia sisältökorjauksia.
