# Mitä tapahtui ToF-antureille, painohyllyille ja muille anturiratkaisuille?

[← Takaisin etusivulle](../README.md)

## Lyhyesti

Syvyysanturit (ToF, stereo, LiDAR) eivät kadonneet. Ne **siirtyivät pois kuluttajalaitteista ja hyllyn jokaisesta paikasta robotteihin ja puhelimiin**. Painoanturit elävät kassattomissa myymälöissä pienten tuotteiden varmistuksessa, mutta Amazonin uusin malli pärjää ilman niitä. Hyllypaikkakohtaiset anturit ovat jääneet kapeaksi ratkaisuksi, koska anturi jokaiseen hyllypaikkaan on kallis asentaa ja ylläpitää (arvio).

## Syvyysanturien kolme perhettä

| Tyyppi | Esimerkki | Mihin käytetään 2026 |
|---|---|---|
| Yksipisteinen ToF-etäisyysanturi | STMicroelectronicsin VL53L1X; Minew MSD01 (Bluetooth, paristo noin 5 vuotta) | Kävijälaskenta, yksittäisen hyllypaikan täyttö, säiliöt. Toimittajien esimerkkejä löytyy, laajoja kaupan käyttöönottoja ei löytynyt. |
| ToF-syvyyskamera (iToF) | Microsoft Kinect → Azure Kinect → Orbbec Femto Bolt | Microsoft lopetti Azure Kinectin myynnin lokakuussa 2023 ja siirsi tekniikan kumppaneille. Orbbecin Femto Bolt käyttää samaa syvyysmoduulia. |
| Stereo + infrapuna | RealSense | Irtautui Intelistä 11.7.2025 ja keräsi 50 milj. dollaria. Yhtiön mukaan sen kameroita on 60 %:ssa maailman autonomisista mobiilirobotteista ja humanoideista. |
| Suora ToF / LiDAR puhelimessa | iPhone Pro | Mobiilikuvauksen mittakaava ja syvyys. → [Mobiilikuvaus](mobiilikuvaus.md) |

**Mitä tapahtui?** Kinect lopetettiin kuluttajatuotteena 2017, Azure Kinect 2023, ja RealSense ehti lähes kadota Intelin sisällä. Tekniikka ei kuollut, vaan se siirtyi robotteihin (RealSense), teollisuuteen (Orbbec) ja puhelimiin (iPhone). Esimerkiksi Telexistencen juomatäyttörobotti tunnistaa syvyys- ja värikameroillaan, milloin hyllyä pitää täydentää.

## Painoanturit ja painohyllyt

- **Amazon Just Walk Out** käytti kattokameroita ja hyllyjen painoantureita. Vuoden 2024 monimuotoinen malli nojasi ensisijaisesti videoon ja käytti painoantureita lähinnä pieniin tuotteisiin.
- **Käänne:** Amazonin uusin malli käyttää **pelkkiä kameroita** ja on yhtiön mukaan yhtä tarkka tai tarkempi kuin aiempi kamera- ja painoanturiyhdistelmä.
- **Painoanturit hyllypaikoissa** ovat yhä tarjolla (venymäliuska, punnituskenno, kapasitiivinen). Markkinatutkimuslaitokset ennustavat nopeaa kasvua, mutta luvut ovat epävarmoja (arvio). Uusia yrityksiä tulee edelleen, esim. NRF 2026:ssa esitelty PaperWeight AI, joka myy painettuja paperiantureita jälkiasennukseen.
- **FamilyMartin "digitaalinen varastohylly"** juomakylmiön takana ei punnitse, vaan työntekijä skannaa kunkin tuotteen ensimmäisen pullon, ja tekoäly laskee tarvittavat täyttömäärät robotille ja työntekijälle (2027 alkaen).

## Lattia-anturit ja painematot

- Paineherkkiä lattioita on tutkittu pitkään ihmisten seurantaan ja tunnistamiseen (esim. GravitySpace, CHI 2013). Kaupallisesti niitä käytetään lähinnä terveydenhuollossa (esim. SensFloor, GAITRite).
- Vähittäiskaupassa Scanalytics markkinoi lattia-antureita kävijävirtojen seurantaan 2018. Laajoja käyttöönottoja ei löytynyt (arvio).
- **Syy (arvio):** lattia pitää avata asennusta varten, ja kattokamera tai ToF-kävijälaskuri antaa saman tiedon halvemmalla.

## Miksi hyllypaikkakohtaiset anturit eivät yleistyneet (arvio)

| Este | Selitys |
|---|---|
| Määrä | Ruokakaupassa on kymmeniätuhansia hyllypaikkoja. Anturi jokaiseen tarkoittaa saman verran paristoja, kalibrointeja ja vikoja. |
| Planogrammimuutokset | Jokainen hyllyjärjestelyn muutos vaatii anturin siirron tai uudelleenmäärityksen. |
| Mitä anturi ei näe | Paino ei kerro, onko tuote väärässä paikassa, väärin päin tai onko hintalappu pudonnut. |
| Vaihtoehdot | Yksi kamera tai robotti kattaa satoja hyllypaikkoja ja näkee myös laput. |

## Missä anturit silti kannattavat (arvio)

- **Arvokkaat tai valvotut tuotteet:** tupakka, lääkkeet, alkoholi – tarkka määrä on tärkeämpi kuin kustannus.
- **Kylmiöt ja automaatit:** suljettu tila, vähän nimikkeitä, robotti tai kassaton ostotapa.
- **Robotin sisällä:** syvyyskamera on robotin silmä; se ei ole hyllyn kalustetta.
- **Kävijälaskenta:** ToF-laskuri ovella ei tallenna kuvaa henkilöistä, joten tietosuojariski on pieni.

## Johtopäätös tämän selvityksen kannalta

Syvyys kuuluu **kuvaajalle** (iPhone, robotti, kiinteä kamera), ei hyllyyn. Täyttöasteen syvyysmittaus tehdään [täyttöaste-dokumentin](tayttoaste.md) mukaisesti LiDARilla ja syvyysmallilla. Hyllypaikkakohtaisia antureita kannattaa harkita vain tuoteryhmissä, joissa tarkka kappalemäärä on liiketoimintakriittinen.

Lähteet: ks. [lahteet.md](lahteet.md#laajennus-tof-ja-paineanturit).
