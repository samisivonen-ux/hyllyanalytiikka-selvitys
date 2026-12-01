# Kiinteät kamerat ja PTZ-kamerat

[← Takaisin etusivulle](../README.md)

## Kolme kameratyyppiä

| Tyyppi | Mitä näkee | Tuotetaso | Hintalaput | Päivitystiheys | Kypsyys |
|---|---|---|---|---|---|
| **Hyllyn reunan kamerat** (kuvaavat vastapäistä hyllyä) | Koko hyllyn, läheltä | Kyllä | Kyllä | Tyypillisesti tunneittain | Laajassa tuotantokäytössä |
| **Katto- ja valvontakamerat** (kiinteät) | Kylmäkaapit, päädyt, massatuotepaikat | Rajallisesti | Harvoin | Jatkuva | Käytössä erityisesti kylmäkaapeissa |
| **PTZ-kamerat** (käännettävä, zoomattava) | Esiasetetut näkymät kierroksella | Rajallisesti (arvio) | Vain zoomilla läheltä (arvio) | Kierroksen mukaan | Hyllyanalytiikassa vähän näyttöä |

## Hyllyn reunan kamerat: kypsää tekniikkaa

- **Focal Systems × Morrisons (UK):** yli 200 000 hyllyn reunan kameraa 498 myymälään kahdeksassa kuukaudessa, 400–600 kameraa myymälää kohden. Kamerat ovat akkukäyttöisiä, ne viestivät wifillä pilveen, ja suurenkin myymälän asennus kestää Focalin mukaan 1–2 päivää tai yötä. Kameroita sijoitetaan myös kylmä- ja pakastekaappeihin sekä tuoreosastolle.
- **VusionGroup Captana:** 12 megapikselin hyllykamera, joka integroituu ESL-järjestelmiin. Carrefourin Villabén pilottimyymälässä on noin 70 000 ESL-lappua, 500 kameraa ja 7 000 EdgeSense-kiskoa, ja hyllykamerat olivat käytössä 35 myymälässä. Vusion korostaa, että kamerat kuvaavat hyllyä eivätkä seuraa henkilöitä.
- **Simbe Tally Spot:** Simben robottien rinnalla toimiva kiinteä hyllykamera.

**Merkitys:** "useamman kerran päivässä" -vaatimus täyttyy kiinteillä hyllykameroilla helposti; mobiilikuvaus kattaa ne alueet, joihin kameroita ei kannata asentaa.

## Katto- ja valvontakamerat

Axis ja Shelfie toteuttivat brittiläiselle Nisa-ketjulle kylmäkaappien seurannan verkkokameroilla ja pilvianalytiikalla. Kokeilussa saatavuus pysyi noin 95 %:ssa.

## PTZ-kamerat (arvio)

PTZ-kameroista hyllyanalytiikassa ei löytynyt julkisia laajoja käyttöönottoja, joten seuraava on arvio:

**Sopii:**
- esiasetettuihin kierroksiin massatuotepaikoilla, päätyhyllyillä ja tuoreosastolla
- erityisesti öisin tai hiljaisina aikoina, kun asiakkaat eivät peitä näkymää
- karkeaan aukko- ja tilavuusseurantaan sekä hälytyksiin "tarkista tämä alue".

**Ei sovi:**
- tuotetason realogrammiin pitkillä hyllyväleillä: vino kuvakulma, etäisyys ja tarkkuus heikentävät tuotetunnistusta ja lappujen lukemista
- jatkuvaan hyllyanalytiikkaan, jos kamera on samalla turvallisuuskäytössä (zoomaus vie näkymän muualta).

**Mahdollisuus:** Depth Anything 3 voi tuottaa geometriaa myös kiinteiden kameroiden kuvista, jolloin massatuotepaikan tilavuutta voi arvioida ilman syvyyskameraa.

## Tietosuoja ja työelämän yksityisyys

- Hyllykameroiden toimittajat korostavat GDPR-yhteensopivuutta ja sitä, ettei henkilöitä seurata.
- **Valvontakameroiden käyttö uuteen tarkoitukseen** (turvallisuudesta hyllyanalytiikkaan) vaatii käyttötarkoituksen arvioinnin ja vaikutustenarvioinnin. Suomessa on lisäksi huomioitava työpaikan kameravalvontaa koskevat säännökset ja henkilöstön informointi. Tämä kannattaa käydä läpi juristin kanssa ennen pilottia.
- Tekninen suositus: henkilöiden sumennus jo kameran tai reunalaitteen päässä, ja analytiikkaan vain hyllyalueen rajaus.

Lähteet: ks. [lahteet.md](lahteet.md).
