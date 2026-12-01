# Myymäläteknologioiden kartta – myös elinkaaren päässä olevat ratkaisut

[← Takaisin etusivulle](../README.md)

Tämä dokumentti kartoittaa myymälän ja sen toimitusketjun teknologiat, jotka tukevat sisälogistiikkaa, logistiikkaa, paikannusta, hyllyjen täyttöä, myyntiä sekä myynnin ja kävijöiden seurantaa. Mukana ovat myös ratkaisut, jotka ovat elinkaarensa päässä tai vetäytymässä mutta yhä käytössä.

**Tilaluokitus:** *kasvussa* · *vakiintunut* · *rajoitetaan tai vetäytyy* · *elinkaaren päässä*. Luokitus on oma arvio alla olevien lähteiden perusteella.

## Kokonaiskuva

| Teknologia | Mitä tekee | Tila 2026 | Keskeinen havainto |
|---|---|---|---|
| Sähköiset hintalaput (ESL) | Hinnat, kampanjat, keräilyvalot, paikannus | Kasvussa | Walmartilla noin 2 300 myymälää käytössä ja koko ketju tulossa vuoden sisällä (maaliskuu 2026). → [ESL-toimittajat](esl-toimittajat.md) |
| Hyllykamerat | Hyllyn tila tunneittain | Kasvussa | Esim. Morrisons ja Carrefour. → [Kiinteät kamerat](kiinteat-ja-ptz-kamerat.md) |
| Skannausrobotit | Hyllykierrokset, hinta- ja aukkotarkistus | Kasvussa | Simbellä yli 3 000 robottia sopimuksen alla (syyskuu 2026). → [Pilotit](hyllyrobotiikka-pilotit.md) |
| Tuotetason RFID | Varasto- ja tuoreustieto tuotekohtaisesti | Vaatteissa vakiintunut, tuoreruoassa uusi | Walmart ja Avery Dennison toivat RFID-tarrat lihaan, leipomoon ja deliin (lokakuu 2025). Kroger otti RFID:n käyttöön tuoreleivässä useimmissa 2 750 myymälässään. |
| Paristottomat Bluetooth-tunnisteet (ambient IoT) | Lavojen sijainti ja kylmäketju | Kasvussa | Walmart tavoittelee 90 miljoonaa Wiliotin tunnistetta lavoihin vuoden 2026 loppuun mennessä. |
| BLE-majakat markkinointiin | Lähiviestit asiakkaan puhelimeen | Elinkaaren päässä | Vuonna 2015 vain 3 % yhdysvaltalaisista kauppiaista käytti majakoita ja 16 % suunnitteli käyttöä. Infrastruktuurina tekniikka elää yhä paikannuksessa. |
| Valoon perustuva paikannus (VLC) | LED-valaisimet lähettävät sijaintikoodin puhelimen kameralle | Kapea tai pysähtynyt (arvio) | Carrefour Lille 2015 (noin 800 valaisinta, 7 800 m²). Albert Heijn kokeili 12 viikkoa yhdessä myymälässä; kustannus ja tuotto mietityttivät. |
| Tarkka sisätilapaikannus (BLE-kulma) | Kärryjen, korien ja tuotteiden sijainti | Kapea vähittäiskaupassa (arvio) | Suomalainen Quuppa. ThinkINside käyttää Quuppan tunnisteita kärryissä noin 20 cm:n tarkkuudella; italialainen Tigros laajensi 14 myymälään ja 7 500 kärryyn ja koriin. |
| Wi-Fi-pohjainen kävijäseuranta | Kävijämäärät laitteiden MAC-osoitteista | Elinkaaren päässä | iOS 8:sta ja Android 6:sta lähtien puhelimet satunnaistavat MAC-osoitteen, jolloin yksi asiakas näkyy monena laitteena. Keskimäärin vain noin 10 % asiakkaista kirjautuu kaupan Wi-Fiin. |
| Kävijälaskurit (IR-säde, lämpö, ToF, stereo) | Sisään- ja uloskäynnit, konversio | Vakiintunut (arvio) | Eivät tallenna kuvaa henkilöistä, joten tietosuojariski on pieni. → [ToF ja paineanturit](tof-ja-painesensorit.md) |
| Itsepalvelukassat | Asiakas skannaa itse | Rajoitetaan (USA) | Toastin kyselyssä (340 pientä ja keskisuurta yhdysvaltalaista kauppiasta) itsepalvelukassoja käytti 36 % vuonna 2026, kun vuotta aiemmin 43 %. Walmart, Target ja Dollar General ovat rajoittaneet tai purkaneet kassoja. |
| Mobiiliskannaus (asiakkaan puhelin) | Kerää ja skannaa | Kasvussa Suomessa | S-ryhmällä palvelu oli kesäkuussa 2026 67 myymälässä, ja puhelinversio 7 myymälässä. Syksyllä 2026 puhelinversio laajeni mm. Keskimaan, HOK-Elannon, Hämeenmaan ja Suur-Savon Prismoihin. |
| Älykärryt | Kärry tunnistaa tuotteet ja näyttää summan | Vetäytyy | Instacart lopettaa Caper-kärryt toisen vuosineljänneksen 2027 loppuun mennessä; kulut 55–80 milj. dollaria. Käyttöönotto ei skaalautunut riittävän nopeasti. |
| Kassaton kauppa (kamera ja/tai painohylly) | Asiakas ottaa tuotteen ja kävelee ulos | Suurissa ruokakaupoissa vetäytyy, pienissä kasvaa | Ks. alla. |
| Automaattiset verkkokauppavarastot | Verkkotilausten keräily robotein | Vetäytyy tai muuttaa muotoaan | Kroger sulki kolme Ocadon keskusta ja kirjasi noin 2,6 mrd. dollarin arvonalennuksen. Ks. alla. |
| Jakelurobotit | Kotiinkuljetus lähialueelle | Kasvussa paikallisesti | Ruokarobotit ovat toimittaneet tilauksia kuudesta Osuuskauppa Hämeenmaan S-marketista vuoden ajan, ja palvelu laajenee (kesäkuu 2026). |
| Hybridimyymälät | Asiointi yöllä pankkikortilla tunnistautuen, ilman henkilökuntaa | Kasvussa Suomessa | Eduskunta hyväksyi 23.6.2026 alkoholilain, joka sallii hybridimyymälät. Esim. Kangaslammin Sale voi palata itsepalveluun 3.1.2027 alkaen. |
| Videoanalytiikka hävikinestoon | Itsepalvelukassojen ja myymälän valvonta | Kasvussa | K-supermarket Postitalo näyttää itsepalvelukassalla asiakkaalle reaaliaikaisen kamerakuvan; Virossa Prisma käyttää tekoälyä videovalvonnassa. |
| Käsipäätteet, äänikeräily, keräilyvalot | Varasto- ja myymälätyön ohjaus | Vakiintunut (arvio) | Siirtymä Android-päätteisiin ja puettaviin laitteisiin. → [Älylasit ja puettavat](alylasit-ja-puettavat.md) |
| Varashälytintarrat (EAS) | Varkaudenesto | Vakiintunut, RFID täydentää (arvio) | – |
| Digital signage ja retail media | Näytöt, kampanjat, mainostulot | Kasvussa | → [Digital signage](digital-signage.md) |

