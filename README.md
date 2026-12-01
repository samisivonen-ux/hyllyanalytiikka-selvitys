# Hyllyanalytiikka: realogrammi mobiilikuvauksesta, kameroista ja hyperspektristä

Selvitys siitä, missä kuva-analytiikka on joulukuussa 2026, kun tavoitteena on tunnistaa päivittäistavarakaupan hyllyistä tuotteet, hyllypaikat ja täyttöaste – ja tuottaa planogrammin ja sähköisten hintalappujen (ESL) tueksi **realogrammi useamman kerran päivässä**. Pitkän aikavälin tavoite on mahdollistaa hyllytäyttö- ja keräilyrobotiikka myymälöissä.

> **Tila:** selvitys, ei toteutus. Perustuu julkisiin lähteisiin (tarkistettu 1.12.2026). Omat arviot on merkitty dokumenteissa sanalla *arvio*.

## Käyttötapaus

- Kuvaus **puhelimella käsivaralta, ilman lisävaloa** (iPhone ja LiDAR), lisäksi **kiinteät ja PTZ-valvontakamerat** sekä **hyperspektrikamera**.
- **Hyllypaikka** alkaa hintalapun oikeasta reunasta (lappu alhaalla tai ylhäällä vasemmalla) ja päättyy seuraavaan lappuun tai hyllyn päähän.
- Ratkaisun on sopeuduttava todellisuuteen: tuotteet vaihtavat paikkaa ja asentoa, laput siirtyvät tai putoavat, kampanjapakkaukset muuttavat ulkonäköä, tuotteita on osin avatuissa pahvikoteloissa, kelmutettuina, lasivitriineissä, piikeissä, viistoilla hyllyillä ja massatuotepaikoilla läjinä.

## Keskeiset johtopäätökset

1. **YOLO ei ole kuollut, mutta arkkitehtuuri on muuttunut.** Yksi kaikki tuotteet tunteva malli on korvautunut putkella: yleinen ilmaisin (YOLO26 / RF-DETR) → tuotetunnistus kuvavertailulla (hienosäädetty DINOv3) → geometria (LiDAR, Depth Anything 3) → poikkeukset kielimallille. Uusi kampanjapakkaus lisätään referenssikuvana, ei uudelleenkoulutuksena. → [Mallit](docs/mallit-nykytila.md)
2. **Hyllypaikat lasketaan yhdistämällä, ei yhdestä kuvasta.** Havaitut laput sovitetaan planogrammiin, aiempiin skannauksiin ja ESL-tietoon. Pudonnut lappu saa päätellyn hyllypaikan ja tehtävän. → [Hyllypaikkalogiikka](docs/hyllypaikkalogiikka.md)
3. **Täyttöaste on kaksi lukua:** etureunan täyttö (2D) ja syvyystäyttö (3D). LiDARin todellinen arvo on syvyydessä ja mittakaavassa, ei tunnistuksessa. → [Täyttöaste](docs/tayttoaste.md)
4. **Mobiilikuvaus** tallentaa värikuvan, syvyyden ja kameran asennon, joista kootaan mittakaavainen kuva hyllystä. Puhelin ohjaa kuvaajaa, pilvi analysoi. → [Mobiilikuvaus](docs/mobiilikuvaus.md)
5. **Hyllyn reunan kamerat ovat kypsää tekniikkaa** (esim. Focal × Morrisons, VusionGroup Captana × Carrefour). **PTZ** sopii karkeaan aukko- ja tilavuusseurantaan, ei tuotetason realogrammiin. → [Kiinteät ja PTZ-kamerat](docs/kiinteat-ja-ptz-kamerat.md)
6. **Hyperspektri** sopii tuoreuden arviointiin, ei tunnistukseen eikä täyttöasteeseen. Myymälän LED-valo ei juuri sisällä lähi-infrapunaa, joten tarvitaan oma valaistus – monispektri voi riittää. → [Hyperspektri](docs/hyperspektri.md)
7. **Robotiikka:** skannausrobotit ovat laajassa käytössä, juomien täyttö kylmäkaapin takaa on tuotannossa Japanissa, ja humanoidit ovat etäohjattuja pilotteja. Kylmäjuomat on luonteva ensimmäinen tuoteryhmä. → [Realogrammi ja robotiikka](docs/realogrammi-ja-robotiikka.md)

## Laajennus: myymälän teknologiaympäristö, robotiikka ja sääntely (1.12.2026)

