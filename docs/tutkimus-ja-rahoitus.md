# Hyllytysrobotiikan tutkimus: historia, nykytila ja suositukset

[← Takaisin etusivulle](../README.md)

Tämä dokumentti kokoaa akateemisen ja julkisesti rahoitetun (EU, Saksa, Japani) tutkimuksen hyllytysrobotiikasta. Kaupalliset pilotit ovat dokumentissa [hyllyrobotiikka-pilotit](hyllyrobotiikka-pilotit.md).

## Historia lyhyesti

```mermaid
timeline
    title Hyllytysrobotiikan tutkimus ja käyttöönotot
    2015-2017 : Simben ensimmäinen prototyyppi (2015) : REFILLS-hanke alkaa (EU H2020)
    2017-2018 : Schnucks Simben ensimmäinen asiakas : WRS Future Convenience Store Challenge (Japani)
    2020 : Knowledge4Retail alkaa (Saksa) : REFILLS päättyy
    2022 : TX SCARA 300 FamilyMart-myymälään : K4R päättyy, alusta avoimena koodina
    2023 : MANiBOT alkaa (Horizon Europe) : Sanctuary AI -yhtiön etäohjattu kokeilu Mark'sissa
    2025 : From Pixels to Shelf ja RoboBenchMart : Seven-Eleven ja Telexistence aloittavat Astra-humanoidin
    2026 : NVIDIAn avoin humanoidi tutkimukseen : Humanoidikokeilut Euroopassa ja Kiinassa
```

## Keskeiset hankkeet ja tutkimukset

| Hanke tai julkaisu | Rahoitus / tekijä | Mitä tehtiin | Keskeinen tulos |
|---|---|---|---|
| **REFILLS** (1.1.2017–31.12.2020) | EU H2020, koordinaattori CREATE-konsortio (Napoli) | Kolme vaihetta: hyllyjen seuranta ja semanttinen kartta → takavaraston lavanpurku ja apu täytössä → monenlaisten tuotteiden käsittely ja itsenäinen täyttö | Hyllyjen seuranta osoittautui kaikkien robottimoduulien tietopohjaksi ja hyödylliseksi muillekin myymäläprosesseille. Täyttö onnistui moduulitasolla, mutta koronan vuoksi osia ei saatu yhdeksi kokonaisuudeksi eikä loppudemoa pidetty. |
| **Knowledge4Retail** (1/2020–12/2022) | Saksan talousministeriö; mm. DFKI ja Fraunhofer IPA | Avoimen lähdekoodin alusta myymälän **semanttiselle digitaaliselle kaksoselle**; MARLIN-robotti suunnittelee ja tekee täyttötehtäviä ja toimii työntekijöiden kanssa; valo näyttää, mihin tuote kuuluu | Alusta on GitHubissa (knowledge4retail). Robotti auttaa ihmistä eikä korvaa häntä. |
| **MANiBOT** (11/2023–4/2027) | Horizon Europe (Cluster 4), koordinaattori CERTH, Kreikka | Kaksikätinen mobiilirobotti; näkö-, läheisyys- ja kosketusanturit; neljä käyttötapausta kaupassa ja kuljetuksessa, mm. hyllyjen täyttö | Ensimmäisellä kaudella tunnistus- ja asennonarviointimenetelmiä, kaksikätistä ohjausta ja oppimista ihmisen demonstraatioista. |
| **WRS Future Convenience Store Challenge** (2017–2025) | Japanin talousministeriö (METI) ja NEDO | Kilpailu: tuotteiden täyttö ja vanhentuneiden poisto, asiakaspalvelu, wc-siivous | Säännöt sallivat myymälään asennettavan oman infrastruktuurin robotin tueksi. |
| **From Pixels to Shelf** (arXiv 2509.11740, 2025) | Padovan yliopisto, KTH, Animum AB | Hello Robot Stretch 3, ROS2, käyttäytymispuut, YOLO11 ja SAM2, **ArUco-merkit hintalapun pidikkeissä**, planogrammitietoinen sijoittelu | Yli 98 % onnistuneita poimintoja 724 operaatiossa (70 tehtävää), tehtävätasolla yli 87 %. Ihminen oli noin kymmenen kertaa nopeampi; kirjoittajien mukaan suorituskyky ja kustannustehokkuus jäävät yhä ihmistä heikommiksi. Noin 80 % erosta johtuu laitteistosta. |
| **RoboBenchMart** (arXiv 2511.10276, 2025) | emb-ai-tutkimusryhmä (Soshin ym.) | Avoin simulaatioympäristö pimeille myymälöille (dark store) | Nykyiset yleiskäyttöiset mallit kamppailevat jo tavallisissa kaupan tehtävissä. |
| **Syvyyskamera hyllyn saatavuuteen** (IEEE Access 2020) | Akateeminen | Kuluttajasyvyyskamera, pistepilvi, vertailu hyllyn referenssimalliin | Edullinen tapa arvioida tuoretuotteiden saatavuutta oikeassa myymälässä. |
| **EgoZero** (NYU ja UC Berkeley, 2025) | Akateeminen | Metan Project Aria -tutkimuslaseilla kuvattu ihmisen työ robotin opettamiseen ilman robottidataa | 70 % onnistuminen seitsemässä tehtävässä, 20 minuuttia dataa tehtävää kohden. → [Älylasit](alylasit-ja-puettavat.md) |
| **NVIDIA Isaac GR00T -referenssihumanoidi** (kesäkuu 2026) | NVIDIA | Avoin humanoidin referenssirakenne tutkimuskäyttöön | Laskee kynnystä yliopistojen humanoiditutkimukseen. |

