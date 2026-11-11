# Ensimmäinen verkkosivu: askel askeleelta
 
Tässä projektissa teet itse pienen oman verkkosivuston alusta loppuun. Aloitat tyhjästä kansiosta ja valmista koodipohjaa ei tarvita. Lopputulos on kahden sivun esittelysivusto, joka toimii myös puhelimella ja jonka voi käyttää näppäimistöllä.
 
Voit tehdä sivun **omasta aiheestasi**: harrastus, suosikkipeli, lemmikki, kuvitteellinen yritys tai vaikka oma portfolio. Ohjeessa esimerkkinä on henkilökohtainen esittelysivu, mutta aiheen voi vaihtaa vapaasti, kunhan se on asiallinen.
 
**Apuna kannattaa pitää auki:**
- HTML-ohje
- CSS-ohje
- [MDN Web Docs](https://developer.mozilla.org/) tarkempiin kysymyksiin

Ohjeessa viitataan niihin muodossa *(HTML-ohje, kappale 4)*.
 
## Mitä tarvitset
 
- Visual Studio Code asennettuna (ks. VS Code -ohje)
- Selain (Edge tai Firefox)
- Muutama kuva (oma kuva tai vapaasti käytettävä kuva kurssin linkkilistasta)

## Valmis lopputulos
 
Sivuston rakenne:
 
```
ensimmainen-sivu/
├── index.html        ← etusivu
├── yhteys.html       ← yhteystiedot
├── css/
│   └── style.css     ← kaikki tyylit
└── kuvat/
    └── kuva.jpg      ← omat kuvat
```
 
Tehdään yksi vaihe kerrallaan. **Tallenna (`Ctrl + S`) ja päivitä selain (`F5`) jokaisen vaiheen jälkeen**, jotta näet heti, mitä muutos teki. Jos jokin menee rikki, tiedät, mikä viimeisin muutos sen aiheutti. Alla olevassa kuvassa on esimerkki miltä sivu suurin piirtein näyttää jos koodi on onnistuneesti kirjoitettu. Tavoitteena on saada yksinkertainen pohja, jota voi jatkojalostaa toisen tutoriaalin kanssa tai itsenäisesti kokeillen.

![Valmis sivusto.](https://github.com/esalho/WebResources/blob/13530b04bd1adf35468c06a52ca6a5b8bc36f0df/img/web-ex-01.png)

---
 
## Vaihe 1: Kansio ja tiedostot
 
1. Luo tietokoneelle uusi kansio nimeltä `ensimmainen-sivu` (tai vastaava) paikkaan, jonka löydät myöhemmin. Kansio voi olla koneella paikallisesti, mutta suosittelen hyödyntämään ensisijaisesti OneDrivea, jotta tiedostot saa auki eri koneella tarvittaessa.
2. Avaa VS Code ja valitse **File → Open Folder...** ja valitse luomasi kansio.
3. Luo Explorer-paneelissa (vasemmalla) tiedostot ja kansiot painamalla kansion nimen vieressä olevia kuvakkeita (**New File** ja **New Folder**):
   - tiedosto `index.html`
   - kansio `css` ja sen sisälle tiedosto `style.css`
   - kansio `kuvat`

**Nimeämissäännöt:** käytä vain pieniä kirjaimia, älä käytä välilyöntejä tai ä-, ö- ja å-kirjaimia. Käytä tarvittaessa viivaa: `oma-kuva.jpg`. Tiedoston nimen pitää vastata tarkasti sitä, mitä kirjoitat koodiin.
 
**Vinkki Windowsissa:** laita tiedostopäätteet näkyviin (Resurssienhallinta → Näytä → Tiedostotunnisteet), niin näet tiedoston oikean nimen.
 
---
 
## Vaihe 2: HTML:n perusrunko
 
Avaa `index.html`. Kirjoita tiedoston ensimmäiselle riville `!` ja paina `Tab`. VS Code luo perusrungon automaattisesti. Muokkaa siitä seuraavanlainen:
 
```html
<!DOCTYPE html>
<html lang="fi">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Oma esittelysivuni</title>
</head>
<body>
 
  <h1>Tervetuloa sivulleni</h1>
 
</body>
</html>
```
 
Tarkista, että `lang` on arvossa `fi` (ei `en`) ja että `<title>` kertoo sivun nimen.
 
**Avaa sivu selaimessa:** etsi `index.html` Resurssienhallinnasta ja avaa se kaksoisklikkaamalla. (Jos olet asentanut Live Server -lisäosan, voit myös klikata tiedostoa hiiren oikealla ja valita **Open with Live Server**.)
 
Jos näet otsikon selaimessa, ensimmäinen sivusi toimii!
 
📖 *HTML-ohje, kappale 2 (Sivun perusrunko), sekä DOCTYPE-selitys*
 
---
 
## Vaihe 3: Sivun rakenne
 
Nyt sivulle tehdään rakenne. Korvaa `<body>`-osan sisältö seuraavalla:
 
```html
<body>
 
  <header>
    <h1>Oma esittelysivuni</h1>
    <nav>
      <ul>
        <li><a href="index.html">Etusivu</a></li>
        <li><a href="yhteys.html">Yhteystiedot</a></li>
      </ul>
    </nav>
  </header>
 
  <main>
    <section>
      <h2>Tietoa minusta</h2>
      <p>Kirjoita tähän muutama lause itsestäsi tai valitsemastasi aiheesta.</p>
    </section>
 
    <section>
      <h2>Kiinnostuksen kohteeni</h2>
      <ul>
        <li>Ensimmäinen asia</li>
        <li>Toinen asia</li>
        <li>Kolmas asia</li>
      </ul>
    </section>
  </main>
 
  <footer>
    <p>&copy; 2026 Sinun nimesi</p>
  </footer>
 
</body>
</html>
```
 
**Kokeile itse:**
- Korvaa tekstit omillasi.
- Lisää kolmas `<section>` toisen alle ja keksi sille otsikko.
Linkki `yhteys.html` ei vielä toimi, koska sivua ei ole olemassa. Se korjataan vaiheessa 8.
 
Huomaa, että sivulla on vain **yksi `h1`** ja alaotsikot ovat `h2`. Ulkoasu on vielä yksinkertainen, koska CSS puuttuu. Se tulee seuraavaksi.
 
📖 *HTML-ohje, kappaleet 3 (otsikot), 6 (listat) ja 7 (semanttiset elementit)*
 
---
 
## Vaihe 4: Kuva
 
1. Lisää kuva `kuvat`-kansioon, esimerkiksi `kuvat/kuva.jpg`. Voit vetää tiedoston VS Coden Explorer-paneeliin.
   - Kuvan kannattaa olla enintään noin 1 000 pikseliä leveä ja alle 500 kt. Liian iso kuva hidastaa sivua.
   - Koneella pitäisi olla asennettuna Adobe Photoshop, jonka avulla kuvia voi rajata ja pakata.
   - Jos käytät muiden tekemää kuvaa, tarkista käyttöoikeus. Kurssin linkkilistassa on kuvapankkeja, joiden kuvia saa käyttää vapaasti.
2. Lisää kuva `Tietoa minusta` -osion `<section>`-elementtiin otsikon jälkeen:

```html
<img src="kuvat/kuva.jpg" alt="Kuvaile tähän, mitä kuvassa on" width="600" height="400">
```
 
3. Vaihda `alt`-tekstiksi lyhyt kuvaus kuvan sisällöstä. Vaihda myös `width` ja `height` vastaamaan kuvasi todellisia mittoja (tai poista ne, jos et tiedä niitä).
Jos kuva ei näy, tarkista:
- onko tiedostonimi täsmälleen sama (myös pääte `.jpg` / `.jpeg` / `.png`)?
- onko kuva oikeassa kansiossa?
- onko `src`-polku oikein? (`kuvat/kuva.jpg`, ei `/kuvat/kuva.jpg`)

> **Tietosuoja:** älä laita sivulle puhelinnumeroa, kotiosoitetta, koulun tunnistetietoja tai muiden ihmisten kuvia ilman heidän lupaansa. Harjoitustehtävissä on suositeltavaa käyttää vaikka Erkki Esimerkkiä tai jotakin vastaavaa nimeä. Jos harjoitustehtävässä täytyy käyttää oikeita tietoja, siitä mainitaan erikseen.
 
📖 *HTML-ohje, kappale 5 (Kuvat)*
 
---
 
## Vaihe 5: CSS-tiedoston liittäminen
 
Lisää `index.html`-tiedoston `<head>`-osaan, `<title>`-rivin jälkeen:
 
```html
<link rel="stylesheet" href="css/style.css">
```
 
Avaa `css/style.css` ja kirjoita ensimmäiset säännöt:
 
```css
*, *::before, *::after {
  box-sizing: border-box;
}
 
body {
  margin: 0;
  font-family: system-ui, sans-serif;
  font-size: 1rem;
  line-height: 1.6;
  color: #222222;
  background-color: #f8f8f8;
}
```
 
Päivitä selain. Fontti, riviväli ja taustaväri ovat muuttuneet. Jos mikään ei muuttunut, tarkista `href`-polku (`css/style.css`) ja että tallensit tiedoston.
 
**Kokeile itse:** vaihda taustaväri ja tekstin väri omiin lempiväreihisi. Tarkista väriyhdistelmän kontrasti työkalulla [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/). Tekstin ja taustan kontrastin pitää olla vähintään 4.5 : 1.
 
📖 *CSS-ohje, kappaleet 2 (CSS:n liittäminen), 4 (selaimen oletusmuotoilut), 5 (värit ja tekstit) ja 6 (laatikkomalli)*
 
---
 
## Vaihe 6: Sisällön keskittäminen ja leveys
 
Pitkät tekstirivit leveällä näytöllä ovat vaikeita lukea. Rajataan sisältö keskelle sivua. Yksinkertaisin tapa on antaa `header`-, `main`- ja `footer`-elementeille sama luokka ja tehdä luokalle yksi CSS-sääntö.
 
**HTML:** lisää luokka kolmeen elementtiin:
 
```html
<header class="sailio">
<main class="sailio">
<footer class="sailio">
```
 
**CSS:**
 
```css
.sailio {
  max-width: 60rem;
  margin-inline: auto;
  padding-inline: 1rem;
}
```
 
Muuta selainikkunan leveyttä. Sisältö pysyy keskellä ja reunoille jää tilaa. Pienellä näytöllä sisältö täyttää koko leveyden.
 
📖 *CSS-ohje, kappale 7 (Sisällön keskittäminen)*
 
---
 
## Vaihe 7: Otsikko, valikko ja ulkoasu
 
Lisää CSS-tiedostoon:
 
```css
h1, h2 {
  line-height: 1.2;
}
 
h1 {
  font-size: clamp(1.75rem, 1rem + 4vw, 3rem);
}
 
header {
  padding-block: 1rem;
  border-bottom: 2px solid #1a73e8;
}
 
nav ul {
  list-style: none;
  margin: 0;
  padding: 0;
  display: flex;
  gap: 1rem;
  flex-wrap: wrap;
}
 
a {
  color: #0b57d0;
}
 
a:hover {
  color: #08397f;
}
 
section {
  margin-block: 2rem;
}
 
img {
  max-width: 100%;
  height: auto;
}
 
footer {
  padding-block: 1rem;
  border-top: 1px solid #cccccc;
  font-size: 0.875rem;
}
```
 
Mitä tapahtui?
- Valikon lista muuttui vaakasuuntaiseksi (`display: flex`, ks. CSS-ohje kappale 8).
- Listamerkit ja vasen tyhjä tila poistuivat (selaimen oletusmuotoilu ylikirjoitettiin, ks. CSS-ohje kappale 4).
- Kuva ei ylitä näytön leveyttä (`max-width: 100%`).
- Otsikon koko mukautuu ruudun leveyteen (`clamp`, ks. CSS-ohje kappale 12).

**Kokeile itse:**
- Vaihda valikon linkkien väli (`gap`).
- Anna `section`-elementeille oma taustaväri ja `padding: 1rem`.

📖 *CSS-ohje, kappaleet 3 (valitsimet), 8 (Flexbox) ja 11 (muita hyödyllisiä asioita)*
 
---
 
## Vaihe 8: Toinen sivu
 
1. Luo uusi tiedosto `yhteys.html` samaan kansioon kuin `index.html`.
2. Kopioi `index.html`-tiedostosta `<head>`-osa ja `<header>`, `<footer>`-osat, ja kirjoita uusi sisältö `<main>`-osaan:
```html
<!DOCTYPE html>
<html lang="fi">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Yhteystiedot | Oma esittelysivuni</title>
  <link rel="stylesheet" href="css/style.css">
</head>
<body>
 
  <header class="sailio">
    <h1>Oma esittelysivuni</h1>
    <nav>
      <ul>
        <li><a href="index.html">Etusivu</a></li>
        <li><a href="yhteys.html">Yhteystiedot</a></li>
      </ul>
    </nav>
  </header>
 
  <main class="sailio">
    <h2>Yhteystiedot</h2>
    <p>Voit ottaa yhteyttä sähköpostitse:
      <a href="mailto:nimi@example.com">nimi@example.com</a>
    </p>
  </main>
 
  <footer class="sailio">
    <p>&copy; 2026 Sinun nimesi</p>
  </footer>
 
</body>
</html>
```
 
3. Vaihda `<title>` kuvaavaksi. Selaimen välilehdellä pitäisi näkyä eri otsikko kuin etusivulla.
4. Kokeile, että valikon linkit vievät sivulta toiselle molempiin suuntiin.

Käytä esimerkkiosoitetta (`nimi@example.com`), älä omaa oikeaa sähköpostiosoitettasi. Sivuille ei myöskään tarvitse tai ole suositeltavaa laittaa omia oikeita henkilötietoja.
 
Näin pitkä toisto (sama header ja footer jokaisella sivulla) on normaalia aloittelijan sivustossa. Isommissa sivustoissa sama asia hoidetaan pohjatiedostoilla tai työkaluilla.

📖 *HTML-ohje, kappale 4 (Linkit)*

---

## Vaihe 9: Responsiivisuus eli puhelinnäkymä

1. Avaa selaimen kehittäjätyökalut painamalla `F12`.
2. Valitse laitenäkymä (ikoni, joka muistuttaa puhelinta ja tablettia, tai pikanäppäin `Ctrl + Shift + M` Edgessä ja Firefoxissa).
3. Valitse puhelimen koko ja tutki sivua. Tarkista:
   - mahtuuko sisältö ruutuun ilman sivuttaisvieritystä?
   - onko teksti luettavaa?
   - ovatko linkit riittävän isoja painettavaksi sormella?
Jos jokin ei mahdu, etsi syy. Usein kyseessä on kiinteä `width` tai iso kuva ilman `max-width: 100%` -sääntöä.
 
**Lisätehtävä: kortit**, jotka asettuvat itsestään riviin tai pinoon. Lisää `index.html`-tiedostoon uusi osio:
 
```html
<section>
  <h2>Suosikkini</h2>
  <div class="kortit">
    <article class="kortti">
      <h3>Ensimmäinen</h3>
      <p>Lyhyt kuvaus.</p>
    </article>
    <article class="kortti">
      <h3>Toinen</h3>
      <p>Lyhyt kuvaus.</p>
    </article>
    <article class="kortti">
      <h3>Kolmas</h3>
      <p>Lyhyt kuvaus.</p>
    </article>
  </div>
</section>
```
 
```css
.kortit {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(15rem, 1fr));
  gap: 1rem;
}
 
.kortti {
  padding: 1rem;
  background-color: #ffffff;
  border: 1px solid #dddddd;
  border-radius: 0.5rem;
}
```
 
Muuta selainikkunan leveyttä: kortit asettuvat leveällä näytöllä vierekkäin ja kapealla pinoon.
 
📖 *CSS-ohje, kappale 9 (Responsiivisuus)*
 
---
 
## Vaihe 10: Saavutettavuuden tarkistus
 
Käy sivusi läpi tämän listan mukaan. Merkitse jokainen kohta, kun se on kunnossa.
 
- [ ] Sivulla on `lang="fi"` ja `<title>`, joka kuvaa sivua
- [ ] Sivulla on vain yksi `h1` ja otsikkotasot etenevät järjestyksessä (`h1` → `h2` → `h3`)
- [ ] Jokaisella kuvalla on `alt`-teksti, joka kuvaa kuvan sisältöä
- [ ] Linkkien teksti kertoo, minne linkki vie (ei "klikkaa tästä")
- [ ] Teksti erottuu taustasta (kontrasti vähintään 4.5 : 1)
- [ ] Sivu käyttää rakenne-elementtejä `header`, `nav`, `main`, `footer`
- [ ] Sivun voi käyttää pelkällä näppäimistöllä: paina `Tab`-näppäintä toistuvasti. Näetkö jokaisen linkin kohdalla selvän korostuksen?
- [ ] Sivu toimii, kun selain on zoomattu 200 % (`Ctrl` + `+`)
- [ ] Sivu toimii puhelimen kokoisella näytöllä

**Jos Tab-korostus ei näy tai on heikko**, lisää:
 
```css
a:focus-visible {
  outline: 3px solid #1a73e8;
  outline-offset: 2px;
}
```
 
📖 *CSS-ohje, kappale 10 (Saavutettavuus)*
 
---
 
## Vaihe 11: Koodin tarkistus
 
1. Siisti koodi VS Codessa: avaa tiedosto ja paina `Shift + Alt + F`.
2. Tarkista HTML: kopioi koodi osoitteeseen [validator.w3.org](https://validator.w3.org/) (**Validate by Direct Input**) ja korjaa virheet.
3. Tarkista CSS: [jigsaw.w3.org/css-validator](https://jigsaw.w3.org/css-validator/).
4. Avaa selaimen kehittäjätyökalut (`F12`) ja katso Console-välilehdeltä, onko virheilmoituksia. Network-välilehdellä punaisella näkyvä `404` tarkoittaa, ettei tiedostoa löytynyt (yleensä väärä polku).

**Yleisiä virheitä:**
 
| Oire | Todennäköinen syy |
|---|---|
| CSS ei vaikuta mihinkään | `href`-polku väärin tai tiedostoa ei ole tallennettu |
| Kuva ei näy | Tiedostonimi tai polku ei täsmää |
| ä ja ö näkyvät oudosti | `<meta charset="UTF-8">` puuttuu tai tiedostoa ei ole tallennettu UTF-8-muodossa |
| Yksi muutos rikkoi koko sivun | Tagi jäi sulkematta tai puolipiste puuttuu CSS:stä. Kumoa muutos (`Ctrl + Z`) ja kokeile uudelleen. |
| Jokin ulkoinen tiedosto (fontti, kuva tms.) ei toimi | Kokeile päivittää sivu `Ctrl + F5` ja tarkista, että linkitys on oikein |
 
---
 
## Vaihe 12: Bonus (valinnainen)
 
Valitse yksi tai useampi:
 
1. **Tumma teema**: lisää nappi, joka vaihtaa sivun väriteemaa *(JavaScript-ohje, kappale 11b)*.
2. **Mobiilivalikko**: valikko, joka avautuu napista pienellä näytöllä *(JavaScript-ohje, kappale 11a)*.
3. **Kolmas sivu**: lisää esimerkiksi `galleria.html` ja linkitä se valikkoon (muista lisätä uusi linkki jokaiseen tiedostoon).
4. **Oma värimaailma CSS-muuttujilla**: siirrä värit `:root`-osaan ja käytä niitä `var(--nimi)`-muodossa *(CSS-ohje, kappale 12)*.
5. **Taulukko**: lisää sivulle taulukko, esimerkiksi suosikkielokuvista tai pelien arvosanoista *(HTML-ohje, kappale 10)*.

---
 
## Valmis?
 
Tarkista, että sivustosi sisältää:
 
- [ ] kaksi toimivaa sivua, joiden välillä voi siirtyä
- [ ] ainakin yhden kuvan `alt`-tekstillä
- [ ] oman CSS-tiedoston ja värit, jotka valitsit itse
- [ ] valikon, joka on tehty listasta
- [ ] sivun, joka toimii puhelimen kokoisella näytöllä
- [ ] koodin, jossa ei ole HTML-validaattorin virheitä

Näytä valmis työ opettajalle.
 
## Jumissa?
 
1. **Lue virheilmoitus tai katso selaimen konsolia** (`F12`).
2. **Kumoa viimeisin muutos** (`Ctrl + Z`) ja katso korjaako se sivun.
3. **Vertaa koodiasi tämän ohjeen esimerkkiin** merkki merkiltä: puuttuuko lainausmerkki, kulmasulku tai kenoviiva?
4. **Lue ohjeita tai dokumentaatiota**: HTML-ohje, CSS-ohje tai [MDN](https://developer.mozilla.org/).
5. **Kysy kaverilta tai opettajalta**. Kerro, mitä yritit, mitä odotit tapahtuvan ja mitä oikeasti tapahtui.
6. **Kysy tekoälyltä**. Voit myös antaa tekoälylle sen osan koodista, joka ei toimi haluamallasi tavalla ja pyytää selventämään missä virhe tapahtuu.

## Lopuksi: mitä tässä oikeasti opetellaan?

Tämän projektin tarkoitus ei ole olla tyhjentävä katsaus web-ohjelmoinnin alkeisiin, eikä sinun tarvitse muistaa kaikkea ulkoa. Tarkoitus on oppia **perusteet**, joiden avulla voit:

- **lukea valmista koodia** ja ymmärtää, mitä se tekee
- **tehdä pieniä muokkauksia**: vaihtaa väri, lisätä kuva, korjata linkki
- **löytää tietoa** dokumentaatiosta, kun et muista jotain
- **tunnistaa, mikä meni pieleen**, kun jokin ei toimi

Tämä on aitoa ammattitaitoa. Ohjelmoijat lukevat ja muokkaavat valmista koodia huomattavasti enemmän kuin kirjoittavat uutta tyhjästä. Ammattilaisetkin hakevat jatkuvasti tietoa dokumentaatiosta, kuten MDN:stä, koska kukaan ei muista kaikkea. Kopioi, muokkaa, riko ja korjaa on täysin hyväksyttävä tapa oppia.

### Jos koodaaminen tuntuu vaikealta tai turhauttavalta

Se on aivan normaalia. Muutama asia, jonka kannattaa muistaa:

- **Virheet kuuluvat asiaan.** Jokainen ohjelmoija on unohtanut sulkea tagin tai laittanut puolipisteen väärään paikkaan, ja moni on tuijottanut ruutua tunnin ennen kuin virhe on löytynyt (myös opettaja on unohtanut kirjoittaa yksinkertaisia asioita ja melkein repinyt hiuksia päästä).
- **Pienet askeleet toimivat.** Muuta yksi asia, tallenna, päivitä selain ja katso mitä tapahtui. Jos jokin hajosi, kumoa muutos (`Ctrl + Z`).
- **Sinun ei tarvitse ymmärtää kaikkea kerralla.** Riittää, että tiedät, mistä asioita löytyy, ja että ymmärrät kokonaisuuden: HTML kertoo rakenteen ja CSS ulkoasun.
- **Kysyminen on osa työtä.** Kun pyydät apua, kerro mitä yritit, mitä odotit tapahtuvan ja mitä oikeasti tapahtui.
- **Aloittelijana koodaus ja ohjelmointi vaativat aikaa ja työtä.** Tietokoneen logiikka voi ihmiselle tuntua välillä hämmentävältä, mutta kun koodi- tai ohjelmointikielen logiikan tajuaa, muuttuu koodin kirjoittaminen helpommaksi ja sen jälkeen uuden kielen opettelu on helpompaa. 
- **Visual Studio Code** tarjoaa myös lyhyitä selityksiä eri HTML-elementeistä ja oheessa on myös linkki Mozillan dokumentaatioon, joten yksittäisiä elementtejä ei tarvitse Googlettaa erikseen.

![Visual Studio Coden tooltip.](https://github.com/esalho/WebResources/blob/1cf68cda2704fc66f6a8a7f6bbef8744a47c4d77/img/web-ex-02.png)

### Jos HTML ja CSS tuntuvat liian yksinkertaisilta

HTML ja CSS eivät ole ohjelmointikieliä samalla tavalla kuin esimerkiksi Python tai C++, eikä niissä ole ehtolauseita tai silmukoita. Siksi ne voivat tuntua yksinkertaisilta, jopa tylsiltä. Ne ovat kuitenkin koko web-kehityksen **perusta**. Kaikki, mitä selaimessa näet, on rakennettu niiden päälle:

- **Verkkosivut ja verkkokaupat**: jokainen sivu on lopulta HTML:ää ja CSS:ää, vaikka se olisi tuotettu monimutkaisella ohjelmalla
- **Sisällönhallintajärjestelmät, kuten WordPress**: teemat ovat HTML:ää, CSS:ää ja PHP:ta
- **Web-sovellukset**: selaimessa toimivat ohjelmat, kuten tekstinkäsittely tai kuvankäsittely, rakentuvat HTML:n ja CSS:n päälle JavaScriptin kanssa
- **Työpöytäohjelmat**: [Electron](https://www.electronjs.org/) mahdollistaa HTML:llä, CSS:llä ja JavaScriptillä tehtävät työpöytäohjelmat. Esimerkiksi Visual Studio Code, jota käytät tällä kurssilla, sekä Discord ja Slack on tehty Electronilla.
- **Mobiilisovellukset**: osa sovelluksista on tehty web-tekniikoilla ja paketoitu puhelimen sovellukseksi
- **Sähköpostit ja uutiskirjeet**: ulkoasu rakennetaan HTML:llä

Se, että perusasiat ovat yksinkertaisia, on vahvuus: ne ovat nopeasti opittavissa ja niitä käytetään joka puolella. CSS on yllättävän tehokas, ja monta riviä JavaScriptiä voi korvata muutamalla rivillä CSS:ää.

### Jos haluat tehdä pelejä

Moni haluaa ohjelmoida pelejä, ja silloin voi olla vaikeaa nähdä, miksi pitäisi opetella tällaista. Seuraavat syyt ovat hyviä:

- **JavaScriptillä ja selaimella voi tehdä oikeita pelejä.** Selainpelit käyttävät HTML:n `canvas`-elementtiä ja JavaScriptiä. Tarjolla on myös valmiita pelikirjastoja, kuten [Phaser](https://phaser.io/). MDN:n sivuilta löytyy oma [pelikehityksen oppimateriaali](https://developer.mozilla.org/en-US/docs/Games), jossa tehdään esimerkiksi tiilenmurtopeli pelkällä JavaScriptillä.
- **Perusteet ovat samat kaikessa ohjelmoinnissa.** Muuttujat, ehdot, silmukat, funktiot, tapahtumat ja oliot, jotka näit JavaScript-ohjeessa, toimivat lähes samoin Unityssä (C#), Godotissa (GDScript), Unreal Enginessä (C++) ja Arduinossa.
- **Pelien käyttöliittymät tarvitsevat samaa osaamista.** Valikot, pistetaulut, asetusruudut, inventaario ja pelin verkkosivu vaativat selkeyttä, asettelua, värejä ja saavutettavuutta, joita harjoittelet tässä. Joissakin peleissä käyttöliittymä tehdään web-tekniikoilla (esim: [Coherent Labs](https://coherent-labs.com/)).
- **Pelinkehittäjä lukee ja muokkaa koodia koko ajan.** Pelimoottoreiden esimerkit, lisäosat ja pelimodit ovat valmista koodia, jota pitää ymmärtää ennen kuin sitä voi muuttaa.
- **Pelin ympärillä on paljon muuta.** Pelaajayhteisön sivusto, kehityspäiväkirja, portfolio ja tiedotteet tarvitsevat verkkosivut.
- **Kehittäjän perustaidot ovat samat.** Tiedostojen järjestely, virheiden etsintä, dokumentaation lukeminen, versionhallinta (Git) ja tietokannat tulevat vastaan pelinkehityksessäkin.

Jokainen ohjelmoija on joskus tehnyt ensimmäisen sivunsa ja tuskaillut samojen asioiden kanssa. **Jatka, kokeile ja kysy.** Perusteet kantavat pitkälle, vaikka suunta vaihtuisi.
