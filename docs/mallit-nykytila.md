# Kuva-analytiikan nykytila: mitä YOLOn jälkeen

[← Takaisin etusivulle](../README.md)

## Tiivistelmä

Vielä muutama vuosi sitten hyllyanalytiikka rakennettiin tyypillisesti yhden ilmaisinmallin (esim. YOLOv5/v8) varaan, joka koulutettiin tunnistamaan suoraan jokainen tuote omana luokkanaan. Malli piti kouluttaa uudelleen aina, kun valikoima tai pakkaus muuttui.

Vuoden 2026 lopussa vallitseva tapa on **putki, jossa jokainen osa tekee yhden asian**:

| Osa | Tehtävä | Esimerkkimalleja |
|---|---|---|
| **Yleinen ilmaisin** | Löytää kuvasta *tuotteet, hintalaput, hyllyn reunat, pahvikotelot ja aukot* – ei yksittäisiä tuotteita | YOLO26, RF-DETR |
| **Kehotteella ohjattava segmentointi** | Rajaa kohteet tekstin tai esimerkkikuvan perusteella; käytetään opetusdatan automaattiseen merkintään ja harvinaisiin tapauksiin | SAM 3 / 3.1 |
| **Tuotetunnistus kuvavertailulla** | Vertaa rajattua tuotetta referenssikuviin (upotushaku) | DINOv3 hienosäädettynä, kaupalliset upotusmallit |
| **Geometria** | Hyllytason asento, syvyys, mittakaava ja kameran liike videosta | iPhonen LiDAR + ARKit, Depth Anything 3 |
| **Poikkeusten käsittely** | Lukee hintalapun tai pakkauksen tekstin ja ratkaisee epävarmat tapaukset | Monikanavaiset kielimallit (VLM) |

Keskeinen hyöty: **uusi tuote tai kampanjapakkaus lisätään referenssikuvana, ei uudelleenkoulutuksena.**

## Ilmaisimet (detektorit)

**YOLO26 (Ultralytics).** YOLO-sarjan uusin versio. Se ei tarvitse erillistä NMS-jälkikäsittelyä (päällekkäisten laatikoiden karsintaa), mikä tasaa viivettä tiheissä näkymissä – ja hyllykuva on tyypillinen tiheä näkymä. Malli tukee tunnistuksen lisäksi segmentointia, asentoa, kierrettyjä laatikoita ja luokittelua, ja se voidaan viedä muotoihin ONNX, TensorRT, CoreML ja TFLite sekä kvantisoida (INT8/FP16). CoreML-tuki tarkoittaa, että malli voi pyöriä suoraan iPhonessa. Julkaisuajankohdaksi lähteet antavat loka–tammikuun 2025–2026. Sarjaan kuuluu myös avoimen sanaston versio YOLOE-26.

**RF-DETR (Roboflow, 2025).** Transformer-pohjainen reaaliaikainen ilmaisin. Roboflow'n vertailussa se saa COCO-aineistolla 48,4–59,9 mAP (koosta riippuen) vs. YOLO26:n 39,9–56,3. Pienet ja keskikokoiset versiot (Nano–Large) ovat Apache 2.0 -lisenssillä eli vapaasti kaupalliseen käyttöön; XL- ja 2XL-versioilla on eri lisenssi.

**Suositus:** ilmaisin koulutetaan *yleisille luokille* (tuote, hintalappu, hyllyn reuna, pahvikotelo, piikki, tyhjä hyllypaikka). Lähtöpisteeksi sopii julkinen tiheiden hyllykuvien aineisto SKU-110K, jonka päälle hienosäädetään omilla myymäläkuvilla.

## Kehotteella ohjattava segmentointi: SAM 3

Meta julkaisi SAM 3:n marraskuussa 2025 ja nopeamman SAM 3.1:n maaliskuussa 2026. Malli tunnistaa, rajaa ja seuraa videolla **kaikki** kohteet, jotka vastaavat lyhyttä tekstiä (esim. "hintalappu", "pahvilaatikko") tai rajattua esimerkkikuvaa. Metan oman testiaineiston mukaan malli yltää 75–80 %:iin ihmisen tasosta 270 000 eri käsitteellä. Roboflow on julkaissut esimerkin, jossa SAM 3 laskee hyllyn juomatölkit pelkällä tekstikehotteella ilman yhtään merkittyä opetuskuvaa.

