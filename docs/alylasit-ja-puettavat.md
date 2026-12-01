# Älylasit ja puettavat anturit datan keräämisessä ja myymälätyössä

[← Takaisin etusivulle](../README.md)

## Lyhyesti

Puettavilla laitteilla on kaksi eri käyttöä, jotka kannattaa pitää erillään:

1. **Työn ohjaus:** laseissa näkyy seuraava tehtävä, keräilypaikka tai reitti (pick-by-vision, toimitukset).
2. **Datan keruu sivutuotteena:** työntekijän mukana kulkeva kamera kuvaa hyllyjä ilman erillistä kierrosta (passiivinen realogrammi).

Toinen käyttö on tämän selvityksen kannalta kiinnostavampi: se voisi tuottaa realogrammin **useita kertoja päivässä** ilman robotteja tai kiinteitä kameroita (arvio).

## Markkinan tila 2026

| Toimija | Mitä | Tila |
|---|---|---|
| **Meta × EssilorLuxottica** | Ray-Ban- ja Oakley-älylasit kuluttajille; Meta Ray-Ban Display -lasit (noin 800 dollaria) näytöllä | Yli 7 miljoonaa myytyä laseja 2025, yli kolminkertaisesti edellisvuosiin verrattuna. Tavoite 10 miljoonan vuosituotannosta. |
| **EssilorLuxottica × SAP** | Tekoälylasit myymälähenkilöstölle | Yhtiön noin 15 000 myymälää toimii SAP:n järjestelmässä, ja se pilotoi SAP:n kanssa Joule-pohjaisia käyttötapauksia laseissa. SAP Sapphire Madrid 2026 -esittelyssä lasit tunnistivat palaavan asiakkaan, hakivat ostohistorian ja ehdottivat lisäostoja. |
| **Amazon "Amelia"** | Kuljettajien älylasit: navigointi, pakettien skannaus, toimituskuvat | Prototyyppi julkistettiin lokakuussa 2025. Satoja kuljettajia on testannut laseja oikeilla reiteillä Pohjois-Amerikassa. |
| **Augmodo** | Rintaan kiinnitettävä kamera (SmartBadge), joka kuvaa hyllyjä työn ohessa | 37,5 milj. dollarin A-kierros (2025) ja 21 milj. dollaria lisää (2026, arvostus 350 milj. dollaria). Ensimmäinen suuri asiakas Chemist Warehouse (Australia) siirtyi pilotista koko ketjun sopimukseen. Asennus alle 20 minuutissa. |

### Augmodon oppi: lasit vai kamera?

Augmodo aloitti älylaseilla, jotka korvaisivat käsiskannerin. Asiakkaiden palautteen perusteella yhtiö totesi, että noin **80 % laseista saatavasta arvosta oli dataa**, ja sen sai kerättyä rintakameralla. Toimitusjohtaja kuvaa ratkaisua "hyllyjen Google Street View'ksi". Yhtiön mukaan laite suodattaa jo paikan päällä niin, että vain hyllydata käsitellään, eikä työntekijöitä tai asiakkaita seurata.

## Pick-by-vision: mitä tutkimus sanoo

| Havainto | Lähde | Luotettavuus |
|---|---|---|
| Lasit estävät virheitä aktiivisesti paremmin kuin paperilistat ja kärryn näytöt; virheet havaitaan aikaisin | Vidovič & Gajšek 2020, Mariborin yliopisto | Laboratorio |
| Lasit muuttavat odotusaikaa arvoa tuottavaksi työksi | Epe ym. 2024, *Logistics* (MDPI): saksalaisen logistiikkayrityksen data ja haastattelut | Suosittelee käyttöä, mutta nostaa esiin työntekijöiden vastustuksen ja terveyshuolet |
| Coca-Cola HBC: keräilytarkkuus 99,99 % kahdessa kuukaudessa, keräilysuorituskyky +6–8 %, yli 1 000 keräilijää 17 maassa | TeamViewer | Toimittajan asiakastarina |

**Arvio:** Pick-by-vision toimii varastossa, jossa tehtävä on toistuva ja sijainti tarkasti tiedossa. Myymälän käytävällä hyöty on epävarmempi, koska keräilijä joutuu väistelemään asiakkaita ja sijainnit muuttuvat.

## Data robottien koulutukseen

- Tutkijat käyttävät ihmisen näkökulmasta kuvattua videota robottien opettamiseen. NYU:n EgoZero oppi Metan Project Aria -tutkimuslaseilla kuvatusta ihmisen työstä seitsemän tehtävää ilman robottidataa (70 % onnistuminen, 20 minuuttia dataa tehtävää kohden).
- Robottidatan kerääminen etäohjauksella on kallista. Ihmisen työstä kuvattu video on halvempi ja helpommin skaalautuva vaihtoehto (arvio).
- **Arvio tähän käyttötapaukseen:** Myymälätyöntekijöiden kuvaama video hyllyjen täytöstä voisi olla arvokasta robotiikan koulutusdataa. Se vaatii kuitenkin selvän sopimuksen, yhteistoimintamenettelyn ja tietosuojaratkaisun. → [Sääntely](saantely.md)
- Microsoft Research ja Texasin yliopisto näyttivät jo 2014 (MobiCom), että pienen älylasikäyttäjäjoukon datasta voi päätellä myymälän tuotesijoittelun.

## Riskit (arvio)

| Riski | Miksi | Hallinta |
|---|---|---|
| Asiakkaiden ja työkavereiden kuvaaminen | GDPR ja työelämän tietosuojalaki | Sumennus jo laitteessa, vain hyllyt talteen, selvä merkintä kuvaavasta laitteesta |
| Muuttuminen suorituksen seurannaksi | Tekoälyasetuksen liite III (2.12.2027); tutkimusnäyttö ei tue hyötyä | Data hyllyistä, ei henkilöistä → [Myymälätyön tehokkuus](myymalatyon-tehokkuus.md) |
| Terveys ja jaksaminen | Näyttö silmän edessä koko vuoron | Lyhyet jaksot, vapaaehtoisuus, työterveys mukaan |
| Akut ja laitteet | Akkuasetuksen 11 artikla (18.2.2027) | Varmista toimittajalta |

## Suositus tähän käyttötapaukseen (arvio)

1. **Aloita olemassa olevilla laitteilla:** iPhone-kuvaus kuvausohjeen mukaan. → [Mobiilikuvaus](mobiilikuvaus.md)
2. **Kokeile rintakameraa passiiviseen keruuseen** yhdessä myymälässä, jossa on verkkokaupan keräilyä (paljon kulkijoita).
3. **Käytä laseja vain, kun kädet tarvitaan vapaiksi** (takavarasto, verkkotilausten keräily).
4. **Älä yhdistä dataa yksittäiseen työntekijään.** Kerää hyllyn tila, ei henkilön suoritus.

Lähteet: ks. [lahteet.md](lahteet.md#laajennus-älylasit-ja-puettavat).