## Nykytila (arvio)

1. **Havainnointi on ratkaistu riittävän hyvin.** REFILLS totesi jo 2020, että hyllyn seuranta ja kartta ovat kaiken pohja. Tämä on nyt kaupallista (Simbe, kamerat).
2. **Avustava robotiikka toimii.** K4R:n MARLIN ja REFILLSin toinen vaihe: robotti kuljettaa ja osoittaa, ihminen täyttää.
3. **Itsenäinen täyttö käytävällä on yhä tutkimusta.** Paraskin julkaistu järjestelmä (From Pixels to Shelf) on ihmistä noin kymmenen kertaa hitaampi ja häviää kokonaiskustannustehokkuudessa. Yleiskäyttöiset visio-kieli-toimintamallit eivät vielä riitä (RoboBenchMart).
4. **Infrastruktuuri helpottaa.** Sekä WRS että From Pixels to Shelf käyttävät hyllyyn asennettuja merkkejä. Tämä tukee ajatusta, että **ESL-lappu tai sen pidike toimii robotin sijaintimerkkinä**. → [ESL-toimittajat](esl-toimittajat.md)
5. **Data on pullonkaula.** Tutkimus siirtyy ihmisen työstä kuvattuun videoon ja etäohjausdataan.

## Suositukset (tutkimuksen pohjalta, arvio)

| Suositus | Perustelu |
|---|---|
| Aloita realogrammista ja semanttisesta digitaalisesta kaksosesta | REFILLS ja K4R: kaikki robottitehtävät tarvitsevat sen |
| Suunnittele hylly robotille: merkit, ESL-sijainnit, vakioidut täyttöyksiköt | WRS ja From Pixels to Shelf |
| Ensin avustaminen, sitten itsenäisyys | K4R ja REFILLS; kaupalliset pilotit vahvistavat |
| Valitse helpoin manipulaatio: etureunan siistiminen (fronting) ja kevyet tuotteet ennen raskaita | From Pixels to Shelf; AgiBotin ja HIVEn kokeilujen vaikeimmat tehtävät |
| Mittaa robottia ihmistä vastaan, myös kustannus ja etäoperaattorit | From Pixels to Shelf |
| Käytä avoimia vertailuympäristöjä ja simulaatiota ennen kokeiluja | RoboBenchMart, NVIDIA Isaac |
| Kerää työstä dataa tietosuoja huomioiden | Egosentrinen data; työelämän tietosuojalaki → [Sääntely](saantely.md) |
| Hae EU-rahoitusta konsortiona | MANiBOT rahoitettiin Horizon Europen Cluster 4 -haussa (HORIZON-CL4-2022-DIGITAL-EMERGING-02) |

Lähteet: ks. [lahteet.md](lahteet.md#laajennus-tutkimus).
