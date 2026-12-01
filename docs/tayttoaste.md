# Täyttöaste ja tyhjät hyllypaikat

[← Takaisin etusivulle](../README.md)

## Kaksi mittaria, ei yksi

Pelkkä etukuva ei kerro, onko hylly täynnä: henkilökunta nostaa usein tuotteet eteen, jolloin etureuna näyttää täydeltä mutta takana on tyhjää. Siksi täyttöaste mitataan kahtena lukuna:

| Mittari | Määritelmä | Lähde |
|---|---|---|
| **Etureunan täyttö** | Kuinka suuri osa hyllypaikan leveydestä on tuotetta (vs. näkyvä takaseinä tai hyllyn pohja) | Värikuva (2D) |
| **Syvyystäyttö** | Kuinka syvälle tuotteita on hyllyssä: etäisyys hyllyn etureunasta ensimmäiseen tuotepintaan suhteessa hyllyn syvyyteen | LiDAR tai syvyysmalli (3D) |

Yhdistetty arvio voidaan laskea esimerkiksi näin (arvio, kalibroidaan pilotissa):

```
täyttö ≈ etureunan_täyttö × syvyystäyttö
tila = "tyhjä"     jos etureunan_täyttö < 0,1
       "vähissä"   jos täyttö < 0,3
       "riittävä"  muuten
```

Kynnysarvot kannattaa asettaa tuoteryhmittäin ja kytkeä myyntinopeuteen: nopeasti kiertävälle tuotteelle "vähissä" laukeaa aiemmin.

## LiDARin rooli – ja rajat

- **Vahvuudet:** mittakaava (senttimetrit), hyllytason asento (viistot hyllyt), syvyystäyttö lähietäisyydeltä.
- **Rajat:** iPhonen LiDARin syvyyskartta on matalaresoluutioinen, ja heijastavat, läpinäkyvät ja kiiltävät pinnat tuottavat puutteellista dataa. Kantama on noin 5 metriä, mutta tarkkuus heikkenee nopeasti etäisyyden kasvaessa.
- **Johtopäätös:** LiDAR on tuki geometrialle ja syvyydelle, ei tuotteiden tunnistamiselle. Depth Anything 3 täydentää yksityiskohtia ja toimii myös ilman LiDARia.

## Erikoistapaukset

| Tilanne | Ongelma | Ratkaisu |
|---|---|---|
| **Osin avattu pahvikotelo** (hyllyvalmis pakkaus) | Tuotteet osittain piilossa, kotelon reuna näyttää "tuotteelta" | Kotelo omana ilmaisinluokkanaan; täyttö = näkyvä sisältö + syvyys kotelon sisällä |
| **Kelmutetut juomat, lasipakkaukset** | Heijastukset, LiDAR kohisee | Heijastus vaihtelee videon ruutujen välillä → yhdistetään useita ruutuja eri kulmista; nojataan värikuvaan |
| **Lasivitriinit (kylmä)** | Ovien heijastukset, LiDAR epäluotettava lasin läpi | Mobiilissa kuvaus vinosti ja usea ruutu; pysyvä ratkaisu on kaapin sisäinen kamera |
| **Piikit** | Vain etummainen tuote näkyy | Syvyys piikin suuntaan LiDARista tai sivukulmasta; täyttö = tuotteiden määrä piikin pituudella |
| **Viistot hyllyt** | Perspektiivi vääristää leveyksiä | Oikaisu hyllytason mukaan |
| **Leipäpussit, paperipakkaukset, heijastavat pussit** | Muoto vaihtelee, tuotetason tunnistus epävarma | Nojataan lappuun, tuoteryhmään ja siihen, onko tuotetta lainkaan; teksti VLM:llä |
| **Massatuotepaikat ja läjät** | Ei hyllypaikkoja, ei säännöllistä muotoa | Vyöhykkeen tilavuus 3D-mallista suhteessa "täyteen" vertailutilaan; tuotetieto näytöltä tai ESL:stä |
| **Kampanjapakkaukset** | Ulkonäkö muuttuu | Uusi referenssikuva galleriaan; ESL/PIM-kampanjatieto ennakoi muutoksen |
| **Tuote valunut naapuripaikalle** | Väärä hälytys "väärä paikka" | Toleranssivyöhyke hyllypaikkojen rajoilla |

## Validointi

Ennen kuin mittareihin luotetaan, ne verrataan käsin laskettuun:
1. Valitaan muutama hyllyväli eri kalustetyypeistä (tavallinen, viisto, piikit, kylmäkaappi, massatuotepaikka).
2. Kuvataan useana päivänä eri aikoina.
3. Lasketaan käsin näkyvät tuotteet ja arvioidaan syvyys.
4. Mitataan virheet kalustetyypeittäin: tyhjän hyllypaikan tunnistuksen osuvuus ja kattavuus (precision/recall), täyttöasteen keskivirhe ja lapputilan oikeellisuus.

Lähteet: ks. [lahteet.md](lahteet.md).