8. **Ohjelmisto ja data ovat kasvaneet tasaisemmin kuin pääomaa vaativa laitteisto.** Kassaton kauppa, älykärryt ja keskitetyt robottivarastot ovat vetäytyneet (Amazon, Instacart Caper, Kroger × Ocado), kun taas ESL-alustat ja hyllydata kasvavat. → [Myymäläteknologiat](docs/myymalateknologiat.md)
9. **ESL-lappu on muuttumassa myymälän data- ja sijaintialustaksi:** Pick to Light, robottien havainnot ESL-järjestelmään (Simbe × SOLUM) ja hyllykamerat (VusionGroup). Hankinnassa ratkaisevat avoimet rajapinnat ja datan omistus. → [ESL-toimittajat](docs/esl-toimittajat.md), [Digital signage](docs/digital-signage.md)
10. **Syvyysanturi kuuluu kuvaajalle, ei hyllyyn.** Hyllyyn asennetut ToF- ja painoanturit jäivät kapeiksi; Amazonin uusin Just Walk Out toimii pelkillä kameroilla. → [ToF ja paineanturit](docs/tof-ja-painesensorit.md)
11. **Sääntely suosii hyllyn tilan mittaamista, ei työntekijän seurantaa.** Tekoälyasetuksen työelämää koskevat vaatimukset, CRA, NIS2 ja työelämän tietosuojalaki kannattaa huomioida jo suunnittelussa. → [Sääntely](docs/saantely.md)
12. **Robotiikka:** havainnointi skaalautuu tuhansiin robotteihin, täyttö toimii rajatussa tilassa (FamilyMart koko ketjuun 2027), humanoidit ovat ohjattuja pilotteja. Tutkimuksen mukaan paraskin myymälän täyttörobotti on yhä ihmistä hitaampi. → [Pilotit](docs/hyllyrobotiikka-pilotit.md), [Tutkimus](docs/tutkimus-ja-rahoitus.md)
13. **Puettava kamera voi tuottaa realogrammin työn sivutuotteena.** Augmodon mukaan noin 80 % älylasien arvosta oli dataa, jonka sai rintakameralla. → [Älylasit](docs/alylasit-ja-puettavat.md)
14. **Humanoideihin virtaa ennätysmäärä rahaa**, mutta päätökset, jotka kannattavat kaikissa tulevaisuuskuvissa, ovat realogrammi, avoimet rajapinnat ja yksityisyyden suoja. → [Konferenssit ja skenaariot](docs/konferenssit-ja-skenaariot.md)
15. **Mittaa hyllyä, älä ihmistä.** Tutkimusnäytön mukaan tiimikannustin ja vakaa työvuorosuunnittelu tehostavat, sähköinen suorituksen seuranta ei. → [Myymälätyön tehokkuus](docs/myymalatyon-tehokkuus.md)
16. **Suomen pitkissä logistiikkaketjuissa** suurin vipu on myymälän havaittu hyllytila täydennyksen ja keräilyn ohjauksessa. → [Suomen logistiikkaketjut](docs/suomen-logistiikkaketjut.md)

