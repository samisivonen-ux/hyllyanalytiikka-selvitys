# Hyllypaikkalogiikka: hintalapusta hyllypaikaksi

[← Takaisin etusivulle](../README.md)

## Lähtösääntö

- Hyllypaikka **alkaa hintalapun oikeasta reunasta**. Lappu on joko hyllypaikan **alapuolella vasemmalla** (tavallinen hyllyn reuna) tai **yläpuolella vasemmalla** (esim. yläkisko tai piikit).
- Hyllypaikka **päättyy seuraavaan hintalappuun tai hyllyn päähän**.

Sääntö on yksinkertainen, mutta todellisuudessa laput siirtyvät, putoavat ja tuotteet valuvat naapuripaikalle. Siksi hyllypaikat lasketaan **useasta lähteestä yhdistämällä**, ei yhden kuvan perusteella.

## Käsittelyketju

### Hyllytasojen löytäminen ja oikaisu

1. Tunnistetaan hyllyjen reunat (reunalistat, hintalappukiskot) yleisellä ilmaisimella.
2. Jokaiselle hyllytasolle sovitetaan oma taso 3D:ssä LiDARin tai Depth Anything 3:n syvyyskartan avulla.
3. Kuva oikaistaan tason suuntaiseksi ja mittakaava muutetaan senttimetreiksi.

Näin **viistot hyllyt** (etureuna alempana), kuvakulman vaihtelu ja linssin vääristymä eivät vaikuta hyllypaikkojen leveyksiin.

### Hintalappujen tunnistus ja luku

Jokaisesta lapusta luetaan mahdollisimman moni seuraavista:

| Tieto | Miten | Huomio |
|---|---|---|
| EAN-viivakoodi | Viivakoodinluku | Luotettavin tunniste, jos kuvassa on riittävästi tarkkuutta |
| Tuotenimi ja hinta | Tekstintunnistus (OCR), tarvittaessa VLM | Tarvitaan myös hintojen oikeellisuuden tarkistukseen |
| ESL-tunniste | ESL-lapun viivakoodi tai ESL-järjestelmän sijaintitieto | Kertoo myös, onko lappu linkitetty oikeaan tuotteeseen |
| Lapun asento | Sijainti suhteessa hyllyn reunaan | Ylä- vai alapuolinen tila |

**Ylä- vai alapuolinen lappu** ratkaistaan hyllyrakennekohtaisesti: planogrammi kertoo, millainen kalustetyyppi on kyseessä, ja kuvasta tarkistetaan, kumpi tuoterivi on lähempänä lappua.

### Hyllypaikkojen muodostus

Oikaistussa kuvassa hyllypaikka on väli hyllytason suuntaisella akselilla:

```
hyllypaikka_i = [ lappu_i.oikea_reuna , min(lappu_{i+1}.vasen_reuna, hyllyn_pää) ]
```

### Puuttuvat ja siirtyneet laput

Yksittäisen kuvan lappuhavaintoihin ei luoteta sellaisenaan. Havaittujen lappujen jono **sovitetaan** odotettuun jonoon (dynaamisella ohjelmoinnilla, vrt. sekvenssien rinnastus). Sovituksessa käytetään neljää lähdettä:

| Lähde | Mitä se kertoo |
|---|---|
| **Planogrammi** | Tuotteiden järjestys ja odotetut leveydet hyllyllä |
| **Aiemmat skannaukset** | Missä lappu oli eilen ja toissapäivänä |
| **ESL-järjestelmä** | Mikä lappu on linkitetty mihinkin tuotteeseen ja kiskopaikkaan |
| **Tämän kuvan havainnot** | Lappujen sijainti ja luettu sisältö |

Sovituksen kustannus koostuu esimerkiksi seuraavista: luettu EAN vastaa / ei vastaa odotettua, sijainnin poikkeama, leveyden poikkeama planogrammista ja poikkeama historiasta.

**Tulos jokaiselle hyllypaikalle:**

| Lapun tila | Tulkinta | Toimenpide |
|---|---|---|
| `ok` | Lappu paikallaan ja oikea | – |
| `siirtynyt` | Lappu löytyi, mutta sijainti poikkeaa odotetusta | Tarkistustehtävä, jos poikkeama on suuri |
| `puuttuu` | Lappua ei löydy, hyllypaikka päätelty planogrammista ja historiasta | Tehtävä "lappu puuttuu" |
| `väärä_tuote` | Lapun EAN ei vastaa planogrammia | Tehtävä "väärä lappu" |
| `esl_linkittämätön` | ESL-lappu ei näytä oikeaa tuotetta tai hintaa | Tehtävä ESL-järjestelmään |

