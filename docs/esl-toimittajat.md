# ESL-toimittajat: monikanavaisuus nyt ja visio tulevaisuudesta

[← Takaisin etusivulle](../README.md)

## Tiivistelmä

Sähköinen hintalappu (ESL) ei ole enää pelkkä hintanäyttö. Kaikki suuret toimittajat rakentavat siitä **myymälän tietoalustaa**, joka:

- vie hinnat ja tuotetiedot samasta lähteestä hyllyyn, verkkokauppaan ja kassalle
- ohjaa keräilijän oikeaan hyllypaikkaan vilkuttamalla lappua
- antaa hyllypaikoille sijainnin (lappu on hyllyn "koordinaattipiste")
- yhdistää kamera-, robotti- ja anturidatan samaan näkymään
- muuttaa hyllyn reunan mainospinnaksi.

Tämän selvityksen käyttötapauksessa ESL on erityisen tärkeä, koska **hyllypaikka määritellään hintalapusta**. ESL:n tunniste ja sijainti ovat suorin linkki planogrammiin ja realogrammiin. → [Hyllypaikkalogiikka](hyllypaikkalogiikka.md)

## Toimittajat lyhyesti

| Toimittaja | Kotipaikka | Mittakaava | Painopiste 2026 |
|---|---|---|---|
| **Vusion** (ent. SES-imagotag) | Ranska | Liikevaihto 1 527 milj. € vuonna 2025 (+51 %), josta lisäarvopalvelut 211 milj. € | Walmart (EdgeSense) ja Carrefour (kaikki Ranskan hyper- ja supermarketit 2030 mennessä) |
| **Hanshow** | Kiina | – | Hyllystä myymälän digitaaliseksi kaksoseksi (NexShelf) |
| **Pricer** | Ruotsi | Yli 380 milj. lappua asennettu, yli 28 000 myymälää; Plaza-pilvessä yli 6 000 myymälää | Pilvialusta Plaza ja hyllyn reunan näyttöpinta Avenue |
| **SOLUM** | Etelä-Korea | Yli 350 milj. lappua yli 50 000 myymälässä | "Retail in Sync": ESL, kamerat, näytöt ja anturit yhdelle alustalle |
| **Ithina** (Displaydata, Agile Displays, Altierre) | USA | Yli 50 milj. kytkettyä päätelaitetta | Uusi yhtiö (helmikuu 2026), taustalla mm. Zebra |
| Muita | – | – | Mm. ZKONG ja Minew (ei arvioitu tässä) |

## Monikanavaisuus nyt

| Kyvykkyys | Vusion | Hanshow | Pricer | SOLUM |
|---|---|---|---|---|
| Hinnat keskitetysti kaikkiin kanaviin | Kyllä (Walmart: keskitetty järjestelmä) | Kyllä | Kyllä (Plaza) | Kyllä (AIMS SaaS, Competera-hinnoittelu) |
| Verkkotilausten keräily vilkuttamalla lappua | Kyllä – Walmartin Pick to Light, Stock to Light ja Shop to Light | Ei löydetty julkista tietoa | Ei löydetty julkista tietoa | Kyllä – kumppanuus Rynlyn kanssa |
| Hyllyn tila (kamera tai robotti) | Captana-kamerat, EdgeSense-kiskot | NexShelf | Ei omaa ratkaisua löydetty | Vision AI -kamerat; Simben robotit integroitu Newton-ESL:ään Euroopassa |
| Sijainti ja digitaalinen kaksonen | EdgeSense | Nebular Ultra -lappu toimii sijaintipisteenä; 3D-näkymä; yhteistyö Microsoftin kanssa | Ei löydetty | SOLUM Store Platform |
| Asiakkaan sovellus löytää tuotteen | – | Älykärry tuo asiakkaan sijainnin kaksoseen | – | – |
| Hyllyn reunan mainonta | Kyllä | Kyllä (palkittu retail media -ratkaisu 2026) | Avenue (kaupallinen 2026) | Newton Play ja 32" e-paperi |

**Suomesta esimerkki:** S-ryhmän S-ostoslista-sovelluksella asiakas voi vilkuttaa tuotteen sähköistä hintalappua hyllyn reunassa ja löytää tuotteen (kesäkuu 2026). Pricer sai vuoden 2025 lopulla tilauksen siirtää "johtavan pohjoismaisen päivittäistavaraketjun" kaikki myymälät Plaza-pilveen (ketjua ei nimetty).