> Laajennuksen lähdeluettelo on osin kesken: robotiikan, tutkimuksen ja älylasien lähteet on linkitetty, muiden täydennetään seuraavassa päivityksessä. Ks. [lähteet](docs/lahteet.md#laajennus-1122026).

## Kokonaisarkkitehtuuri

```mermaid
flowchart TB
    subgraph KAAPPAUS[Kaappaus]
        M[iPhone: väri + LiDAR + asento]
        K[Hyllyn reunan kamerat]
        P[PTZ- ja kattokamerat]
        H[Hyperspektri / monispektri<br/>tuoreosasto]
    end
    subgraph RAKENNE[Rakenne]
        S[Hyllytasot ja oikaisu]
        L[Hintalaput: EAN, hinta, ESL-ID]
        HP[Hyllypaikat]
    end
    subgraph TUNNISTUS[Tunnistus]
        D[Yleinen ilmaisin<br/>YOLO26 / RF-DETR]
        E[Tuotetunnistus<br/>DINOv3 + vektorihaku]
        G[Geometria<br/>LiDAR + Depth Anything 3]
        V[Poikkeukset<br/>VLM + ihminen]
    end
    subgraph YHD[Yhdistäminen]
        PL[Planogrammi]
        ESL[ESL ja näytöt]
        POS[Kassadata]
        RG[(Realogrammi)]
    end
    M --> S
    K --> S
    P --> S
    S --> L --> HP
    M --> G --> S
    HP --> D --> E --> RG
    E -. epävarma .-> V --> RG
    PL --> HP
    ESL --> HP
    POS --> RG
    H --> RG
    RG --> T[Tehtävät henkilökunnalle]
    RG --> R[Robotit: täyttö ja keräily]
```

## Sisältö

| Dokumentti | Aihe |
|---|---|
| [docs/mallit-nykytila.md](docs/mallit-nykytila.md) | Ilmaisimet, SAM 3, tuotetunnistus kuvavertailulla, 3D videosta, kielimallit |
| [docs/hyllypaikkalogiikka.md](docs/hyllypaikkalogiikka.md) | Hintalapusta hyllypaikaksi, puuttuvat laput, kalustekohtaiset säännöt, pseudokoodi |
| [docs/tayttoaste.md](docs/tayttoaste.md) | Etureunan ja syvyyden täyttö, LiDARin rajat, erikoistapaukset, validointi |
| [docs/mobiilikuvaus.md](docs/mobiilikuvaus.md) | Kuvausohje, puhelimen ja pilven työnjako, tietosuoja |
| [docs/kiinteat-ja-ptz-kamerat.md](docs/kiinteat-ja-ptz-kamerat.md) | Hyllykamerat, kattokamerat, PTZ, työelämän yksityisyys |
| [docs/hyperspektri.md](docs/hyperspektri.md) | Käyttökohteet, valaistusongelma, monispektri, laitteet |
| [docs/realogrammi-ja-robotiikka.md](docs/realogrammi-ja-robotiikka.md) | Tietomalli, lähteiden yhdistäminen, robotiikan tila ja polku |
| [docs/myymalateknologiat.md](docs/myymalateknologiat.md) | Myymälätekniikka laajasti: ESL, RFID, paikannus, kassat, automaattivarastot, elinkaarensa päässä olevat ratkaisut |
| [docs/digital-signage.md](docs/digital-signage.md) | Digital signage myymälätyön tehostajana ja retail mediana |
| [docs/esl-toimittajat.md](docs/esl-toimittajat.md) | ESL-toimittajien syvävertailu: monikanavaisuus nyt ja visio |
| [docs/tof-ja-painesensorit.md](docs/tof-ja-painesensorit.md) | Mitä tapahtui ToF-, paino- ja lattia-antureille |
| [docs/saantely.md](docs/saantely.md) | EU:n tekoälyasetus, CRA, NIS2, RED, konedirektiivi, Data Act, tietosuoja |
| [docs/hyllyrobotiikka-pilotit.md](docs/hyllyrobotiikka-pilotit.md) | Hyllytysrobotiikan pilotit ja lopputulemat 2024–2026 |
| [docs/tutkimus-ja-rahoitus.md](docs/tutkimus-ja-rahoitus.md) | Akateeminen ja EU-rahoitteinen tutkimus: historia, nykytila, suositukset |
| [docs/alylasit-ja-puettavat.md](docs/alylasit-ja-puettavat.md) | Älylasit ja puettavat kamerat datan keruussa ja työn ohjauksessa |
| [docs/konferenssit-ja-skenaariot.md](docs/konferenssit-ja-skenaariot.md) | NRF, EuroShop, GTC, rahoitus ja vaihtoehtoiset tulevaisuuskuvat |
| [docs/myymalatyon-tehokkuus.md](docs/myymalatyon-tehokkuus.md) | Tutkimusnäyttö kannustimista ja mittaamisesta |
| [docs/suomen-logistiikkaketjut.md](docs/suomen-logistiikkaketjut.md) | Pitkien logistiikkaketjujen tehostaminen Suomessa |
| [schema/realogrammi.schema.json](schema/realogrammi.schema.json) | Luonnos realogrammin hyllypaikkahavainnon tietomalliksi |
| [docs/lahteet.md](docs/lahteet.md) | Lähteet |

## Seuraava askel (ehdotus)

Ennen arkkitehtuuri- tai toimittajavalintoja: kuvataan iPhone Prolla muutama hyllyväli eri kalustetyypeistä usealta päivältä ja verrataan hyllypaikkalogiikkaa ja täyttömittareita käsin laskettuun (ks. [validointi](docs/tayttoaste.md#validointi)).