## Kassaton kauppa: mitä tapahtui

- **Amazon** luopui Just Walk Out -järjestelmästä suurissa Fresh-ruokakaupoissaan jo 2024. Tammikuussa 2026 Amazon ilmoitti sulkevansa kaikki 57 Fresh- ja 15 Go-myymälää ja muuttavansa osan Whole Foods -kaupoiksi. Jo 2024 yhtiö oli todennut, ettei saanut taloutta toimimaan vuokrakustannusten kanssa.
- Teknologia elää kuitenkin muualla: Just Walk Out on yli 360 kolmannen osapuolen kohteessa viidessä maassa, ja 150 kohdetta lisättiin vuonna 2025 (mm. stadionien kioskit).
- **Grabango**, joka käytti pelkkiä kameroita, lopetti lokakuussa 2024, kun se ei saanut lisärahoitusta.
- **Standard AI** luopui kassattomasta kaupasta ja mittaa nyt kameroilla, mitä asiakkaat näkevät ja mihin he reagoivat (retail median vaikutus).
- **Sainsbury's** poisti Just Walk Out -järjestelmän Holbornin myymälästään helmikuussa 2025.
- **AiFi**: 7-Eleven laajentaa AiFi-pohjaista kassatonta pilottia Yhdysvalloissa (helmikuu 2026). Pienissä myymälöissä läpimeno merkitsee enemmän eikä kattoja tarvitse uusia.

**Johtopäätös (arvio):** Kassaton teknologia toimii pienissä tiloissa, joissa on paljon asiakkaita lyhyessä ajassa. Täysikokoisessa ruokakaupassa asennus- ja ylläpitokustannukset eivät ole kannattaneet. Kiinnostava sivuhuomio: Amazonin uusin malli käyttää pelkkiä kameroita ja on yhtiön mukaan vähintään yhtä tarkka kuin kamera- ja painoanturiyhdistelmä. → [ToF ja paineanturit](tof-ja-painesensorit.md)

## Automaattinen verkkokauppalogistiikka

- **Kroger ja Ocado:** Kroger sulki tammikuussa 2026 kolme automaattista keskusta (Wisconsin, Maryland, Florida), kirjasi noin 2,6 mrd. dollarin arvonalennuksen ja maksoi Ocadolle 350 milj. dollaria. Kroger toteaa, että monet tilaukset on nopeampaa ja halvempaa kerätä myymälöistä.
- **Takeoff Technologies** haki konkurssia toukokuussa 2024. Woolworths osti sen omaisuuden 2,5 milj. dollarilla elokuussa 2024.
- **Walmart** myi Advanced Systems and Robotics -liiketoimintansa (aiemmin Alert Innovation) Symboticille tammikuussa 2025. Jos suorituskykyehdot täyttyvät, Walmart sitoutuu ottamaan käyttöön 400 automaattista nouto- ja toimituskeskusta myymälöidensä takatiloihin.
- **Suomessa** Kesko on rakentanut AutoStore-pohjaisen mikrotäyttökeskuksen (Dematic), ja S-ryhmä on päättänyt rakentaa Swisslogin kanssa pitkälle automatisoidun verkkokauppavaraston Vantaalle. → [Suomen logistiikkaketjut](suomen-logistiikkaketjut.md)

## Mikä erottaa voittajat häviäjistä (arvio)

| Voittaa | Häviää |
|---|---|
| Sopii olemassa olevaan työnkulkuun (RFID tarrassa, ESL hyllyn reunassa) | Vaatii asiakkaalta uutta käyttäytymistä (majakat, sovellukset, älykärryt) |
| Asennus akku- tai langattomana 1–2 yössä | Vaatii remontin, korkeat katot tai anturin jokaiseen hyllypaikkaan |
| Yksi laite kattaa monta hyllypaikkaa (kamera, robotti) | Yksi anturi hyllypaikkaa kohden (painohylly, ToF-anturi) |
| Tuottaa dataa monelle prosessille | Ratkaisee yhden kapean ongelman |
| Rahoittaa itsensä (työaika, hävikki, retail media) | Riippuu jatkuvasta pääomasijoituksesta |

Lähteet: ks. [lahteet.md](lahteet.md#laajennus-myymäläteknologiat).
