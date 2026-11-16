# HTML:n perusrakenne

Tämä sivu kokoaa yhteen HTML:n tärkeimmät osat. Tarkoitus ei ole opetella kaikkea ulkoa, vaan tuntea perusrakenne ja yleisimmät elementit. Tarkemmat tiedot löytyvät aina dokumentaatiosta: [MDN Web Docs: HTML](https://developer.mozilla.org/en-US/docs/Web/HTML).
 
## 1. Mikä HTML on?
 
HTML (HyperText Markup Language) on **merkintäkieli**, joka kertoo selaimelle, mitä sivun sisältö on: otsikko, kappale, kuva, linkki jne. HTML ei ole ohjelmointikieli. Se ei laske eikä tee päätöksiä, vaan jäsentää sisällön.
 
Elementti koostuu yleensä **aloitus- ja lopetustagista** sekä niiden välissä olevasta sisällöstä:
 
```html
<p>Tämä on kappale.</p>
```
 
- `<p>` on aloitustagi
- `</p>` on lopetustagi (kauttaviiva alussa)
- Tagien välissä oleva teksti on sisältö
Jotkin elementit eivät tarvitse lopetustagia, koska niillä ei ole sisältöä, esimerkiksi `<img>`, `<br>` ja `<meta>`.
 
**Attribuutit** antavat elementille lisätietoa. Ne kirjoitetaan aloitustagiin muodossa `nimi="arvo"`:
 
```html
<a href="https://example.com">Linkki</a>
```
 
Tässä `href` on attribuutin nimi ja `"https://example.com"` sen arvo.

## 2. Sivun perusrunko
 
Jokainen HTML-sivu alkaa samasta rungosta. Tätä voi käyttää pohjana joka kerta. Etusivu tulee nimetä `index.html` ja muut sivut kannattaa nimetä loogisesti esim. `about.html` jne. Aluksi kannattaa toteuttaa sivuston runko ja sisältö, minkä jälkeen muotoilujen teko on selkeämpi toteuttaa.
 
```html
<!DOCTYPE html>
<html lang="fi">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Sivun otsikko</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
 
  <h1>Pääotsikko</h1>
  <p>Sivun sisältö tulee tänne.</p>
 
</body>
</html>
```
 
| Rivi | Selitys |
|---|---|
| `<!DOCTYPE html>` | Kertoo selaimelle, että tämä on moderni HTML5-sivu. Aina ensimmäisenä. |
| `<html lang="fi">` | Koko sivun juurielementti. `lang="fi"` kertoo sivun kielen (tärkeä ruudunlukijoille ja selaimen käännöstyökaluille). |
| `<head>` | Sivun **tiedot**, joita ei näytetä sivulla itsellään. |
| `<meta charset="UTF-8">` | Merkistö. Ilman tätä ä, ö ja å voivat näkyä rikkinäisinä. |
| `<meta name="viewport" ...>` | Saa sivun skaalautumaan oikein puhelimella. |
| `<title>` | Selaimen välilehden otsikko. Ei näy sivun sisällä. |
| `<link rel="stylesheet" ...>` | Liittää sivuun CSS-tiedoston. |
| `<body>` | Kaikki, mikä näkyy sivulla. |
 
**Muista:** `head` = tiedot selaimelle, `body` = sisältö käyttäjälle.

### Miksi `<!DOCTYPE html>` tarvitaan?

```html
<!DOCTYPE html>
```

Rivi on aina HTML-tiedoston **ensimmäinen rivi**. Se ei ole HTML-elementti eikä sillä ole lopetustagia, vaan **ilmoitus selaimelle** siitä, miten sivu pitää tulkita.

#### Taustaa: kaksi tulkintatilaa

Verkkosivuja on tehty jo 1990-luvulta lähtien, ja silloin eri selaimet tulkitsivat HTML:ää ja CSS:ää eri tavoin. Kun standardit selkiytyivät, selaimien kehittäjät eivät voineet vain muuttaa toimintaa, koska miljoonat vanhat sivut olisivat hajonneet. Ratkaisuksi syntyi kaksi tilaa:

| Tila | Milloin käytetään | Miten selain toimii |
|---|---|---|
| **Standards mode** (standarditila) | Sivulla on `<!DOCTYPE html>` | Selain noudattaa nykyisiä HTML- ja CSS-standardeja |
| **Quirks mode** (oikkutila) | Doctype puuttuu tai on virheellinen | Selain jäljittelee vanhojen selainten oikkuja ja virheitä |

Doctype on se merkki, jonka perusteella selain valitsee tilan.

#### Mitä tapahtuu, jos rivi puuttuu?

Selain siirtyy quirks-tilaan ja sivu voi käyttäytyä odottamattomasti, esimerkiksi:

- elementtien mitat ja marginaalit lasketaan eri tavalla
- taulukoiden sisällä teksti ei välttämättä peri fonttia ja kokoa ympäröivältä sivulta
- kuvien alle voi ilmestyä tai kadota tyhjää tilaa
- prosenttimääräiset korkeudet toimivat eri tavalla

Tarkat erot vaihtelevat selaimen mukaan, ja siinä on juuri ongelma: sama koodi näyttää eri selaimissa erilaiselta. CSS-oppaiden esimerkit on tehty standarditilaa varten, joten ne eivät välttämättä toimi odotetusti quirks-tilassa.

#### Miksi nykyään riittää näin lyhyt rivi?

Ennen doctype oli pitkä ja siinä mainittiin HTML:n versio sekä viittaus määrittelytiedostoon, esimerkiksi:

```html
<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01//EN"
  "http://www.w3.org/TR/html4/strict.dtd">
```

Näitä oli monta eri versiota, ja ne oli lähes mahdoton muistaa ulkoa. HTML5:n myötä rivi lyhennettiin muotoon `<!DOCTYPE html>`, jonka ainoa tehtävä on **kytkeä standarditila päälle**. Se ei enää kerro tarkkaa versiota, koska HTML:ää kehitetään jatkuvasti ("living standard"). Siksi ilmaus "HTML5-tiedosto" on käytännössä sama kuin "moderni HTML-tiedosto".

#### Muista

- Kirjoita `<!DOCTYPE html>` **aina** sivun ensimmäiselle riville. Edellä ei saa olla mitään, ei edes tyhjää riviä tai kommenttia.
- Isoilla ja pienillä kirjaimilla ei ole väliä (`<!doctype html>` toimii myös), mutta yleinen tapa on kirjoittaa `DOCTYPE` isoilla.
- Jos sivu näyttää oudolta eikä syy selviä, tarkista ensin, että doctype on paikallaan. Se on yksi yleisimmistä unohtuvista virheistä.
- [W3C-validaattori](https://validator.w3.org/) huomauttaa puuttuvasta doctypesta.

## 3. Otsikot ja tekstit
 
### Otsikot `h1`–`h6`
 
```html
<h1>Pääotsikko</h1>
<h2>Alaotsikko</h2>
<h3>Alaotsikon alaotsikko</h3>
```
 
- `h1` on tärkein, `h6` vähiten tärkeä.
- Sivulla on yleensä **vain yksi `h1`**.
- Älä valitse otsikon tasoa sen mukaan, kuinka suurelta se näyttää. Koon voi muuttaa CSS:llä. Valitse taso rakenteen mukaan, ja älä hyppää tasoja yli (`h2` → `h4`).
### Kappale `p`
 
```html
<p>Tämä on kappale tekstiä.</p>
<p>Tämä on toinen kappale.</p>
```
 
### Painotukset
 
```html
<p>Tämä on <strong>tärkeä</strong> sana ja tämä on <em>painotettu</em> sana.</p>
```
 
- `<strong>` = tärkeä (näkyy oletuksena lihavoituna)
- `<em>` = painotus (näkyy oletuksena kursiivina)
### Rivinvaihto ja vaakaviiva
 
```html
<p>Ensimmäinen rivi<br>Toinen rivi</p>
<hr>
```
 
Käytä `<br>`-rivinvaihtoa vain silloin, kun rivinvaihto kuuluu sisältöön (esim. osoite). Välien tekemiseen käytetään CSS:ää.

## 4. Linkit `a`
 
```html
<a href="https://developer.mozilla.org">MDN</a>
```
 
- `href` kertoo, minne linkki vie.
- Tagien välissä oleva teksti on se, mitä käyttäjä näkee ja klikkaa.
### Linkkityypit
 
```html
<!-- Toiselle verkkosivulle (koko osoite) -->
<a href="https://www.example.com">Ulkoinen linkki</a>
 
<!-- Saman projektin toiselle sivulle (suhteellinen polku) -->
<a href="yhteystiedot.html">Yhteystiedot</a>
 
<!-- Alikansiossa olevalle sivulle -->
<a href="sivut/tietoa.html">Tietoa meistä</a>
 
<!-- Kansiota ylöspäin -->
<a href="../index.html">Etusivu</a>
 
<!-- Saman sivun kohtaan (kohteella on id) -->
<a href="#yhteystiedot">Hyppää yhteystietoihin</a>
 
<!-- Sähköposti -->
<a href="mailto:nimi@example.com">Lähetä sähköpostia</a>
 
<!-- Avautuu uuteen välilehteen -->
<a href="https://www.example.com" target="_blank">Uusi välilehti</a>
```
 
**Vinkkejä:**
- Kirjoita linkkiteksti niin, että se kertoo, minne linkki vie. Vältä tekstiä "klikkaa tästä".
- `target="_blank"` kannattaa lisätä vain, kun on hyvä syy. Käyttäjä voi itse valita, avaako linkin uuteen välilehteen.

## 5. Kuvat `img`
 
```html
<img src="kuvat/kissa.jpg" alt="Harmaa kissa istuu ikkunalaudalla" width="600" height="400">
```
 
| Attribuutti | Selitys |
|---|---|
| `src` | Kuvatiedoston polku tai osoite. |
| `alt` | **Vaihtoehtoinen teksti.** Kuvaa, mitä kuvassa on. Ruudunlukija lukee sen ääneen, ja se näkyy, jos kuva ei lataudu. **Pakollinen.** |
| `width`, `height` | Kuvan koko pikseleinä. Auttaa selainta varaamaan tilan ennen latautumista. Suositeltavaa käyttää. |
 
**Hyvä alt-teksti:**
- Kuvaa kuvan sisällön tai tarkoituksen lyhyesti.
- Ei aloiteta sanoilla "kuva ...", koska ruudunlukija kertoo jo itse, että kyseessä on kuva.
- Jos kuva on pelkkä koriste, jätä alt tyhjäksi: `alt=""`.
**Huomioi tiedostonimet:** käytä pieniä kirjaimia, älä käytä välilyöntejä tai skandinaavisia kirjaimia (`kissa-ikkunalla.jpg`, ei `Kissa ikkunalla ä.jpg`). Palvelimilla isot ja pienet kirjaimet ovat eri asioita. Tämä kannattaa huomioida ihan kaikessa mitä tulee tiedostoihin myös verkkosivustojen ulkopuolella.
 
**Kuva linkkinä:**
 
```html
<a href="https://example.com">
  <img src="logo.png" alt="Yrityksen logo, siirry etusivulle">
</a>
```
 
### Kuva kuvatekstillä: `figure`
 
```html
<figure>
  <img src="kuvat/vuori.jpg" alt="Lumihuippuinen vuori auringonlaskussa">
  <figcaption>Vuori auringonlaskun aikaan.</figcaption>
</figure>
```

## 6. Listat
 
### Järjestämätön lista (pisteet) `ul`
 
```html
<ul>
  <li>Omena</li>
  <li>Banaani</li>
  <li>Päärynä</li>
</ul>
```
 
### Järjestetty lista (numerot) `ol`
 
```html
<ol>
  <li>Avaa editori</li>
  <li>Kirjoita koodi</li>
  <li>Tallenna tiedosto</li>
</ol>
```
 
- `li` (list item) on yksi listan kohta. Sen tulee olla aina `ul`- tai `ol`-elementin sisällä.
- Valikot tehdään yleensä listoina: `ul` + `li` + `a`.

## 7. Sivun rakenne: semanttiset elementit
 
**Semanttinen** tarkoittaa, että elementin nimi kertoo, mitä se on. Niillä sivu jäsennellään loogisiin osiin. Se auttaa ruudunlukijoita, hakukoneita ja sinua itseäsi.
 
```html
<body>
 
  <header>
    <h1>Sivuston nimi</h1>
    <nav>
      <ul>
        <li><a href="index.html">Etusivu</a></li>
        <li><a href="tietoa.html">Tietoa</a></li>
        <li><a href="yhteys.html">Yhteystiedot</a></li>
      </ul>
    </nav>
  </header>
 
  <main>
    <article>
      <h2>Artikkelin otsikko</h2>
      <p>Artikkelin teksti.</p>
    </article>
 
    <section>
      <h2>Osion otsikko</h2>
      <p>Osion sisältö.</p>
    </section>
 
    <aside>
      <p>Sivupalkki tai lisätietoa.</p>
    </aside>
  </main>
 
  <footer>
    <p>&copy; 2026 Sivuston nimi</p>
  </footer>
 
</body>
```
 
| Elementti | Käyttötarkoitus |
|---|---|
| `<header>` | Sivun (tai osion) yläosa: logo, otsikko, valikko. |
| `<nav>` | Navigaatio eli linkkivalikko. |
| `<main>` | Sivun pääsisältö. **Vain yksi per sivu.** |
| `<article>` | Itsenäinen kokonaisuus, joka toimisi sellaisenaan (blogikirjoitus, uutinen). |
| `<section>` | Sisällön looginen osio, jolla yleensä on oma otsikko. |
| `<aside>` | Sivusisältö, esim. sivupalkki tai asiaan liittyvä lisätieto. |
| `<footer>` | Sivun (tai osion) alaosa: tekijänoikeus, yhteystiedot. |

## 8. `div` ja `span`: yleiskäyttöiset laatikot
 
Kun mikään semanttinen elementti ei sovi, käytetään näitä. Ne eivät kerro mitään sisällöstä, joten **käytä ensin semanttisia elementtejä** ja vasta sitten näitä.
 
```html
<!-- div = lohko (vie koko rivin) -->
<div class="kortti">
  <h2>Kortin otsikko</h2>
  <p>Kortin teksti.</p>
</div>
 
<!-- span = rivinsisäinen (vie vain tarvitsemansa tilan) -->
<p>Hinta on <span class="hinta">19,90 €</span>.</p>
```
 
## 9. `class` ja `id`: elementtien nimeäminen CSS:ää varten
 
```html
<p class="huomio">Tämä on huomioteksti.</p>
<p class="huomio">Tälläkin on sama luokka.</p>
 
<div id="sivupalkki">Tämä on ainutlaatuinen.</div>
```
 
- **`class`**: voi olla monella elementillä, ja elementillä voi olla useita luokkia (`class="kortti tumma"`).
- **`id`**: pitää olla **yksilöllinen**, eli sama id vain kerran sivulla. Käytetään myös hyppylinkkien kohteina.
- CSS:ssä luokkaan viitataan pisteellä (`.huomio`) ja id:hen risuaidalla (`#sivupalkki`).
- Nimet kirjoitetaan pienillä kirjaimilla ja sanat yhdistetään viivalla (`iso-otsikko`). Vältä ä, ö ja välilyöntejä.

## 10. Taulukot
 
Taulukkoa käytetään **datan** esittämiseen, ei sivun ulkoasun rakentamiseen. Ei välttämättä tarvita kovin usein, mutta on hyvä tietää miten taulukoita voi rakentaa.
 
```html
<table>
  <thead>
    <tr>
      <th>Nimi</th>
      <th>Ikä</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Aino</td>
      <td>17</td>
    </tr>
    <tr>
      <td>Eero</td>
      <td>18</td>
    </tr>
  </tbody>
</table>
```
 
- `tr` = rivi (table row)
- `th` = otsikkosolu (table header)
- `td` = tavallinen solu (table data)

## 11. Lomakkeet (perusteet)
 
```html
<form action="#" method="post">
  <label for="nimi">Nimi</label>
  <input type="text" id="nimi" name="nimi" required>
 
  <label for="sahkoposti">Sähköposti</label>
  <input type="email" id="sahkoposti" name="sahkoposti" required>
 
  <label for="viesti">Viesti</label>
  <textarea id="viesti" name="viesti" rows="4"></textarea>
 
  <button type="submit">Lähetä</button>
</form>
```
 
- **`label`** kertoo, mitä kenttään kirjoitetaan. Sen `for`-arvo on sama kuin kentän `id`. Näin labelia klikkaamalla kenttä aktivoituu ja ruudunlukija osaa kertoa kentän tarkoituksen.
- **`input`** on tavallinen syöttökenttä. Tyyppi valitaan `type`-attribuutilla: `text`, `email`, `password`, `number`, `checkbox`, `radio`, `date` jne.
- **`textarea`** on monirivinen tekstikenttä.
- **`button`** on painike. `type="submit"` lähettää lomakkeen.
- `required` tekee kentästä pakollisen.
- Lomakkeen tietojen käsittely vaatii palvelinpuolen koodia (esim. PHP). Pelkkä HTML ei vielä tallenna tai lähetä tietoja mihinkään.
## 12. Muita hyödyllisiä asioita
 
### Kommentit
 
```html
<!-- Tämä on kommentti. Selain ei näytä sitä sivulla. -->
```
 
Käytä kommentteja muistiinpanoina itsellesi ja muille koodin lukijoille.
 
### Erikoismerkit
 
| Kirjoita | Tulos | Selitys |
|---|---|---|
| `&lt;` | < | pienempi kuin |
| `&gt;` | > | suurempi kuin |
| `&amp;` | & | et-merkki |
| `&copy;` | © | tekijänoikeusmerkki |
| `&nbsp;` | (väli) | rikkoutumaton välilyönti |
 
Jos haluat näyttää HTML-koodia sivulla tekstinä, korvaa `<` ja `>` merkeillä `&lt;` ja `&gt;`.
 
### Koodi sivulla
 
```html
<p>Käytä <code>&lt;p&gt;</code>-elementtiä kappaleisiin.</p>
 
<pre><code>function tervehdi() {
  console.log("Hei!");
}</code></pre>
```
 
### JavaScript-tiedoston liittäminen
 
```html
<script src="script.js"></script>
```
 
Yleensä sijoitetaan juuri ennen `</body>`-tagia. Vaihtoehtoisesti `<head>`-osioon attribuutilla `defer`: `<script src="script.js" defer></script>`. Jossa **defer** tarkoittaa sitä, että skripti ladataan samaan aikaan muun sisällön kanssa, mutta suoritetaan vasta kun sivu on täysin ladannut. Tämä on tärkeä ymmärtää jos haluaa opetella ohjelmointia JavaScriptilla.
 
### Video ja ääni
 
```html
<video src="video.mp4" controls width="640"></video>
<audio src="aani.mp3" controls></audio>
```
 
`controls` näyttää toistopainikkeet.

## 13. Hyvät käytännöt lyhyesti
 
1. **Sisennä koodi** (2 tai 4 välilyöntiä), jotta rakenne näkyy. Visual Studio Code tekee tätä automaattisesti.
2. **Sulje kaikki tagit** ja huolehdi, että elementit ovat oikeassa järjestyksessä: `<p><strong>teksti</strong></p>`, ei `<p><strong>teksti</p></strong>`.
3. **Kirjoita tagit ja attribuutit pienillä kirjaimilla.**
4. **Laita attribuuttien arvot lainausmerkkeihin.**
5. **Käytä semanttisia elementtejä** ennen `div`-elementtiä.
6. **Kirjoita aina `alt`-teksti kuviin** ja `lang` html-elementtiin.
7. **HTML kertoo rakenteen, CSS ulkoasun.** Älä käytä HTML:ää värien, kokojen tai välien säätämiseen.
8. **Testaa koodisi** validaattorilla: [validator.w3.org](https://validator.w3.org/). Se kertoo virheet selkeästi.

## 14. Pikataulukko
 
| Tarkoitus | Elementti | Esimerkki |
|---|---|---|
| Pääotsikko | `h1` | `<h1>Otsikko</h1>` |
| Alaotsikot | `h2`–`h6` | `<h2>Alaotsikko</h2>` |
| Kappale | `p` | `<p>Teksti</p>` |
| Linkki | `a` | `<a href="sivu.html">Teksti</a>` |
| Kuva | `img` | `<img src="kuva.jpg" alt="Kuvaus">` |
| Lista (pisteet) | `ul` + `li` | `<ul><li>Kohta</li></ul>` |
| Lista (numerot) | `ol` + `li` | `<ol><li>Kohta</li></ol>` |
| Tärkeä teksti | `strong` | `<strong>Tärkeää</strong>` |
| Painotus | `em` | `<em>Painotus</em>` |
| Valikko | `nav` | `<nav>...</nav>` |
| Pääsisältö | `main` | `<main>...</main>` |
| Osio | `section` | `<section>...</section>` |
| Ylä- ja alaosa | `header`, `footer` | `<header>...</header>` ja `<footer>...</footer>` |
| Yleinen laatikko | `div` | `<div class="nimi">...</div>` |
| Taulukko | `table` | `<table>...</table>` |
| Lomake | `form` | `<form>...</form>` |
| Painike | `button` | `<button>Lähetä</button>` |
 
## 15. Lisätietoa
 
- [MDN: HTML-elementit](https://developer.mozilla.org/en-US/docs/Web/HTML/Element): kaikki elementit esimerkkeineen
- [MDN: HTML-oppimateriaali](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content): rakenne askel askeleelta
- [W3Schools: HTML](https://www.w3schools.com/html/): yksinkertaisia esimerkkejä, joita voi kokeilla heti
- [W3C Validator](https://validator.w3.org/): tarkistaa HTML-koodin virheet