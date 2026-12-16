# Sää

Oma mainokseton sääsivu puhelimelle. Kotipaikkakunta on oletuksena Joutseno. Yksi HTML-sivu, ei kirjastoja eikä build-vaihetta.

## Mitä sivu näyttää

Järjestyksessä ylhäältä alas:

- sää nyt: lämpötila, sääkuvake sekä tuulen nopeus ja suunta (ennusteen lähin tunti)
- sivulle vieritettävä kuvaaja: sääkuvakkeet, lämpötila, sade suurina värillisinä ja kuvioituina alueina (vettä, räntää, lunta, jäätävää) jaksoittain kertymineen ja kellonaikoineen (lumi senttimetreinä), päivän kertymä päivän nimen vieressä ja sateen todennäköisyys, tuuli ja puuskat (koko ennuste, noin 10 vuorokautta)
- joulukuussa 24.12. asti väliaikainen arvio: valkoinen vai musta joulu
- lumensyvyys lähimmältä havaintoasemalta ja karkea arvio uudesta lumesta
- lähipäivät, joista jokaisen saa avattua tunneittain
- viimeisimpänä liikkuva sadekartta: ensin tutkahavainnot noin kahdelta tunnilta, sitten ennuste 24 tunniksi

Kuvaajan alareunan varmuuspalkki on yleissääntö ennusteen iän mukaan: alle 3 vuorokautta melko luotettava, 3–7 suuntaa antava, yli 7 epävarma. Se ei ole tälle ennusteelle laskettu luku. Lähde: [Ylen meteorologin arvio](https://yle.fi/a/74-20150010). Sateen todennäköisyys tulee Ilmatieteen laitoksen ennusteesta.

Olomuoto: noin 3 vuorokautta ennusteen `PrecipitationForm`-arvosta (0 tihku, 1 vesi, 2 räntä, 3 lumi; vastaavuus tarkistettu vertaamalla samojen tuntien sääsymboleihin), sen jälkeen `WeatherSymbol3`-symbolista tai lämpötilasta. Jäätävä sade tunnistetaan `SmartSymbol`-arvoista 14 ja 17.

Ulkoasu on lasimainen: taustan taivas vaihtuu päivän, hämärän ja yön mukaan, ja kun sataa juuri nyt, näkymän yli putoaa hiutaleita tai pisaroita (ei, jos puhelimessa on vähennetty liike). Käyrät on pehmennetty niin, etteivät ne ylitä ennusteen arvoja. Tumma tila seuraa puhelimen asetusta.

Napauta kuvaajaa, niin näet sen tunnin luvut. Vierittäminen tai lukujen napauttaminen sulkee ne.

## Paikkakunta

Napauta paikkakunnan nimeä ja kirjoita toinen nimi. Jos haluat siitä kotipaikan, valitse **Aseta kotipaikaksi**. Sivu avautuu aina kotipaikkaan.

## Lisääminen kotivalikkoon

**iPhone (Safari):** avaa sivu, napauta Jaa-painiketta ja valitse *Lisää Koti-valikkoon*.

**Android (Chrome):** avaa sivu, avaa ⋮-valikko ja valitse *Lisää aloitusnäytölle* tai *Asenna sovellus*.

iPhonessa kotivalikosta avattu sivu tallentaa tietonsa erillään Safarista, joten jos vaihdat kotipaikkaa, tee se kotivalikon kuvakkeesta avatussa sivussa.

## Päivitykset

Kun sivusta julkaistaan uusi versio, avoin sovellus näyttää ilmoituksen **Lataa uusin versio**. Päivitä-nappi (↻) lataa uuden version itse. Tarkistus perustuu sivun muutosaikaan palvelimella, joten versionumeroita ei tarvitse ylläpitää.

## Ilman verkkoa

Tutkakarttaa ei tallenneta, joten se vaatii verkon. Karttakuvat (noin 0,8 Mt) haetaan vasta, kun vierität kartan kohdalle.

Sivu näyttää viimeksi haetun ennusteen ja kertoo, milloin se haettiin. Tämä edellyttää, että sivu on avattu vähintään kerran verkossa.

## Tiedot ja lisenssi

Säätiedot: [Ilmatieteen laitoksen avoin data](https://www.ilmatieteenlaitos.fi/avoin-data), lisenssi [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.fi).

Tietoja on muokattu: ajat näytetään Suomen aikaa, luvut on pyöristetty, ja päiväkohtaiset yhteenvedot, uuden lumen arvio sekä osa sateen olomuodoista päätellään sivulla.

| Mitä | Tallennettu kysely |
|---|---|
| Ennuste | `fmi::forecast::edited::weather::scandinavia::point::simple` |
| Lumensyvyys | `fmi::observations::weather::daily::timevaluepair` (antaa myös aseman nimen) |
| Sade-ennuste kartalla | `fmi::forecast::edited::weather::scandinavia::point::multipointcoverage`, 14 × 14 pistettä (noin 34 km välein), väliarvot laskettu sivulla |
| Sadetutka ja pohjakartta | WMS-tasot `Radar:suomi_rr_eureffin` ja `Basemaps:naturalearthgray` (openwms.fmi.fi) |

Sääsymbolien (`WeatherSymbol3`) selitykset: [latauspalvelun pikaohje](https://www.ilmatieteenlaitos.fi/latauspalvelun-pikaohje).

**Lumen senttimetrit ovat karkea arvio:** 1 mm lumisadetta ≈ 1 cm lunta, räntä ≈ 0,3 cm millimetriä kohti, vesisade ei kerrytä lunta.

**Jouluarvio on karkea.** Valkoiseksi lasketaan tässä vähintään 1 cm lunta jouluaattoaamuna. Arvio lähtee viimeisimmästä lumensyvyydestä ja lisää siihen ennusteen lumisateen sekä vähentää sulamisen (lämpöasteet ja vesisade). Vaihteluväli tulee kolmesta eri sulamisnopeudesta. Arvio näkyy, kun ennuste ulottuu aattoon.

## Tietosuoja

Ei mainoksia, seurantaa, evästeitä eikä ulkoisia kirjastoja. Sivu hakee tietoja ja karttakuvia vain Ilmatieteen laitokselta, joka näkee pyynnön mukana valitun paikan ja puhelimen IP-osoitteen. Kotipaikka ja viimeisin ennuste tallennetaan vain omaan selaimeen. Julkaisupalvelu (esimerkiksi GitHub Pages) näkee sivun lataukset.

## Kokeilu omalla koneella

```bash
python3 -m http.server 8787 --bind 127.0.0.1
```

Avaa sitten <http://localhost:8787>.

## Tiedostot

- `index.html` – koko sivu
- `sw.js` – pitää sivun avattavana ilman verkkoa
- `manifest.webmanifest`, `icons/` – kotivalikon nimi ja kuvake

Jos muutat `sw.js`:n tiedostolistaa, vaihda myös välimuistin nimi (`saa-v2`).
