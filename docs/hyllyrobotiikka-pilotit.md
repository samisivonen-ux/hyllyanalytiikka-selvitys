# Hyllytysrobotiikan pilotit, ratkaisut ja lopputulemat 2024–2026

[← Takaisin etusivulle](../README.md)

Tämä dokumentti kokoaa viimeisten kolmen vuoden keskeiset myymälärobotiikan pilotit ja käyttöönotot. Robotiikan tekninen polku ja tietomalli ovat dokumentissa [realogrammi ja robotiikka](realogrammi-ja-robotiikka.md).

## Yhteenveto

| Tehtävä | Kypsyys 2026 | Esimerkit | Lopputulema |
|---|---|---|---|
| **Havainnointi** (hyllyn skannaus) | Tuotannossa | Simbe, Brain Corp, Badger | Skaalautuu tuhansiin robotteihin. Robotti ei tarvitse käsiä tuottaakseen arvoa. |
| **Täyttö rajatussa tilassa** (kylmiön takana) | Tuotannossa | Telexistence × FamilyMart | Toimii, kun tila, tuotteet ja liikkeet ovat vakioituja ja etäoperaattori auttaa poikkeuksissa. |
| **Täyttö myymälän käytävällä** (humanoidit) | Pilotti, ohjattu | HIVE × Føtex, AgiBot, Galbot | Ihminen ohjaa tai valvoo. Julkiset testit näyttävät myös epäonnistumiset. |
| **Takatilat ja verkkokauppa** | Vaihteleva | Symbotic × Walmart, Kroger × Ocado | Keskitetty automaatio ei aina kannata; painopiste siirtyy myymälän yhteyteen. |
| **Myymälätoimitukset** | Pilotti | Einride × Lidl | Kuljettajaton kuorma-auto jakelukeskuksesta myymälään yleisellä tiellä. |

## Pilotit ja käyttöönotot

### Havainnointi

- **Simbe (Tally):** yli 3 000 robottia sopimuksen alla (syyskuu 2026), noin kymmenessä maassa. Yhtiö ei kerro, kuinka moni on jo käytössä. Schnucks oli ensimmäinen asiakas (2017) ja otti robotit koko ketjuun 2021. Euroopassa SPAR Austria laajensi kokeilun kuuteen myymälään (toukokuu 2026); Morrisons ja Tesco ovat testanneet Tallya Isossa-Britanniassa. Tally on sertifioitu UL 3300 -turvallisuusstandardin mukaan. Kumppanuus SOLUMin kanssa vie robotin havainnot Newton-ESL-järjestelmään Euroopassa (maaliskuu 2026).
- **Brain Corp:** yli 50 000 BrainOS-ohjelmistolla toimivaa robottia (elokuu 2026), enimmäkseen siivouskoneita. ShelfOptix-palvelussa (syyskuu 2025) Brain Corp ja Driveline omistavat ja ylläpitävät hyllyjä skannaavat robotit, ja kauppa ostaa vain datan – ei laiteinvestointia. Pilotteja mm. Southeastern Grocersilla.
- **Badger Technologies (Jabil):** robotit skannaavat hyllyjä ja havaitsevat lattialla olevia vaaroja. Yli 500 robottia oli käytössä jo 2020, suurin osa Ahold Delhaizen myymälöissä.

### Täyttö rajatussa tilassa

- **Telexistence × FamilyMart (Japani):**
  - 2022: TX SCARA -robotti täyttää juomakylmiöitä takaapäin 300 myymälässä. FamilyMart maksaa kuukausimaksua, joka kattaa robotin, huollon ja etäoperaattorit.
  - 19.11.2026: TX GHOST ja digitaalinen varastohylly otetaan käyttöön koko ketjussa vaiheittain tammikuusta 2027 alkaen. Juomien täyttöön kuluva aika lyhenee FamilyMartin mukaan noin 70 % myymälää kohden päivässä.
  - GHOST toimii ympäri vuorokauden ja täyttää enintään 1 800 juomaa päivässä. Se priorisoi myydyimmät tuotteet. Kun pullo kaatuu tai tilanne on odottamaton, etäoperaattori ohjaa robottia.

### Humanoidit myymälässä

