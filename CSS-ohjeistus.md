# CSS:n perusteet
 
Tämä sivu kokoaa yhteen CSS:n tärkeimmät perusasiat. Tarkoitus ei ole opetella kaikkea ulkoa, vaan ymmärtää perusajatus ja tietää, mistä asioita voi katsoa. Tarkemmat tiedot löytyvät dokumentaatiosta: [MDN Web Docs: CSS](https://developer.mozilla.org/en-US/docs/Web/CSS).
 
## 1. Mikä CSS on?
 
CSS (Cascading Style Sheets) kertoo selaimelle, **miltä HTML:llä tehty sisältö näyttää**: värit, fontit, koot, välit ja asettelu. HTML kertoo rakenteen, CSS ulkoasun.
 
Kaikki CSS-säännöt noudattavat samaa muotoa:
 
```css
valitsin {
  ominaisuus: arvo;
  toinen-ominaisuus: arvo;
}
```
 
Esimerkki:
 
```css
p {
  color: darkblue;
  font-size: 1.125rem;
}
```
 
- `p` on **valitsin**: mihin elementteihin sääntö vaikuttaa
- `color` ja `font-size` ovat **ominaisuuksia**
- `darkblue` ja `1.125rem` ovat **arvoja**
- Jokainen rivi päättyy puolipisteeseen `;`
## 2. CSS:n liittäminen sivuun
 
Yleisin ja suositeltava tapa on erillinen tiedosto, joka linkitetään HTML:n `head`-osioon:
 
```html
<link rel="stylesheet" href="style.css">
```
 
Muut tavat ovat olemassa (`<style>`-elementti ja `style`-attribuutti), mutta ne tekevät koodista sekavaa. Pidä tyylit omassa tiedostossaan.
 
**Kommentit** kirjoitetaan näin:
 
```css
/* Tämä on kommentti */
```

## 3. Valitsimet
 
```css
/* Elementti: kaikki p-elementit */
p { color: black; }
 
/* Luokka: kaikki elementit, joilla class="kortti" */
.kortti { background-color: white; }
 
/* Id: elementti, jolla id="paavalikko" (vain yksi per sivu) */
#paavalikko { display: flex; }
 
/* Useampi valitsin kerralla (pilkulla erotettuna) */
h1, h2, h3 { font-family: Georgia, serif; }
 
/* Jälkeläinen: kaikki a-elementit nav-elementin sisällä */
nav a { text-decoration: none; }
 
/* Tila: kun hiiri on elementin päällä tai se on tarkennettu näppäimistöllä */
a:hover { color: crimson; }
a:focus-visible { outline: 3px solid orange; }
```
 
**Muista:**
- Luokka (`.`) on käytetyin ja joustavin. Suosi luokkia.
- `id`-valitsinta (`#`) kannattaa käyttää vain harvoin, koska sen vaikutusta on vaikea ohittaa myöhemmin.
- Jos kaksi sääntöä on ristiriidassa, **tarkempi valitsin voittaa**, ja saman tarkkuuden sääntöjen kesken **myöhemmin kirjoitettu voittaa**.

## 4. Selaimen oletusmuotoilut
 
Vaikka et olisi kirjoittanut yhtään CSS-riviä, HTML-sivu ei näytä tyhjältä. Otsikot ovat isoja ja lihavoituja, linkit sinisiä ja alleviivattuja, ja kappaleiden välissä on tilaa. Tämä johtuu siitä, että **jokaisessa selaimessa on valmiiksi sisäänrakennettu oletustyylitiedosto** (user agent stylesheet). Selain lisää sen sivullesi automaattisesti, vaikka et näe sitä missään omissa tiedostoissasi.
 
Omat CSS-sääntösi **ylikirjoittavat** nämä oletukset. Jos et kirjoita mitään, oletus on voimassa.
 
**Näin näet oletukset:** avaa selaimen kehittäjätyökalut (F12), valitse elementti ja katso Styles-paneelia. Oletusmuotoilut näkyvät kohdassa, jossa lukee `user agent stylesheet`. Siellä voi myös nähdä, mitkä omat säännöt ovat ylikirjoittaneet oletuksen.
 
### Esimerkki: `div` on oletuksena aina `display: block`
 
Selaimen oletustyylit sisältävät esimerkiksi tällaisia sääntöjä:
 
```css
div {
  display: block;
}
 
span {
  display: inline;
}
```
 
Siksi `div` vie aina koko rivin ja `span` pysyy tekstin seassa. Jos haluat muuttaa tätä, kirjoita oma sääntö:
 
```css
div {
  display: flex;   /* ylikirjoittaa oletuksen block */
}
```
 
### Yleisimmät oletukset
 
**Näkyvyys ja `display`**
 
| Elementit | Oletus | Selitys |
|---|---|---|
| `div`, `p`, `h1`–`h6`, `ul`, `ol`, `header`, `main`, `section`, `footer`, `form` | `display: block` | Vie koko rivin, alkaa uudelta riviltä |
| `span`, `a`, `strong`, `em`, `img`, `code` | `display: inline` | Jatkuu tekstin seassa. Leveyttä ja korkeutta ei voi asettaa tavallisille inline-elementeille (kuvat ovat poikkeus). |
| `button`, `input`, `select` | `display: inline-block` | Tekstin seassa, mutta koon voi asettaa |
| `li` | `display: list-item` | Lisää listamerkin (piste tai numero) |
| `table` | `display: table` | Taulukon oma asettelu |
| `head`, `title`, `script`, `style`, `meta` | `display: none` | Ei näy sivulla lainkaan |
 
**Marginaalit ja täytteet**
 
| Elementti | Oletus |
|---|---|
| `body` | `margin: 8px`. Siksi sivun ja ikkunan reunan väliin jää rako, vaikka et olisi asettanut mitään. |
| `p` | Ylä- ja alamarginaali `1em` |
| `h1` | Ylä- ja alamarginaali noin `0.67em` |
| `ul`, `ol` | Ylä- ja alamarginaali `1em` ja vasen täyte (`padding-left`) noin `40px` |
| `hr` | Marginaalit ylä- ja alapuolella, ohut reuna |
| `figure` | Marginaali ylä- ja alapuolella (`1em`) ja sivuilla (`40px`) |
 
**Tekstit**
 
| Elementti | Oletus |
|---|---|
| Koko sivu | `font-size: 16px` (selaimen asetuksista riippuen), `line-height: normal` (noin 1.2) |
| `h1`–`h6` | Lihavoitu. Koot: `h1` noin `2em`, `h2` `1.5em`, `h3` `1.17em` |
| `strong` | `font-weight: bold` |
| `em` | `font-style: italic` |
| `a` | Sininen, alleviivattu. Jo käyty linkki violetti. |
| `ul` | `list-style-type: disc` (täytetty piste) |
| `ol` | `list-style-type: decimal` (numerot) |
| `code`, `pre` | Tasalevyinen fontti (`monospace`) |
| `th` | Lihavoitu ja keskitetty |
 
**Lomakkeet ja kuvat**
 
| Elementti | Oletus |
|---|---|
| `button`, `input`, `textarea`, `select` | **Eivät peri sivun fonttia**. Niillä on oma pieni järjestelmäfontti. |
| `textarea` | Tasalevyinen fontti ja käyttäjä voi venyttää sitä |
| `img` | `display: inline`. Kuvan alle voi jäädä pieni tyhjä rako, koska kuva istuu tekstin peruslinjalla. |
| `table` | Soluilla ei ole reunoja, solujen välissä pieni väli (`border-spacing`) |
 
**Yleiset oletukset kaikille elementeille**
 
| Ominaisuus | Oletusarvo |
|---|---|
| `box-sizing` | `content-box` (siksi tarvitaan `border-box`-asetus, ks. kappale 6) |
| `position` | `static` |
| `background-color` | `transparent` |
| `color` | Perii vanhemmalta, juurella musta |
| `margin`, `padding` | Useimmilla elementeillä `0`, paitsi yllä mainituilla |
 
### Yleisimmät yllätykset ja korjaukset
 
```css
/* Kuvan alla oleva rako häviää, kun kuva on block */
img {
  display: block;
  max-width: 100%;
}
 
/* Lomakekentät ja napit käyttävät samaa fonttia kuin muu sivu */
button, input, textarea, select {
  font: inherit;
}
 
/* Sivun ulkoreunan 8 px:n marginaali pois */
body {
  margin: 0;
}
 
/* Listan pisteet ja vasen täyte pois, esim. valikkoa varten */
nav ul {
  list-style: none;
  margin: 0;
  padding: 0;
}
 
/* Linkin alleviivaus pois (muista erottaa linkki jotenkin muuten!) */
a {
  text-decoration: none;
}
```
 
### Mitä tästä kannattaa muistaa
 
- Jos jokin elementti käyttäytyy yllättävästi (rako, marginaali tai koko ei täsmää), **katso ensin selaimen oletusarvot** kehittäjätyökalulla, ennen kuin arvaat vikaa omasta koodista.
- Oletukset ovat hieman erilaisia eri selaimissa. Siksi osa kehittäjistä aloittaa projektin **reset**- tai **normalize**-tyylitiedostolla, joka tasoittaa erot. Pienellä projektilla riittää, että asettaa itse tarvittavat perusarvot (ks. aloituspohja kappaleessa 13).
- Älä nollaa kaikkea ilman syytä (`* { margin: 0; padding: 0; }`). Tällöin otsikoista ja kappaleista katoaa hyödyllinen väli, ja se pitää rakentaa itse uudelleen.
- Oletustyylit on tehty hyvästä syystä. Esimerkiksi linkin alleviivaus ja sininen väri auttavat käyttäjää tunnistamaan linkin, ja HTML näyttää luettavalta myös ilman CSS:ää.

### Selainkohtaiset etuliitteet (vendor prefixes)

CSS-koodissa voi joskus vastaan tulla ominaisuuksia, joiden edessä on outo etuliite:

```css
.laatikko {
  -webkit-user-select: none;
  -moz-appearance: textfield;
}
```

Etuliite kertoo, että ominaisuus on tarkoitettu tietylle selainmoottorille.

#### Mistä etuliitteet tulevat?

Kun selaimen kehittäjät halusivat kokeilla uutta CSS-ominaisuutta ennen kuin sen määrittely oli valmis, ominaisuus lisättiin selaimeen **etuliitteellä**. Näin kokeellinen versio ei mennyt sekaisin lopullisen standardin kanssa, ja sivujen tekijät pääsivät testaamaan ominaisuutta. Kun ominaisuus vakiintui, selaimet alkoivat tukea sitä ilman etuliitettä.

| Etuliite | Selainmoottori | Selaimet |
|---|---|---|
| `-webkit-` | WebKit / Blink | Safari, Chrome, Edge, Opera |
| `-moz-` | Gecko | Firefox |
| `-ms-` | Vanha Trident | Vanha Internet Explorer ja vanha Edge |
| `-o-` | Vanha Presto | Vanha Opera (ei enää käytössä) |

Huomaa, että `-webkit-` toimii nykyisin myös Chromessa ja Edgessä, koska niiden moottori polveutuu WebKitistä.

#### Mikä on tilanne nykyään?

- Selaimet eivät enää julkaise uusia ominaisuuksia etuliitteillä. Nykyään kokeelliset ominaisuudet piilotetaan asetuksen (feature flag) taakse.
- Useimmat arkipäivän ominaisuudet (`flex`, `grid`, `transition`, `transform`, `border-radius`, `box-shadow`) toimivat **ilman etuliitteitä**. Niitä ei tarvitse kirjoittaa.
- Vanhoissa esimerkeissä ja opetusvideoissa etuliitteitä on usein paljon. Näin ei ole enää tarpeen:

```css
/* Vanha tapa: älä kopioi */
.laatikko {
  -webkit-transition: all 0.3s;
  -moz-transition: all 0.3s;
  -o-transition: all 0.3s;
  transition: all 0.3s;
}

/* Nykyään riittää */
.laatikko {
  transition: all 0.3s;
}
```

#### Missä etuliitteitä vielä näkee?

Muutama ominaisuus tarvitsee edelleen etuliitteen tai on kokonaan selainkohtainen:

| Ominaisuus | Käyttö |
|---|---|
| `-webkit-line-clamp` | Rajaa tekstin tiettyyn rivimäärään ja lisää loppuun kolme pistettä. Toimii kaikissa nykyselaimissa, mutta vaatii etuliitteen ja muutaman muun `-webkit-`ominaisuuden rinnalleen. |
| `-webkit-user-select` | Estää tekstin valinnan. Safari on tarvinnut etuliitteen, joten kirjoita se tavallisen `user-select`-ominaisuuden rinnalle. |
| `::-webkit-scrollbar` | Vierityspalkin muotoilu Chromessa, Edgessä ja Safarissa. Ei ole virallinen standardi. Standardin mukaiset vastineet ovat `scrollbar-width` ja `scrollbar-color`. |
| `::-webkit-inner-spin-button` ja `-moz-appearance: textfield` | Numerokentän nuolipainikkeiden piilotus eri selaimissa |
| `-webkit-tap-highlight-color` | Kosketuksen korostusväri mobiiliselaimissa |

Jos etuliitettä tarvitaan, kirjoita **etuliitteellinen versio ensin ja tavallinen versio viimeiseksi**. Näin selain käyttää standardiversiota, kun se tukee sitä:

```css
.nimi {
  -webkit-user-select: none;
  user-select: none;
}
```

#### Miten tiedän, tarvitaanko etuliitettä?

1. **Katso tukitaulukko.** [MDN](https://developer.mozilla.org/en-US/docs/Web/CSS) sisältää jokaisen ominaisuuden sivun alalaidassa "Browser compatibility" -taulukon, joka kertoo, missä selaimessa ja versiossa ominaisuus toimii ja tarvitaanko etuliitettä. Sama tieto löytyy hakukoneesta nimeltä [Can I use](https://caniuse.com/).
2. **Testaa omassa selaimessa.** Kokeile sivua vähintään Chromessa, Firefoxissa ja Safarissa (tai Edgessä).
3. **Käytä työkalua.** Jos projektissa on käytössä rakennustyökalu, [Autoprefixer](https://github.com/postcss/autoprefixer) lisää tarvittavat etuliitteet automaattisesti sen mukaan, mitä selaimia halutaan tukea. Silloin etuliitteitä ei kirjoiteta käsin.

Jos haluat tarkistaa, tukeeko selain ominaisuutta, CSS:ssä voi käyttää `@supports`-sääntöä:

```css
@supports (display: grid) {
  .kortit {
    display: grid;
  }
}
```

#### Muista

- Älä kirjoita etuliitteitä oletuksena. Tarkista tuki ensin.
- Älä kopioi vanhaa CSS-koodia sokeasti. Jos koodissa on paljon `-webkit-`, `-moz-` ja `-ms-` -rivejä, suurin osa niistä on todennäköisesti turhia.
- Selaimet eroavat toisistaan myös oletusmuotoiluissa (ks. kappale "Selaimen oletusmuotoilut"). Siksi sivu kannattaa testata useammassa selaimessa, vaikka CSS olisi standardin mukaista.
- Käytä mieluummin standardin mukaista ominaisuutta kuin selainkohtaista, kun molemmat ovat tarjolla.

## 5. Värit, tekstit ja taustat
 
```css
body {
  font-family: system-ui, sans-serif;
  font-size: 1rem;
  line-height: 1.6;
  color: #222222;
  background-color: #f8f8f8;
}
```
 
| Ominaisuus | Mitä tekee |
|---|---|
| `color` | Tekstin väri |
| `background-color` | Taustaväri |
| `font-family` | Kirjasin. Luettele varavaihtoehtoja pilkulla, ja viimeiseksi yleinen tyyppi (`sans-serif`, `serif`, `monospace`). |
| `font-size` | Tekstin koko |
| `font-weight` | Lihavuus (`400` normaali, `700` lihavoitu) |
| `line-height` | Riviväli. Hyvä lukukokemus: `1.5`–`1.7` ilman yksikköä. |
| `text-align` | Tasaus: `left`, `center`, `right` |
| `text-decoration` | Alleviivaus (`none` poistaa) |
 
### Värien kirjoitustavat
 
```css
color: red;                  /* nimi */
color: #1a73e8;              /* heksakoodi */
color: rgb(26, 115, 232);    /* RGB */
color: hsl(217, 82%, 51%);   /* sävy, kylläisyys, vaaleus */
```
 
### Yksiköt
 
| Yksikkö | Selitys | Milloin käyttää |
|---|---|---|
| `rem` | Suhteessa sivun perusfonttikokoon (yleensä 16 px) | **Fontit, välit, marginaalit** |
| `em` | Suhteessa elementin omaan fonttikokoon | Satunnaisesti |
| `%` | Suhteessa vanhempaan elementtiin | Leveydet |
| `px` | Kiinteä pikseli | Ohuet reunat (`1px`), varjot |
| `vw`, `vh` | Prosentti näkymän leveydestä ja korkeudesta | Isot osiot, `clamp`-laskut |
| `ch` | Yhden merkin leveys | Tekstin enimmäisleveys (`max-width: 65ch`) |
 
**Nyrkkisääntö:** käytä fontteihin ja väleihin `rem`-yksikköä, niin sivu mukautuu käyttäjän omiin selainasetuksiin.
 
## 6. Laatikkomalli (box model)
 
Jokainen HTML-elementti on selaimen mielestä suorakulmainen laatikko. Laatikossa on neljä kerrosta sisältä ulos:
 
```
┌──────────── margin (ulkomarginaali) ────────────┐
│  ┌──────────── border (reuna) ───────────────┐  │
│  │  ┌──────── padding (sisämarginaali) ───┐  │  │
│  │  │          content (sisältö)          │  │  │
│  │  └─────────────────────────────────────┘  │  │
│  └───────────────────────────────────────────┘  │
└─────────────────────────────────────────────────┘
```
 
```css
.kortti {
  padding: 1rem;              /* tilaa sisällön ympärillä, laatikon sisällä */
  border: 2px solid #333;     /* reuna */
  margin: 1rem 0;             /* tilaa laatikon ulkopuolella: ylä/ala 1rem, sivut 0 */
}
```
 
**Lyhennysmerkintä:**
- `margin: 10px;` → kaikki sivut
- `margin: 10px 20px;` → ylä/ala ja vasen/oikea
- `margin: 10px 20px 30px 40px;` → ylä, oikea, ala, vasen (myötäpäivään)
### Tärkeä perusasetus jokaiseen projektiin
 
```css
*, *::before, *::after {
  box-sizing: border-box;
}
```
 
Ilman tätä `padding` ja `border` kasvattavat elementin leveyttä sen asetetun `width`-arvon päälle, mikä sotkee mitoituksen. Laita tämä aina tiedoston alkuun.

## 7. Sisällön keskittäminen
 
Keskittäminen aiheuttaa eniten päänvaivaa, koska tapa riippuu siitä, mitä keskitetään.
 
### a) Tekstin keskittäminen
 
```css
.otsikko {
  text-align: center;
}
```
 
### b) Sivun sisällön keskittäminen (säiliö)
 
Tämä on **yleisin tapa**: sisältö rajataan sopivan levyiseksi ja asetetaan keskelle.
 
```css
.sailio {
  max-width: 60rem;      /* enimmäisleveys */
  margin-inline: auto;   /* vasen ja oikea marginaali automaattisesti = keskelle */
  padding-inline: 1rem;  /* pieni tyhjä tila reunoille pienellä näytöllä */
}
```
 
```html
<div class="sailio">
  <h1>Otsikko</h1>
  <p>Sisältö tässä keskellä sivua.</p>
</div>
```
 
`margin: 0 auto;` toimii samoin. `margin-inline` on uudempi ja lyhyempi tapa.
 
### c) Flexbox: keskittäminen vaaka- ja pystysuunnassa
 
```css
.keskitys {
  display: flex;
  justify-content: center;  /* vaakasuunta */
  align-items: center;      /* pystysuunta */
  min-height: 100vh;        /* korkeus, jotta pystykeskitystä on mihin tehdä */
}
```
 
### d) Grid: lyhin tapa
 
```css
.keskitys {
  display: grid;
  place-items: center;   /* sekä vaaka että pysty */
}
```
 
### Mitä keskitystapaa käyttää?
 
| Tilanne | Ratkaisu |
|---|---|
| Teksti elementin sisällä | `text-align: center` |
| Koko sivun sisältö | `max-width` + `margin-inline: auto` |
| Elementti(t) laatikon keskelle molempiin suuntiin | `display: grid` + `place-items: center` |
 
## 8. Asettelu: Flexbox ja Grid
 
### Flexbox: asettelu yhteen suuntaan (rivi tai sarake)
 
```css
.valikko {
  display: flex;
  gap: 1rem;                       /* väli elementtien välillä */
  justify-content: space-between;  /* jakaa elementit pääsuunnassa */
  align-items: center;             /* tasaa elementit poikkisuunnassa */
  flex-wrap: wrap;                 /* rivi saa rivittyä, jos tila loppuu */
}
```
 
Hyvä: valikot, rivit, napit, kortin sisäinen asettelu.
 
### Grid: asettelu kahteen suuntaan (rivit ja sarakkeet)
 
```css
.kortit {
  display: grid;
  grid-template-columns: repeat(3, 1fr);  /* kolme yhtä leveää saraketta */
  gap: 1rem;
}
```
 
`1fr` tarkoittaa yhtä osaa vapaasta tilasta. Hyvä: korttigalleriat, koko sivun asettelu.
 
**Nyrkkisääntö:** pieni asia yhdessä suunnassa → Flexbox. Ruudukko → Grid.

## 9. Responsiivisuus
 
Responsiivinen sivu mukautuu eri kokoisiin näyttöihin: puhelin, tabletti, tietokone.
 
### Vaihe 1: viewport-meta HTML:ään (pakollinen)
 
```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```
 
Ilman tätä puhelin esittää sivun pienennettynä työpöytäversiona.
 
### Vaihe 2: joustavat koot kiinteiden sijaan
 
```css
img {
  max-width: 100%;   /* kuva ei koskaan ylitä säiliönsä leveyttä */
  height: auto;      /* säilyttää kuvasuhteen */
}
 
.sailio {
  width: 100%;
  max-width: 60rem;
}
```
 
Vältä kiinteitä leveyksiä, kuten `width: 800px`. Ne aiheuttavat vaakasuuntaista vieritystä pienillä näytöillä.
 
### Vaihe 3: asettelu joka rivittyy itsestään
 
Tämä on helpoin tapa toteuttaa responsiivinen korttiruudukko **ilman media queryja**:
 
```css
.kortit {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(15rem, 1fr));
  gap: 1rem;
}
```
 
Selitys: tee niin monta saraketta kuin mahtuu, jokainen vähintään `15rem` leveä. Puhelimella tulee yksi sarake, tabletilla kaksi ja isolla näytöllä useampi.
 
Flexboxilla sama onnistuu `flex-wrap: wrap` -asetuksella:
 
```css
.kortit {
  display: flex;
  flex-wrap: wrap;
  gap: 1rem;
}
.kortit > * {
  flex: 1 1 15rem;   /* kasva, kutistu, perusleveys 15rem */
}
```
 
### Vaihe 4: media query, kun asettelun on muututtava
 
Media query on ehto: "jos näyttö on vähintään tämän levyinen, käytä näitä sääntöjä."
 
```css
/* Oletus: puhelin (mobile first) */
.sivu {
  display: grid;
  grid-template-columns: 1fr;
}
 
/* Kun näyttö on vähintään 48rem (n. 768 px) leveä */
@media (min-width: 48rem) {
  .sivu {
    grid-template-columns: 3fr 1fr;   /* sisältö + sivupalkki */
  }
}
```
 
**Mobile first:** kirjoita ensin tyylit pienelle näytölle ja lisää `min-width`-ehdoilla muutokset isommille. Koodista tulee yksinkertaisempaa.
 
Yleisiä katkaisukohtia (voit valita omat sen mukaan, missä sisältö alkaa näyttää huonolta):
 
| Laite | Leveys |
|---|---|
| Tabletti | `48rem` (768 px) |
| Pieni kannettava | `64rem` (1024 px) |
| Iso näyttö | `80rem` (1280 px) |
 
**Testaa:** selaimen kehittäjätyökaluissa (F12) on laitenäkymä, jossa ikkunan kokoa voi muuttaa.
 
## 10. Saavutettavuus
 
Saavutettava sivu on käytettävissä kaikille: näkö-, kuulo-, liikunta- ja oppimisvaikeuksista riippumatta, sekä silloin, kun käyttäjä käyttää ruudunlukijaa, pelkkää näppäimistöä tai suurennusta. Hyvä saavutettavuus helpottaa myös tavallisia käyttäjiä (kirkas auringonvalo, huono verkko, kädet täynnä).
 
### Tee näin
 
**1. Riittävä kontrasti tekstin ja taustan välillä**
- Tavallinen teksti: vähintään **4.5 : 1**
- Iso teksti (n. 24 px tai 19 px lihavoituna): vähintään **3 : 1**
- Tarkista väriyhdistelmät esim. [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/)

**2. Käytä suhteellisia yksiköitä fonteissa (`rem`)**, jotta käyttäjän omat tekstikokoasetukset toimivat.
 
**3. Pidä tekstin koko riittävänä ja riviväli väljänä**
 
```css
body {
  font-size: 1rem;     /* älä pienennä alle tämän leipätekstissä */
  line-height: 1.6;
}
p {
  max-width: 65ch;     /* rivi ei veny liian pitkäksi */
}
```
 
**4. Näytä selkeä tarkennus näppäimistökäyttäjälle**
 
```css
a:focus-visible,
button:focus-visible,
input:focus-visible {
  outline: 3px solid #1a73e8;
  outline-offset: 2px;
}
```
 
Kokeile itse: paina `Tab` ja katso, näetkö aina, missä kohdassa sivua olet.
 
**5. Tee klikattavista kohteista riittävän isoja** (vähintään noin 44 × 44 px):
 
```css
button, .nappi {
  padding: 0.75rem 1.25rem;
  min-height: 2.75rem;
}
```
 
**6. Kerro asiat muullakin kuin värillä**
Linkki erottuu ympäröivästä tekstistä alleviivauksella, virheilmoituksessa on teksti tai kuvake punaisen värin lisäksi.
 
**7. Kunnioita käyttäjän asetusta vähentää animaatioita**
 
```css
@media (prefers-reduced-motion: reduce) {
  * {
    animation: none !important;
    transition: none !important;
    scroll-behavior: auto !important;
  }
}
```
 
**8. Tue vaaleaa ja tummaa teemaa tarvittaessa**
 
```css
@media (prefers-color-scheme: dark) {
  body {
    background-color: #121212;
    color: #eeeeee;
  }
}
```
 
### Älä tee näin
 
| Älä tee | Miksi | Tee sen sijaan |
|---|---|---|
| `outline: none;` ilman korvaavaa tyyliä | Näppäimistökäyttäjä ei näe, missä on | Tee oma näkyvä `:focus-visible`-tyyli |
| Harmaa teksti vaaleanharmaalla taustalla | Kontrasti liian heikko | Tarkista kontrasti työkalulla |
| Pelkkä väri tiedon kantajana ("punainen = virhe") | Värisokea ei erota | Lisää teksti tai kuvake |
| Tekstin koko `px`-yksiköissä (`font-size: 14px`) ja pieni teksti | Ei mukaudu käyttäjän asetuksiin | Käytä `rem`-yksikköä |
| `user-scalable=no` tai `maximum-scale=1` viewport-metassa | Estää zoomauksen | Älä koskaan estä zoomausta |
| Tärkeä tieto vain `:hover`-tilassa | Ei toimi kosketusnäytöllä eikä näppäimistöllä | Näytä tieto myös `:focus`-tilassa tai aina |
| Tekstin upottaminen kuvaan | Ruudunlukija ei lue, tekstiä ei voi suurentaa | Käytä oikeaa tekstiä |
| `display: none` tai `visibility: hidden` tiedolle, jonka ruudunlukijan pitäisi lukea | Piilottaa sisällön myös ruudunlukijalta | Käytä näitä vain sisällölle, jota ei tarvita lainkaan |
| Vilkkuvat tai nopeasti liikkuvat animaatiot | Voi aiheuttaa pahoinvointia tai kohtauksia | Pidä animaatiot rauhallisina ja tarjoa `prefers-reduced-motion` |
| Tasaus `text-align: justify` pitkissä teksteissä | Epätasaiset sanavälit vaikeuttavat lukemista | Käytä vasemmalle tasausta |
 
> **Muista:** CSS ei korvaa kunnollista HTML:ää. Käytä semanttisia elementtejä (`button`, `nav`, `main`), ja tee nappi `<button>`-elementillä, ei klikattavalla `div`-elementillä.
 
## 11. Muita hyödyllisiä perusasioita
 
### `display`
 
```css
display: block;   /* vie koko rivin, uusi rivi ennen ja jälkeen (p, div, h1) */
display: inline;  /* jatkuu tekstin seassa (a, span, strong) */
display: none;    /* poistaa elementin sivulta kokonaan */
```
 
### Pyöristetyt kulmat ja varjot
 
```css
.kortti {
  border-radius: 0.5rem;
  box-shadow: 0 2px 6px rgba(0, 0, 0, 0.2);
}
```
 
### Hover-siirtymä
 
```css
.nappi {
  background-color: #1a73e8;
  color: white;
  transition: background-color 0.2s;
}
.nappi:hover {
  background-color: #1558b0;
}
```
 
### Taustakuva
 
```css
.hero {
  background-image: url("kuvat/tausta.jpg");
  background-size: cover;       /* täyttää koko alueen */
  background-position: center;
}
```
 
### Kuvan sovittaminen annettuun tilaan
 
```css
.kuva {
  width: 100%;
  height: 12rem;
  object-fit: cover;   /* rajaa kuvan vääristämättä sitä */
}
```
 
### Poikkeusten ilmoittaminen: `!important`
 
Pakottaa säännön voimaan kaikkien muiden yli. **Vältä sitä.** Se tekee koodista vaikeasti hallittavaa. Jos tarvitset sitä, tarkista ensin, onko valitsimessasi virhe.
 
## 12. Haastavampia aiheita
 
Tässä osiossa on asioita, joita ei tarvitse osata alkuvaiheessa, mutta ne tekevät CSS:stä huomattavasti kätevämpää. Nämä kannattaa kokeilla ja palata tarvittaessa tähän.
 
### CSS-muuttujat (custom properties)
 
Määrittele arvo kerran ja käytä sitä monessa paikassa. Jos haluat vaihtaa sivuston pääväriä, muutat vain yhden rivin.
 
```css
:root {
  --paavari: #1a73e8;
  --tausta: #f8f8f8;
  --vali: 1rem;
}
 
.nappi {
  background-color: var(--paavari);
  padding: var(--vali);
}
 
h1 {
  color: var(--paavari);
}
```
 
- `:root` tarkoittaa koko sivua
- Muuttujan nimi alkaa kahdella viivalla `--`
- Käyttö: `var(--nimi)`
### `calc()`: laskeminen CSS:ssä
 
Voit laskea eri yksiköillä, mikä ei muuten onnistuisi.
 
```css
.sisalto {
  width: calc(100% - 4rem);          /* koko leveys miinus 4rem */
  height: calc(100vh - 5rem);        /* näytön korkeus miinus ylätunnisteen korkeus */
  padding: calc(var(--vali) * 2);    /* muuttuja kerrottuna kahdella */
}
```
 
Huomaa: `+` ja `-` -merkkien molemmin puolin tarvitaan välilyönti (`100% - 4rem`, ei `100%-4rem`).
 
### `min()`, `max()` ja `clamp()`
 
Nämä valitsevat arvon automaattisesti rajojen sisältä.
 
```css
width: min(90%, 60rem);       /* 90 % tai 60rem, kumpi on pienempi */
width: max(50%, 20rem);       /* 50 % tai 20rem, kumpi on suurempi */
```
 
#### `clamp(pienin, toivottu, suurin)`
 
```css
font-size: clamp(1rem, 2.5vw, 2rem);
```
 
Luetaan näin:
- **Toivottu arvo** `2.5vw` = 2,5 % näkymän leveydestä, eli se kasvaa ikkunan mukana
- Mutta se ei ole koskaan **pienempi** kuin `1rem`
- Eikä koskaan **suurempi** kuin `2rem`
Eli yksi rivi korvaa useita media queryja. Fontti kasvaa sulavasti, mutta pysyy luettavana.
 
| Näyttö | Mitä tapahtuu |
|---|---|
| Hyvin kapea | `2.5vw` on alle `1rem`, joten käytetään `1rem` |
| Keskikokoinen | Käytetään `2.5vw` |
| Hyvin leveä | `2.5vw` on yli `2rem`, joten käytetään `2rem` |
 
Käytännön esimerkkejä:
 
```css
h1 {
  font-size: clamp(1.75rem, 1rem + 4vw, 3.5rem);  /* sulava otsikkokoko */
}
 
.sailio {
  padding-inline: clamp(1rem, 5vw, 4rem);          /* sulavasti kasvava sivumarginaali */
}
 
.kortit {
  gap: clamp(0.5rem, 2vw, 2rem);                    /* väli kasvaa ruudun mukana */
}
```
 
**Saavutettavuusvinkki:** jos käytät fonttikoossa pelkkää `vw`-yksikköä, teksti ei välttämättä suurene, kun käyttäjä zoomaa selaimella. Yhdistä siksi `vw` aina `rem`-yksikköön: `clamp(1rem, 1rem + 1vw, 2rem)`.
 
Työkalu kokeiluun: [Utopia Fluid Type Calculator](https://utopia.fyi/type/calculator/) laskee `clamp`-arvot puolestasi.
 
### Aspect-ratio: kuvasuhde
 
```css
.video-kehys {
  aspect-ratio: 16 / 9;
  width: 100%;
}
```
 
### Sticky-ylätunniste
 
```css
header {
  position: sticky;
  top: 0;
  background-color: white;
}
```
 
## 13. Aloituspohja
 
Tämä on hyvä lähtökohta uuteen projektiin. Kopioi omaan `style.css`-tiedostoosi.
 
```css
/* ===== Perusasetukset ===== */
*, *::before, *::after {
  box-sizing: border-box;
}
 
:root {
  --teksti: #222222;
  --tausta: #ffffff;
  --paavari: #1a73e8;
  --vali: 1rem;
}
 
body {
  margin: 0;
  font-family: system-ui, sans-serif;
  font-size: 1rem;
  line-height: 1.6;
  color: var(--teksti);
  background-color: var(--tausta);
}
 
/* ===== Tekstit ===== */
h1 {
  font-size: clamp(1.75rem, 1rem + 4vw, 3rem);
  line-height: 1.2;
}
 
p {
  max-width: 65ch;
}
 
a {
  color: var(--paavari);
}
 
/* ===== Kuvat ===== */
img {
  max-width: 100%;
  height: auto;
}
 
/* ===== Asettelu ===== */
.sailio {
  max-width: 60rem;
  margin-inline: auto;
  padding-inline: var(--vali);
}
 
.kortit {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(15rem, 1fr));
  gap: var(--vali);
}
 
/* ===== Saavutettavuus ===== */
a:focus-visible,
button:focus-visible,
input:focus-visible,
textarea:focus-visible {
  outline: 3px solid var(--paavari);
  outline-offset: 2px;
}
 
@media (prefers-reduced-motion: reduce) {
  * {
    animation: none !important;
    transition: none !important;
    scroll-behavior: auto !important;
  }
}
```
## 14. Kun CSS-tiedosto kasvaa: jakaminen osiin

Pienessä projektissa yksi `style.css` riittää. Kun tiedosto kasvaa satoihin rivejä, tietyn säännön etsiminen alkaa olla työlästä. Silloin CSS kannattaa jakaa **loogisiin osiin**, jolloin jokaisella tiedostolla on yksi selkeä tehtävä.

### Esimerkki kansiorakenteesta

```
projekti/
├── index.html
└── css/
    ├── style.css        ← päätiedosto, jonka HTML lataa
    ├── perus.css        ← muuttujat, reset, body, tekstit
    ├── asettelu.css     ← säiliö, ruudukko, header, footer
    ├── komponentit.css  ← napit, kortit, lomakkeet, valikko
    └── saavutettavuus.css  ← focus-tyylit, prefers-reduced-motion
```

Jakotapoja on monta. Valitse tapa, joka tuntuu itselle luonnolliselta, ja pysy siinä. Yleinen periaate: **yleiset asiat ensin, tarkemmat ja yksittäiset asiat viimeisenä**. Isommissa ryhmäprojekteissa kannattaa varata aikaa sille, että haluttu rakenne on kaikille tekijöille selvä.

### Tapa 1: `@import` päätiedostossa

`style.css` toimii päätiedostona, joka vain kokoaa muut tiedostot yhteen:

```css
/* style.css */
@import url("perus.css");
@import url("asettelu.css");
@import url("komponentit.css");
@import url("saavutettavuus.css");
```

HTML:ssä linkitetään vain päätiedosto:

```html
<link rel="stylesheet" href="css/style.css">
```

Muista:
- `@import`-rivien täytyy olla tiedoston **kaikkein ensimmäisinä riveinä** (ennen muita CSS-sääntöjä). Muuten ne eivät toimi.
- Polku on suhteessa tiedostoon, jossa `@import` on, ei HTML-tiedostoon.
- **Järjestyksellä on väliä.** Jos kaksi sääntöä koskee samaa asiaa, myöhemmin ladattu voittaa (ks. kappale valitsimista). Siksi perusasiat tuodaan ensin ja tarkemmat tyylit viimeisenä.

### Tapa 2: useita `<link>`-elementtejä HTML:ssä

```html
<link rel="stylesheet" href="css/perus.css">
<link rel="stylesheet" href="css/asettelu.css">
<link rel="stylesheet" href="css/komponentit.css">
<link rel="stylesheet" href="css/saavutettavuus.css">
```

Tässäkin tiedostojen järjestys määrää, mikä sääntö voittaa. Haittapuolena on, että jokainen HTML-sivu pitää päivittää, jos tiedostoja lisätään tai poistetaan.

### Kumpi on parempi?

| | `@import` | Useita `<link>`-elementtejä |
|---|---|---|
| Yksinkertaisuus | HTML:ssä vain yksi rivi, kokonaisuus hallitaan yhdessä paikassa | Jokaiseen HTML-sivuun kopioidaan kaikki rivit |
| Nopeus | Hitaampi: selain löytää tiedostot vasta ladattuaan päätiedoston, eli lataus tapahtuu ketjussa | Nopeampi: selain voi ladata tiedostot yhtä aikaa |
| Sopii | Oppimiseen, pieniin ja keskikokoisiin projekteihin | Kun nopeudella on merkitystä |

Opetuskäyttöön ja pieneen projektiin `@import` on riittävän hyvä. Jos sivuston nopeus on tärkeää, käytä `<link>`-elementtejä tai yhdistä tiedostot rakennustyökalulla.

### Tapa 3: rakennustyökalu yhdistää tiedostot

Isommissa projekteissa kehittäjä kirjoittaa CSS:n useassa tiedostossa, ja **rakennustyökalu yhdistää ja pakkaa ne yhdeksi tiedostoksi**, jonka selain lataa. Näin saadaan sekä siisti koodi että nopea lataus. Esimerkkejä:

- [Vite](https://vite.dev/) ja muut modernit rakennustyökalut käsittelevät `@import`-rivit automaattisesti
- [Sass](https://sass-lang.com/) (`@use`) on CSS:n laajennus, jossa on muuttujia, sisäkkäisiä sääntöjä ja tiedostojen yhdistäminen
- [PostCSS](https://postcss.org/) ja [Autoprefixer](https://github.com/postcss/autoprefixer) automatisoivat CSS:n käsittelyä

Näitä ei tarvitse osata perusteiden alussa, mutta ne on hyvä tuntea, kun projektit kasvavat.

### Hyvät käytännöt

- **Jaa tehtävän mukaan**, ei sivun mukaan. Esimerkiksi `napit.css` on hyödyllisempi kuin `etusivu.css`, koska nappeja käytetään monella sivulla.
- **Nimeä tiedostot kuvaavasti**, pienillä kirjaimilla ja ilman ä- ja ö-kirjaimia tai välilyöntejä.
- **Pidä muuttujat (`:root { --nimi: ...}`) omassa tiedostossaan** tai perustiedostossa, ja tuo ne ensimmäisenä.
- **Älä jaa liian pieniin osiin.** Kymmenen 15 rivin tiedostoa on hankalampi hallita kuin yksi 150 rivin tiedosto. Jaa vasta, kun tiedoston selaaminen oikeasti vaivaa.
- **Älä laita `@import`-riviä muiden sääntöjen perään.** Se jää huomiotta ilman virheilmoitusta.
- **Vältä `@import`-ketjuja**, joissa tiedosto tuo toisen, joka tuo kolmannen. Ketju hidastaa latausta ja on vaikea seurata. Pidä rakenne litteänä: yksi päätiedosto tuo kaikki muut.
- **Testaa, että kaikki tyylit latautuvat.** Jos jokin tyyli ei näy, tarkista selaimen kehittäjätyökalujen Network-välilehdeltä (F12), löytyvätkö tiedostot (virheilmoitus 404 tarkoittaa väärää polkua).

## 15. Pikataulukko
 
| Tarkoitus | CSS |
|---|---|
| Tekstin väri | `color: #222;` |
| Taustaväri | `background-color: #fff;` |
| Fonttikoko | `font-size: 1rem;` |
| Riviväli | `line-height: 1.6;` |
| Tekstin keskitys | `text-align: center;` |
| Sisällön keskittäminen sivulle | `max-width: 60rem; margin-inline: auto;` |
| Keskitys molempiin suuntiin | `display: grid; place-items: center;` |
| Elementit riviin | `display: flex; gap: 1rem;` |
| Responsiivinen ruudukko | `grid-template-columns: repeat(auto-fit, minmax(15rem, 1fr));` |
| Kuva mahtuu säiliöönsä | `max-width: 100%; height: auto;` |
| Sulava fonttikoko | `font-size: clamp(1rem, 1rem + 1vw, 2rem);` |
| Sisämarginaali | `padding: 1rem;` |
| Ulkomarginaali | `margin: 1rem 0;` |
| Pyöristys | `border-radius: 0.5rem;` |
| Näppäimistötarkennus | `:focus-visible { outline: 3px solid blue; }` |
| Media query | `@media (min-width: 48rem) { ... }` |
| Muuttuja | `--nimi: arvo;` ja `var(--nimi)` |
 
## 16. Lisätietoa
 
- [MDN: CSS-oppimateriaali](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Styling_basics): perusteet vaihe vaiheelta
- [MDN: CSS-viitteistö](https://developer.mozilla.org/en-US/docs/Web/CSS): kaikki ominaisuudet
- [CSS-Tricks: Flexbox-opas](https://css-tricks.com/snippets/css/a-guide-to-flexbox/) ja [Grid-opas](https://css-tricks.com/snippets/css/complete-guide-grid/): havainnollistavat kuvat
- [Flexbox Froggy](https://flexboxfroggy.com/#fi) ja [Grid Garden](https://cssgridgarden.com/#fi): pelit, joilla Flexboxin ja Gridin oppii
- [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/): kontrastin tarkistus
- [W3C CSS Validator](https://jigsaw.w3.org/css-validator/): tarkistaa CSS-koodin virheet