**Käyttö tässä ratkaisussa (arvio):**
- opetusdatan automaattinen esimerkintä ilmaisimelle (ihminen vain korjaa)
- harvinaiset tai muuttuvat kohteet, joille ei kannata kouluttaa omaa luokkaa
- ei tuotantokäyttöön jokaiselle ruudulle puhelimessa – liian raskas; pilvessä erätyönä toimii.

## Tuotetunnistus kuvavertailulla

Kun ilmaisin on rajannut tuotteen, rajauksesta lasketaan upotusvektori, jota verrataan tuotekohtaisiin referenssikuviin. Tunnistus on siis hakuongelma, ei luokitteluongelma.

Heinäkuussa 2026 julkaistu tutkimus (Cat2Real) mittasi, kuinka hyvin malli tunnistaa myymäläkuvasta tuotteen, kun referenssinä on tuotekuvaston kuva:

| Malli | Oikein 1. arvauksella | Oikein 5 parhaan joukossa |
|---|---|---|
| DINOv3 ViT-L (224 px), valmis | 49,8 % | 77,2 % |
| DINOv3 ViT-L (384 px), valmis | 53,8 % | 78,1 % |
| Gemini-Embedding-2 (kaupallinen) | 68,7 % | 89,3 % |
| DINOv3 hienosäädettynä (Cat2Real, 384 px) | 80,7 % | 94,7 % |

**Johtopäätökset:**
1. Valmiit mallit eivät riitä tuotetason tunnistukseen; hienosäätö omilla myymäläkuvilla on välttämätön.
2. Referenssigalleria kannattaa koota sekä tuotekuvastosta (PIM, GS1-tuotekuvat) että myymälästä itse kuvatuista rajauksista.
3. Tunnistusta ei kannata jättää pelkän kuvan varaan: **hintalapun EAN ja planogrammi rajaavat ehdokasjoukon** muutamaan tuotteeseen, jolloin tarkkuus nousee selvästi (arvio).

## Geometria videosta: Depth Anything 3

ByteDance Seedin Depth Anything 3 (marraskuu 2025, ICLR 2026) laskee yhtenäisen syvyyden ja kameran asennon mistä tahansa kuvamäärästä – yhdestä kuvasta tai kokonaisesta videosta. Kehittäjien mukaan se on selvästi parempi kuin VGGT monikuvageometriassa ja kameran asennon arvioinnissa. Joulukuussa 2025 julkaistu striimausversio käsittelee pitkiä videoita alle 12 Gt:n näytönohjainmuistilla.

**Merkitys:** hyllyn tason asennon, syvyyden ja 3D-mallin saa myös puhelimista, joissa ei ole LiDARia, sekä kiinteiden kameroiden kuvista. LiDARilla varustetussa iPhonessa LiDAR antaa mittakaavan ja DA3 tarkemman yksityiskohdan (arvio).

## Kielimallit poikkeuksiin

Monikanavaiset kielimallit (esim. Gemini, Claude, GPT-sarja, avoimista Qwen-VL) lukevat hintalapun, kampanjatarran tai pakkauksen tekstin ja osaavat päätellä epäselviä tilanteita. Ne ovat kuitenkin liian hitaita ja kalliita jokaiselle tuoterajaukselle.

**Suositus (arvio):** kielimalli käsittelee vain ne hyllypaikat, joissa muiden osien luotettavuus jää alle kynnyksen, ja sen ratkaisut tallennetaan opetusdataksi.

## Ehdotettu malliketju

| Vaihe | Missä | Malli |
|---|---|---|
| Kuvauksen ohjaus (liian nopea liike, kuvaamatta jääneet kohdat) | Puhelimessa | YOLO26-nano (CoreML) |
| Yleinen tunnistus ja segmentointi | Pilvi | RF-DETR tai YOLO26, hienosäädetty |
| Opetusdatan merkintä | Pilvi, erätyö | SAM 3.1 + ihmisen tarkistus |
| Tuotetunnistus | Pilvi | Hienosäädetty DINOv3 + vektorihaku, ehdokkaat rajattu lapun ja planogrammin perusteella |
| Geometria | Puhelin + pilvi | ARKit + LiDAR, Depth Anything 3 |
| Poikkeukset | Pilvi | VLM, tulos takaisin opetusdataksi |

Lähteet: ks. [lahteet.md](lahteet.md).