- **HIVE Robots × Føtex (Salling Group, Tanska, 2026):** Unitreen G1-humanoidi opettelee täyttämään hyllyjä yöllä myymälän ollessa kiinni. Operaattori ohjaa robottia virtuaalilaseilla. Tavoite on itsenäinen täyttö alkuvuonna 2027. Føtexin mukaan hyllyjen täyttö vie 40–50 % työntekijöiden ajasta. HIVEn kaupallinen malli on tuntiveloitus, johon sisältyvät etäoperaattorit.
- **AgiBot (Shanghai, 2.–3.11.2026):** Kuusi G2-robottia teki 24 tunnin vuoron toimivassa lähikaupassa ja suoritti yhteensä 1 730 tehtävää. Neljä läpäisi loppuarvioinnin, kaksi ei. Siivous ja hyllyjen hoito olivat vaikeimpia tehtäviä.
- **Galbot G1 (Kiina):** robotti kerää lääkkeitä apteekin hyllyiltä ja pakkaa tilaukset noutokaappiin. Galbotin mukaan robotit toimivat itsenäisesti yli kymmenessä Pekingin apteekissa (heinäkuu 2025). Keväästä 2026 G1 on ollut päivittäisessä käytössä FamilyMart-myymälässä Pekingin Zhongguancunissa; myymälän valikoimaa on supistettu tavallisesta.
- **Seven-Eleven Japan × Telexistence:** humanoidi Astra (visio-kieli-toimintamalli) tavoitteena myymälöihin 2029. Koulutusdata kerätään GHOST-robottien ja yli 20 000 myymälän verkoston kautta.
- **Taustaksi – Sanctuary AI × Mark's (Kanada, tammikuu 2023):** etäohjattu robotti suoritti viikossa 110 erilaista myymälätehtävää. Pilotti on ikkunan ulkopuolella, mutta se oli ensimmäisiä julkisia humanoidikokeiluja kaupassa.

### Takatilat, verkkokauppa ja kuljetus

- **Walmart × Symbotic:** Walmart myi robotiikkayksikkönsä Symboticille (tammikuu 2025) ja sitoutuu suorituskykyehdoin 400 automaattiseen nouto- ja toimituskeskukseen myymälöiden takatiloissa.
- **Kroger × Ocado:** kolme keskitettyä robottivarastoa suljettiin (tammikuu 2026), arvonalennus noin 2,6 mrd. dollaria. → [Myymäläteknologiat](myymalateknologiat.md)
- **Lidl × Einride (Saksa, syyskuu 2026):** ohjaamoton sähkökuorma-auto (SAE taso 4) ajaa jakelukeskuksesta lähimyymälään yleisellä tiellä ilman kuljettajaa tai turvaoperaattoria, enintään kolme kertaa päivässä. Kokeilu kestää neljä kuukautta, ja kumppanit aikovat laajentaa reittiä. → [Suomen logistiikkaketjut](suomen-logistiikkaketjut.md)

## Lopputulemat ja opit (arvio)

1. **Havainnointi kannattaa ensin.** Skannausrobotit ja kamerat tuottavat saman datan, jota täyttörobotti myöhemmin tarvitsee (realogrammi).
2. **Rajattu tila voittaa yleiskäyttöisyyden.** FamilyMartin 70 %:n säästö syntyy kylmiön takana, jossa hylly, tuotteet ja liike ovat vakioituja.
3. **Etäoperaattori on osa ratkaisua.** Kaikki käytävätason humanoidit ja myös GHOST käyttävät ihmistä poikkeuksissa. Kustannuslaskelmaan kuuluvat myös etäoperaattorit.
4. **Liiketoimintamalli on palvelu.** Kuukausimaksu (Telexistence), hallinnoitu datapalvelu (ShelfOptix) ja tuntiveloitus (HIVE) siirtävät laiteriskin toimittajalle.
5. **Data on kilpailuetu.** Telexistence ja Seven-Eleven rakentavat humanoidia GHOST-robottien keräämällä datalla. Kenellä on paras realogrammi- ja tehtävädata, sillä on paras lähtökohta robotiikkaan.

Lähteet: ks. [lahteet.md](lahteet.md#laajennus-hyllytysrobotiikka).