Riippumaton tarkistus kannattaa myös ESL-myymälöissä: IGD:n haastattelussa Simbe kertoi eurooppalaisesta ketjusta, jossa automaattinen skannaus löysi sekä paperilappujen hintavirheitä että linkittämättömiä ESL-lappuja, ja jälkimmäiset vähenivät 45 %.

### Tuotteiden kohdistaminen hyllypaikkoihin

1. Yleinen ilmaisin ja segmentointi rajaavat jokaisen näkyvän tuotteen (ääriviiva, ei vain laatikko).
2. Tuote kohdistetaan siihen hyllypaikkaan, jonka kanssa sillä on suurin päällekkäisyys. Rajoilla käytetään toleranssivyöhykettä, jotta **naapuripaikalle valuneet tuotteet** eivät aiheuta vääriä hälytyksiä.
3. Tuotetunnistuksessa ehdokkaiksi rajataan ensin lapun tuote, planogrammin naapurit ja saman tuoteryhmän tuotteet. Jos mikään ei vastaa riittävän hyvin, haetaan koko valikoimasta.
4. Jos hyllypaikassa on toistuvasti eri tuote kuin lapussa, kyseessä on joko **väärä paikka** tai **planogrammin ja todellisuuden ero** (raportoidaan erikseen).

### Tuotteiden asento

Vaaka-asento, kyljellään olevat ja poikittain käännetyt tuotteet käsitellään näin:
- näkyvät tuotteet (facings) lasketaan segmentoinnin ääriviivoista, ei olettamalla säännöllistä ruudukkoa
- upotusmallin hienosäädössä käytetään kierto- ja perspektiivimuunnoksia
- asento tallennetaan omana tietonaan, koska siitä on hyötyä myöhemmin robotiikassa (tarttumatapa).

## Kalustekohtaiset säännöt

| Kaluste | Hyllypaikka | Erityistä |
|---|---|---|
| Tavallinen hylly | Lapusta seuraavaan lappuun | Perussääntö |
| Viisto hylly | Kuten yllä, oikaistulla tasolla | Tason kaltevuus LiDARista tai DA3:sta |
| Piikit | Yksi piikki = yksi hyllypaikka | Lappu tyypillisesti piikin päässä; täyttö = tuotteiden määrä piikin pituudella |
| Lasiovinen kylmäkaappi | Kuten tavallinen hylly | Heijastukset; ks. [tayttoaste.md](tayttoaste.md) |
| Massatuotepaikka, läjä | Ei hyllypaikkoja – koko alue on yksi vyöhyke | Tuotetieto näytöltä tai ESL:stä; täyttö tilavuutena |
| Pahvikotelo hyllyssä | Kotelo hyllypaikan sisällä | Kotelo omana luokkanaan |

## Pseudokoodi

```python
for hyllytaso in tunnista_hyllytasot(ruudut):
    taso = sovita_taso(hyllytaso, syvyys)            # LiDAR / DA3
    oikaistu = oikaise(hyllytaso, taso)              # cm-mittakaava
    havaitut = lue_laput(oikaistu)                   # EAN, OCR, ESL-ID, asento
    odotetut = planogrammi.laput(hyllytaso.id)
    historia = realogrammi.edelliset(hyllytaso.id, n=7)
    esl = esl_järjestelmä.kiskopaikat(hyllytaso.id)

    laput = sovita_jono(havaitut, odotetut, historia, esl)   # dynaaminen ohjelmointi
    paikat = muodosta_hyllypaikat(laput, hyllyn_pää=taso.leveys)

    for tuote in segmentoi_tuotteet(oikaistu):
        paikka = suurin_päällekkäisyys(tuote, paikat, toleranssi_cm=3)
        ehdokkaat = paikka.lapun_tuote + planogrammi.naapurit(paikka) + tuoteryhmä
        tuote.sku, tuote.luotettavuus = upotushaku(tuote, ehdokkaat)
        paikka.lisää(tuote)

    for paikka in paikat:
        paikka.täyttö = laske_täyttö(paikka, syvyys)      # ks. tayttoaste.md
        if paikka.luotettavuus < KYNNYS:
            jonoon_vlm_tai_ihminen(paikka)
```

Lähteet: ks. [lahteet.md](lahteet.md).
