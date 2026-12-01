# Realogrammi planogrammin, ESL:n ja robotiikan tukena

[← Takaisin etusivulle](../README.md)

## Mikä realogrammi on tässä

**Planogrammi** kertoo, miten hylly *pitäisi* olla. **Realogrammi** kertoo, miten hylly *on* – päivitettynä useamman kerran päivässä. Simben tuotejohtaja kuvaa tavoitteen samoin: jokainen lappu skannataan ja jokaisen tuotteen todellinen sijainti tallennetaan, ei vain planogrammin olettamaa.

## Tietomalli

Jokaisesta hyllypaikasta tallennetaan havainto (ks. [JSON Schema -luonnos](../schema/realogrammi.schema.json)):

| Kenttä | Sisältö |
|---|---|
| Tunniste ja hierarkia | myymälä → käytävä → hyllyväli → hyllytaso → hyllypaikka |
| Sijainti | Hyllypaikan rajat ja etureunan sijainti 3D:nä myymälän koordinaatistossa (cm) |
| Odotettu | Planogrammin tuote, leveys ja näkyvien tuotteiden määrä |
| Havaittu | Tunnistetut tuotteet, määrä, asento |
| Lappu | Tila (ok / siirtynyt / puuttuu / väärä tuote / ESL linkittämätön), luettu EAN ja hinta |
| Täyttö | Etureunan täyttö, syvyystäyttö, tila (tyhjä / vähissä / riittävä) |
| Luotettavuus | 0–1 kentittäin |
| Aikaleima ja lähde | mobiili / hyllykamera / kattokamera / PTZ / robotti |

## Tietolähteiden yhdistäminen

```mermaid
flowchart LR
    M[Mobiilikuvaus] --> F
    K[Hyllykamerat] --> F
    P[PTZ- ja kattokamerat] --> F
    R[Skannausrobotti] --> F
    PL[Planogrammi] --> F
    E[ESL-järjestelmä ja massatuotepaikkojen näytöt] --> F
    POS[Kassadata] --> F
    F[Yhdistäminen ja luotettavuus] --> RG[(Realogrammi)]
    RG --> T[Tehtävät henkilökunnalle]
    RG --> KPI[Mittarit: saatavuus, planogrammin noudattaminen, hintojen oikeellisuus]
    RG --> ROB[Täyttö- ja keräilyrobotit]
```

- **Uusin havainto ei aina voita:** havaintoja painotetaan lähteen ja luotettavuuden mukaan. Esim. hyllykameran tunnin takainen havainto voi olla luotettavampi kuin juuri otettu epäterävä mobiilikuva.
- **Kassadata:** jos tuotetta myydään mutta hyllyn tila ei muutu, tai hylly on tyhjä mutta varastosaldo näyttää positiivista, kyseessä on todennäköisesti haamuvarasto tai saldovirhe.
- **ESL ja näytöt:** antavat tiedon siitä, mikä tuote ja hinta on missäkin kiskopaikassa tai massatuotepaikalla, ja kampanjoiden alkamisesta (→ uusien referenssikuvien tarve).

## Robotiikan tila (joulukuu 2026)

| Tehtävä | Kypsyys | Esimerkkejä |
|---|---|---|
| **Hyllyjen skannaus robotilla** | Laajassa tuotantokäytössä | Simbellä yli 3 000 Tally-robottia sopimuksen alla yli 75 ketjussa lähes kymmenessä maassa; Kroger otti käyttöön 500. robottinsa elokuussa 2026; Tesco kokeilee Tallya Isossa-Britanniassa. Tally 4.0 (saatavilla vuoden 2026 puolivälistä): jopa 12 tunnin käyttöaika. |
| **Juomien täyttö kylmäkaapin takaa** | Tuotantokäytössä kapeassa tehtävässä | Telexistencen TX SCARA FamilyMartissa Japanissa: robotti toimii kylmäkaapin takana, ja syvyys- ja värisensorit havaitsevat hyllyn tyhjenemisen. Robotti toimii ilman apua 98 % ajasta, ja ketju maksaa kuukausimaksua. Uudempi TX Ghost on pilotissa 7-Elevenillä Tokiossa. |
| **Yleinen hyllytäyttö humanoidilla** | Etäohjattuja pilotteja | HIVE Robots ja Føtex (Tanska): Unitree-pohjainen humanoidi, jota ohjataan VR-laseilla; itsenäistä yötäyttöä tavoitellaan alkuvuodesta 2027. Theseus Robotics kehittää ohjelmistoa pyörillä liikkuville kaksikätisille roboteille, jotka täyttäisivät hyllyjä yöllä ja keräisivät tilauksia päivällä. |

## Mitä robotti tarvitsee realogrammista

| Tieto | Miksi |
|---|---|
| Hyllypaikan 3D-sijainti ja etureunan asento | Mihin käsi viedään |
| Syvyystäyttö | Mahtuuko tuote, kuinka monta |
| Tuotteen mitat ja pakkaustyyppi | Tarttumatapa (imukuppi, kahva, sormet) |
| Tuotteiden asento hyllyssä | Miten uusi tuote asetetaan |
| Lapun tila ja sijainti | Ettei robotti täytä väärää paikkaa |
| Luotettavuus | Milloin pyydetään apua etäoperaattorilta |

## Polku kohti robotiikkaa

| Kokonaisuus | Sisältö | Edellytys |
|---|---|---|
| **Näkyvyys** | Realogrammi mobiilista ja kiinteistä kameroista, tehtävät henkilökunnalle | Hyllypaikkalogiikka ja täyttömittarit validoitu |
| **Avustettu täyttö** | Tehtävälistat ja ohjaus (missä, mitä, montako); täyttövaunun lastaus realogrammin mukaan | Realogrammi luotettava tuoteryhmissä |
| **Itsenäinen täyttö kapeassa tuoteryhmässä** | Esim. kylmäjuomat kaapin takaa (Telexistence-tyyppinen) | 3D-sijainnit ja syvyystäyttö cm-tarkkuudella; tasalaatuiset pakkaukset |
| **Laajempi täyttö ja keräily** | Etäohjatut ja vähitellen itsenäisemmät robotit, myymäläkeräily | Etäoperointi, turvallisuus, robotin tiedonkeruu |

**Luonteva ensimmäinen tuoteryhmä robotiikalle:** kylmäjuomat. Pakkaukset ovat tasalaatuisia, täyttö tapahtuu kaapin takaa asiakkaista erillään, ja tehtävästä on jo tuotantokäytön näyttöä.

Lähteet: ks. [lahteet.md](lahteet.md).