## Visio tulevaisuudesta

| Toimittaja | Mitä toimittaja itse sanoo tavoittelevansa | Arvio |
|---|---|---|
| **Vusion** | Noin 3 mrd. € liikevaihto vuonna 2030, josta lisäarvopalveluja 1,2 mrd. € (40 %). Painopisteet: myymälän tuottavuus, konenäkö, paikallinen verkkokauppa ja retail media. | Vahvin näyttö laajasta käyttöönotosta (Walmart). Riippuvuus muutamasta suuresta asiakkaasta on riski. |
| **Hanshow** | Myymälän digitaalinen kaksonen, jossa hylly on "reaaliaikainen datamoottori". Uusi Nebular Lux -lappu kerää huonevaloa ja kuluttaa yhtiön mukaan noin 46 % vähemmän energiaa. | Kunnianhimoisin visio. Ei julkaistuja tuloksia laajasta käytöstä Euroopassa. |
| **Pricer** | "Haluttu kumppani myymälän viestinnässä ja digitalisaatiossa". Siirtää asiakkaita Plaza-pilveen ja kaupallistaa Avenuen. | Pohjoismaissa vahva asennuskanta. Tilauskanta laski vuoden 2025 lopussa (581 vs. 916 milj. kruunua Q4). |
| **SOLUM** | Erilliset laitteet yhdeksi "myymäläälyksi" (Store Intelligence). Esimerkkinä umpeutuvan päiväyksen mukaan alentuva hinta. | Avoimin kumppaniverkosto (robotiikka, hinnoittelu, keräily). |
| **Ithina** | Tekoälyalusta, joka ohjaa työtä tunnisteiden, näyttöjen ja työnkulkujen kautta myös varastoissa ja tehtaissa. | Liian uusi arvioitavaksi. |

## Mitä tämä tarkoittaa realogrammin ja robotiikan kannalta (arvio)

1. **Hintalapun sijainti on avain.** Jos ESL-järjestelmä tietää lapun sijainnin hyllyllä, hyllypaikat saadaan suoraan. Kysy toimittajalta: millä tarkkuudella, kuinka usein ja minkä rajapinnan kautta sijainti on saatavilla?
2. **Vilkutus toimii robotin ja ihmisen yhteisenä merkkinä.** Sama "Pick to Light" -toiminto, joka ohjaa keräilijää, voi ohjata robottia tai varmistaa kameralla, että oikea lappu vilkkuu.
3. **Avoin rajapinta ennen ominaisuuksia.** Toimittajan omat kamerat ja robotit lukitsevat ekosysteemiin. SOLUMin kumppanimalli ja Data Actin vaatimus datan saatavuudesta (12.9.2026 alkaen) puoltavat avoimuutta. → [Sääntely](saantely.md)
4. **Paristot ja sääntely.** EU:n akkuasetuksen 11 artikla (18.2.2027) koskee tuotteita, joissa on kannettava akku tai paristo. Sen soveltuminen ESL-lappuihin kannattaa varmistaa toimittajalta. Energiaa keräävät laput (esim. Nebular Lux) voivat vähentää paristojen vaihtoa.

## Vertailukysymykset hankintaan

| Kysymys | Miksi |
|---|---|
| Saako lappujen sijainti- ja tilatiedon rajapinnasta reaaliajassa? | Hyllypaikkalogiikka ja realogrammi |
| Voiko vilkutusta ohjata kolmannen osapuolen sovelluksesta tai robotista? | Keräily ja robotiikka |
| Onko kamera- ja robottidata omassa vai avoimessa muodossa? | Toimittajalukko |
| Mikä on päivitysviive hinnanmuutokselle ja sadoille tuhansille lapuille? | Kampanjat ja hävikkialennukset |
| Miten järjestelmä täyttää CRA:n ja radiolaitedirektiivin kyberturvavaatimukset? | Sääntely 2025–2027 |
| Paristojen elinikä, vaihto ja akkuasetuksen vaatimukset? | Ylläpitokustannus ja sääntely |

Lähteet: ks. [lahteet.md](lahteet.md#laajennus-esl-toimittajat).
