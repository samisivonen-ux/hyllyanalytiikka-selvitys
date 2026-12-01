# Mobiilikuvaus käsivaralta

[← Takaisin etusivulle](../README.md)

## Lähtöoletukset

- Kuvataan puhelimella käsivaralta, ilman lisävaloa.
- Laite: iPhone Pro, jossa LiDAR (toimii myös ilman LiDARia heikommalla syvyystarkkuudella).
- Tavoite: koko myymälän tai valittujen tuoteryhmien realogrammi useamman kerran päivässä, yhdessä kiinteiden kameroiden kanssa.

## Mitä puhelin tallentaa

ARKit tallentaa samanaikaisesti:
- **värikuvan** (video)
- **LiDARin syvyyskartan**
- **kameran asennon ja sijainnin** jokaiselle ruudulle.

Asennon ansiosta ruudut voidaan koota **oikaistuksi, mittakaavaiseksi kuvaksi koko hyllyvälistä** (ortokuva) ilman perinteisen panoraamaliitoksen virheitä.

## Kuvausohje (luonnos, tarkennetaan pilotissa)

| Asia | Ohje | Peruste |
|---|---|---|
| Etäisyys | Noin 1–1,5 m hyllystä | LiDARin syvyys on tarkimmillaan lähellä; hintalaput luettavissa |
| Nopeus | Rauhallinen kävely; sovellus varoittaa liian nopeasta liikkeestä | Liike-epäterävyys ilman lisävaloa |
| Korkeus | Puhelin rinnan korkeudella, alimmat ja ylimmät hyllyt erillisellä kallistuksella tai toisella kierroksella | Kattavuus ilman jyrkkää perspektiiviä |
| Lasiovet | Pieni sivukulma, ei kohtisuoraan | Vähentää heijastuksia |
| Valotus | Lyhyt valotusaika, suuri ruutunopeus; terävimmät ruudut valitaan automaattisesti | Myymälävalaistus riittää yleensä lyhyelle valotukselle (arvio) |

## Puhelimessa vs. pilvessä

| Puhelimessa (reaaliaikainen) | Pilvessä (erätyö) |
|---|---|
| Kevyt YOLO26-nano (CoreML): varoittaa liian nopeasta liikkeestä, kuvaamatta jääneistä kohdista ja epäterävyydestä | Raskaat mallit: tunnistus, segmentointi, tuotetunnistus, DA3-geometria |
| Hyllytason tunnistus ja kuvauksen eteneminen ruudulla | Hyllypaikkojen muodostus, täyttöaste, realogrammin päivitys |
| Kasvojen sumennus ennen lähetystä (tietosuoja) | Poikkeusten käsittely VLM:llä ja ihmisellä |

## Vertailukohta markkinoilla

Scandit ShelfView on lähin valmis vastine: se kerää hyllykuvaa mobiililaitteilla, kiinteillä kameroilla ja roboteilla, lukee hintalapuista viivakoodin ja hinnan, tunnistaa tuotteet ja kokoaa realogrammin. Scanditin mukaan suurehkon yhdysvaltalaisketjun hintalappuauditoinnissa 9 % lapuista oli väärin, ja käsin tehty tarkistus vei asiakkaalla noin 1,5 tuntia sataa lappua kohden.

## Tietosuoja

Mobiilikuvissa näkyy asiakkaita ja henkilökuntaa. Suositus: kasvojen ja henkilöiden automaattinen sumennus jo puhelimessa ennen lähetystä, ja kuvien säilytysaika rajataan realogrammin tarpeeseen.

Lähteet: ks. [lahteet.md](lahteet.md).
