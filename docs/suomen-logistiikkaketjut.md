# Pitkien logistiikkaketjujen tehostaminen Suomen päivittäis- ja käyttötavarakaupassa

[← Takaisin etusivulle](../README.md)

## Lähtötilanne

Suomessa matkat ovat pitkiä ja tavaravirrat ohuita. Kauppa on keskittynyt kahteen ryhmään, joilla on omat keskusvarastot pääkaupunkiseudulla.

| Asia | Tilanne |
|---|---|
| Päivittäistavarakaupan koko | 24,1 mrd. euroa (2025) |
| Markkinaosuudet | S-ryhmä 49,0 %, K-ryhmä 33,5 %, Lidl 9,5 %, Tokmanni 3,2 % |
| Verkkokauppa | 3,3 % päivittäistavarakaupasta (noin 800 milj. euroa, kasvu noin 15 %) |
| Logistiikkakustannukset | 14,4 % liikevaihdosta; yhteensä 48 mrd. euroa, josta Suomessa 31,3 mrd. euroa (11,1 % BKT:stä) |
| Kuljettajat | Pula ammattikuljettajista (Traficom, SKAL) |

### Ryhmien logistiikka

- **Kesko:** Vantaan keskusvarasto 160 000 m², noin 21 500 nimikettä, noin 700 kuormaa päivässä noin 1 200 myymälään. Kesko käsittelee noin kolmanneksen Suomen elintarvikkeista.
  - Nurmijärven Kespro-jakelukeskus (KNAPP-automaatio, valmis 2029–2030) ja Hyvinkään keskus Onninen ja K-Auto -yksiköille.
  - Manhattan Active Warehouse -varastonhallinta (lokakuu 2026) ja RELEX päivittäistavaroiden ennustamiseen ja täydennykseen (tammikuu 2026).
  - Sähkökuorma-autoja 40 → 70 (2026) → 200 (2030).
- **Inex Partners (SOK):** Sipoon automatisoitu logistiikkakeskus (Witron). Käyttötavaroissa yli miljoona yksikköä päivässä.
- **Lidl Suomi:** 2 079 milj. euron liikevaihto, 207 myymälää.

## Tehostamisen mahdollisuudet

| Mahdollisuus | Mitä | Näyttö tai tilanne | Vaikuttavuus (arvio) |
|---|---|---|---|
| **Myymälän kysyntäsignaali jakelukeskukseen** | Realogrammi ja hyllyn havaittu tila ohjaavat täydennystä saldon sijaan | 65 % saldoista väärin (DeHoratius & Raman); 70–75 % puutteista syntyy myymälässä → [Tehokkuus](myymalatyon-tehokkuus.md) | Suuri: vähemmän turhia toimituksia ja puutteita |
| **Tekoälypohjainen ennustaminen ja täydennys** | Koko ketjun ennuste ja tilausehdotukset (esim. RELEX) | Kesko otti käyttöön 2026; RELEXillä yli 700 asiakasta | Suuri, jo käynnissä |
| **Rullakkojen ja kuormien optimointi hyllyjärjestykseen** | Kuorma kerätään myymälän hyllyjärjestyksessä | Vaatii planogrammin ja hyllypaikkadatan | Keskisuuri: nopeampi täyttö myymälässä |
| **HCT-ajoneuvot** | Enintään 76 tonnin yhdistelmät | Traficom: henkilöstökulut −10–30 %; kulutus kasvaa vain 1/5–1/3 kuorman kasvusta | Suuri pitkillä runkokuljetuksilla |
| **Sähkö- ja kaasukuorma-autot** | Kesko 200 sähköautoon 2030 mennessä | Kesko ilmoitti latausinvestoinneista | Keskisuuri: päästöt ja käyttökulut |
| **Kuljettajattomat runkokuljetukset** | Jakelukeskus → myymälä | Lidl × Einride Saksassa (syyskuu 2026) | Pitkällä aikavälillä; Suomessa talviolosuhteet ja sääntely haasteena |
| **Yhteiskuljetukset ja paluukuormat** | Ohuiden virtojen yhdistäminen eri toimijoiden kesken | SKAL korostaa pitkiä matkoja ja ohuita virtoja | Keskisuuri, vaatii datan jakamista |
| **Tuoretuotteiden hävikin hallinta** | Ennustus ja dynaaminen hinnoittelu ESL:n avulla | RELEX osti Idan (tuoretuotteet); ESL-hinnanmuutokset minuuteissa | Keskisuuri |
| **Myymälälähtöinen verkkokauppa** | Keräily myymälästä tai sen takatilasta keskusvaraston sijaan | Kroger sulki Ocadon keskusvarastoja; Walmart siirtyy myymälöiden takatiloihin → [Myymäläteknologiat](myymalateknologiat.md) | Keskisuuri; Suomen verkkokaupan osuus pieni |
| **Hybridimyymälät** | Itsepalvelu ilman henkilökuntaa osan päivää | Uusi alkoholilaki; ensimmäiset avaukset 2027 | Pienet myymälät harvaan asutuilla alueilla |

## Missä realogrammi auttaa logistiikkaa (arvio)

```mermaid
flowchart LR
    R[Realogrammi<br/>hyllyn havaittu tila] --> T[Täydennys<br/>oikea määrä]
    R --> K[Keräily jakelukeskuksessa<br/>hyllyjärjestyksessä]
    R --> H[Hävikki<br/>ESL-hinnanmuutos]
    T --> L[Kuljetus<br/>täydemmät kuormat]
    K --> M[Myymälä<br/>nopeampi täyttö]
    L --> M
    M --> R
```

1. **Täydennys:** havaittu tila korjaa väärät saldot, joten tilaukset osuvat paremmin.
2. **Keräily:** hyllypaikkadata mahdollistaa kuorman keräämisen hyllyjärjestyksessä.
3. **Hävikki:** lähellä päiväystään olevat tuotteet havaitaan ja hinnoitellaan ESL:llä.
4. **Kuljetus:** tasaisempi kysyntäsignaali tasaa kuormia ja vähentää täydennystoimituksia.

## Huomio fyysisistä toimituksista

Kuljettajattomat autot, robotit ja uudet jakelukeskukset ovat suuria, pääomaa vaativia investointeja, joista päättävät ketjut ja logistiikkayhtiöt. **Digitaalinen vaihtoehto ulkopuoliselle toimijalle (arvio):** realogrammi-, ennuste- ja tehtävädatan ohjelmistokerros, joka liittyy olemassa oleviin ESL-, ennuste- ja varastojärjestelmiin rajapintojen kautta.

Lähteet: ks. [lahteet.md](lahteet.md#laajennus-suomen-logistiikka).
