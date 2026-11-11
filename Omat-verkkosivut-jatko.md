# Omat verkkosivut, jatko: näyttävämpi sivu CSS:llä

**Tämä sivu on vielä vähän kesken.**

Tämä sivu on jatkoa "Ensimmäinen verkkosivu" -projektille. Se on **täysin vapaaehtoinen** ja tarkoitettu niille, joita aihe kiinnostaa tai jotka osaavat jo perusteet. Kurssin suorittaminen ei vaadi tämän sivun tekniikoita.
 
Täältä löydät asioita, joita näkee ammattilaisten tekemillä sivuilla:
 
1. Kiinnittyvä valikko (sticky navigation)
2. Hero-banneri
3. Painikkeet
4. Gradientit eli liukuvärit
5. Hover-efektit ja siirtymät (transition)
6. Animaatiot (`@keyframes`)
7. Kirjoituskone-efekti
8. Himmennetty ja läpikuultava ylätunniste
9. Bonus: sisällön paljastus vierittäessä (vähän JavaScriptiä)
10. Liike-herkkyyden huomioiminen (`prefers-reduced-motion`)

## Näin käytät tätä sivua
 
Jokainen esimerkki on tehty **itsenäiseksi lohkoksi**, jonka voi kopioida omaan projektiin sellaisenaan. Jokaisessa lohkossa on:
 
- **HTML**, jos sivulle pitää lisätä jotain
- **CSS**, joka kopioidaan `css/style.css`-tiedoston loppuun
- **Muokkaa**-lista asioista, joita kannattaa vaihtaa omaan sivuun sopiviksi
Ohjeet olettavat, että projektissasi on "Ensimmäinen verkkosivu" -ohjeen mukainen rakenne: `index.html`, `css/style.css` ja `kuvat`-kansio. Esimerkeissä käytetään samoja luokkanimiä (`.sailio`, `.kortit`, `.kortti`).
 
**Työtapa:**
 
1. Kopioi **yksi** lohko kerrallaan. Tallenna ja päivitä selain (`F5`).
2. Jos jokin menee rikki, kumoa muutos (`Ctrl + Z`) tai poista kopioimasi lohko.
3. Muokkaa värejä, kokoja ja tekstejä ja katso, mitä tapahtuu. Näin opit, mikä rivi tekee mitäkin.
4. Lisää `prefers-reduced-motion`-lohko (kappale 9) viimeiseksi, kun käytät animaatioita.

> **Kokeile ensin yhtä asiaa kerrallaan.** Kymmenen efektiä samalla sivulla näyttää sekavalta. Hyvä sivu on siisti, ja yksi tai kaksi onnistunutta tehostetta riittää.
 
---
 
## 1. Kiinnittyvä valikko (sticky navigation)
 
Kiinnittyvä valikko pysyy sivun yläreunassa, vaikka sivua vierittää alaspäin. Näin käyttäjä pääsee aina liikkumaan sivulta toiselle. Esimerkkikuvassa on toteutettu muitakin tämän sivun esimerkkejä, mutta kiinnittyvä valikko näkyy sivun yläreunassa, vaikka sivua on vieritetty eteenpäin. Eli tuo valkoinen palkki, jossa lukee "Oma esittelysivuni" sekä linkit `Etusivu` ja `Yhteystiedot`.
 
![Esimerkki kiinnittyvän valikon toteutuksesta](https://github.com/esalho/WebResources/blob/40fb4e4094c5ef519df9ae00ff1ffb70a9e2de64/img/web-01.png)
 
### HTML
 
Kääri otsikon sisältö `div`-elementtiin, jotta tausta voi ulottua koko leveydelle, vaikka sisältö on rajattu keskelle. Poista `header`-elementistä aiempi `class="sailio"`:
 
```html
<header class="ylapalkki">
  <div class="sailio">
    <p class="sivuston-nimi">Oma esittelysivuni</p>
    <nav>
      <ul>
        <li><a href="index.html">Etusivu</a></li>
        <li><a href="yhteys.html">Yhteystiedot</a></li>
      </ul>
    </nav>
  </div>
</header>
```
 
Jos käytät `h1`-otsikkoa jossakin muualla (esim. hero-bannerissa), sivuston nimi kannattaa vaihtaa `p`-elementtiksi, koska sivulla on yleensä vain yksi `h1`.
 
### CSS
 
```css
/* ===== Kiinnittyvä valikko ===== */
.ylapalkki {
  background-color: #ffffff;
  border-bottom: 2px solid #0b57d0;
}
 
.ylapalkki .sailio {
  display: flex;
  flex-wrap: wrap;
  justify-content: space-between;
  align-items: center;
  gap: 0.5rem 1rem;
  padding-block: 0.75rem;
}
 
.sivuston-nimi {
  margin: 0;
  font-size: 1.25rem;
  font-weight: 700;
}
 
/* Kiinnitetään valikko vain leveillä näytöillä */
@media (min-width: 48rem) {
  .ylapalkki {
    position: sticky;
    top: 0;
    z-index: 100;
  }
}
 
/* Linkkiin hyppääminen ei jää valikon alle */
html {
  scroll-padding-top: 5rem;
  scroll-behavior: smooth;
}
```
 
### Selitykset
 
| Rivi | Mitä tekee |
|---|---|
| `position: sticky` | Elementti pysyy paikallaan normaalisti, mutta "tarttuu" ruudun reunaan vierittäessä |
| `top: 0` | Mihin kohtaan tarttuminen tapahtuu (0 = ruudun yläreuna). **Ilman tätä `sticky` ei toimi.** |
| `z-index: 100` | Valikko pysyy muun sisällön päällä |
| `min-width: 48rem` | Puhelimella iso valikko veisi liikaa tilaa, joten kiinnitys tehdään vain isommilla näytöillä |
| `scroll-padding-top` | Kun hyppäät sivun sisäiseen kohtaan (`href="#osio"`), otsikko ei jää kiinnitetyn valikon alle |
| `scroll-behavior: smooth` | Sivun sisäiset hypyt vierittävät sulavasti |
 
**Jos sticky ei toimi:** tarkista, ettei yläelementeillä (esim. `body` tai säiliö) ole `overflow: hidden` tai `overflow: auto` -asetusta. Ne estävät `sticky`-toiminnon.
 
### Bonus: "Siirry sisältöön" -linkki
 
Kiinnittyvä valikko on toistuva osa sivua, ja näppäimistöllä liikkuvan täytyy `Tab`-näppäimellä käydä jokainen linkki läpi joka sivulla. Piilotettu ohituslinkki on ammattilaisten sivuilla yleinen saavutettavuusominaisuus. Se tulee näkyviin vasta, kun sitä tarkennetaan `Tab`-näppäimellä.
 
```html
<!-- heti <body>-tagin jälkeen -->
<a class="hyppaa" href="#sisalto">Siirry sisältöön</a>
 
<!-- ... -->
<main id="sisalto" class="sailio">
```
 
```css
.hyppaa {
  position: absolute;
  left: 1rem;
  top: -4rem;
  z-index: 200;
  padding: 0.5rem 1rem;
  background-color: #000000;
  color: #ffffff;
  border-radius: 0.25rem;
}
 
.hyppaa:focus {
  top: 1rem;
}
```
 
Kokeile: lataa sivu, paina `Tab` kerran ja katso, ilmestyykö linkki sivun vasempaan yläkulmaan.
 
![Sivulla näkyy "siirry sisältöön" pikalinkki](https://github.com/esalho/WebResources/blob/acbad7ce2a10ad5e415796e56d4e58414e02c663/img/web-02.png)
 
---
 
## 2. Hero-banneri
 
Hero on sivun yläosassa oleva iso, huomiota herättävä alue: yleensä iso kuva, otsikko, lyhyt teksti ja painike. Tässä esimerkissä näkyy myös `Siirry sisältöön` -pikalinkki. Esimerkissä ei myöskään ole valittu taustakuvaa joten koodi turvautuu varaväriin.
 
![Sivuston hero-bannerin toteutus](https://github.com/esalho/WebResources/blob/acbad7ce2a10ad5e415796e56d4e58414e02c663/img/web-03.png)
 
### HTML
 
Lisää hero **`header`-elementin jälkeen ja ennen `main`-elementtiä**, ei `main`-elementin sisään. Muuten säiliön `max-width` rajaisi sen keskelle, eikä se ulottuisi koko leveydelle:
 
```html
</header>
 
<section class="hero">
  <div class="hero-sisalto">
    <h2>Tervetuloa sivulleni</h2>
    <p>Lyhyt ja houkutteleva esittely siitä, mitä sivulta löytyy.</p>
    <a class="nappi" href="yhteys.html">Ota yhteyttä</a>
  </div>
</section>
 
<main id="sisalto" class="sailio">
```
 
(Painikkeen tyyli tulee kappaleessa 3.)
 
### CSS
 
```css
/* ===== Hero-banneri ===== */
.hero {
  min-height: 60vh;
  display: grid;
  place-items: center;
  padding: 3rem 1rem;
  text-align: center;
  color: #ffffff;
  background-color: #1b2a49; /* varaväri, jos kuva ei lataudu */
  background-image:
    linear-gradient(rgba(0, 0, 0, 0.55), rgba(0, 0, 0, 0.55)),
    url("../kuvat/hero.jpg");
  background-size: cover;
  background-position: center;
}
 
.hero-sisalto {
  max-width: 40rem;
}
 
.hero h2 {
  margin: 0 0 1rem;
  font-size: clamp(2rem, 1rem + 5vw, 4rem);
  line-height: 1.1;
}
 
.hero p {
  margin: 0 0 1.5rem;
  font-size: clamp(1.125rem, 1rem + 1vw, 1.5rem);
}
```
 
### Muokkaa
 
- Lisää hero-kuva tiedostoon `kuvat/hero.jpg` (tai vaihda tiedostonimi koodiin).
- Muuta tummennuksen vahvuutta: `rgba(0, 0, 0, 0.55)` → 0.3 on kevyempi ja 0.7 tummempi.
- Muuta bannerin korkeutta: `min-height: 60vh` (60 % ruudun korkeudesta).
### Selitykset
 
| Rivi | Mitä tekee |
|---|---|
| `min-height: 60vh` | Hero täyttää vähintään 60 % näkymän korkeudesta. Tekstin määrä voi kasvattaa sitä, ja `min-height` estää sisältöä ylivuotamasta. |
| `display: grid; place-items: center` | Sisältö keskelle vaaka- ja pystysuunnassa |
| Kaksi taustaa pilkulla erotettuna | Ensin tumma kerros (gradientti) ja alla kuva. Ensimmäisenä mainittu on päällimmäinen. |
| `url("../kuvat/hero.jpg")` | **Polku on suhteessa CSS-tiedostoon**, ei HTML-tiedostoon. Koska `style.css` on `css`-kansiossa, pitää ensin mennä kansiota ylöspäin (`../`). |
| `background-size: cover` | Kuva täyttää koko alueen, ja sitä rajataan tarvittaessa reunoilta |
| `clamp()` | Tekstin koko mukautuu näytön leveyteen (CSS-ohje, kappale 12) |
 
### Saavutettavuus ja suorituskyky
 
- **Tekstin luettavuus:** valkoinen teksti kuvan päällä on vaikeaa lukea ilman tummennusta. Siksi mukana on tumma kerros. Tarkista aina, että teksti erottuu kuvasta.
- **Taustakuvalle ei ole `alt`-tekstiä.** Jos kuva sisältää tärkeää tietoa, käytä `<img>`-elementtiä taustakuvan sijaan, jotta kuvalle voi kirjoittaa kuvauksen. Koriste-kuvalle taustakuva sopii hyvin.
- **Älä kirjoita tärkeää tekstiä kuvan sisään.** Käytä oikeaa HTML-tekstiä, jotta se skaalautuu ja ruudunlukija voi lukea sen.
- **Pienennä kuva ennen käyttöä.** Iso, pakkaamaton kuva hidastaa sivua, erityisesti puhelimella. Pyri alle 300 kt:n tiedostokokoon ja käytä muotoja JPG tai WebP. Voit pienentää kuvia esimerkiksi [Squoosh](https://squoosh.app/)-työkalulla.
---
 
## 3. Painikkeet
 
Linkki, joka näyttää napilta. Käytetään toimintakehotuksiin ("Lue lisää", "Ota yhteyttä"). Olen muokannut esimerkkiin hieman nappien ulkonäköä joten sinun sivusi voi näyttää erilaiselta.
 
![Demonstraatio nappien hover-efekteistä.](https://github.com/esalho/WebResources/blob/22a8d05045e8181dc058d07826526600b3fabc02/img/web-04.gif)
 
### HTML

Jos haluat käyttää nappia, joka vie saman sivun `#tietoa`-osioon, sinun täytyy lisätä esimerkiksi `H2` otsikkoon `id="tietoa"`, jotta linkki toimii. Jos haluat, että linkki vie eri sivulle, muokkaa `href="#tietoa"` vastaamaan tiedostonimeä, esimerkiksi `href="tietoa.html"`.

```html
<a class="nappi" href="yhteys.html">Ota yhteyttä</a>
<a class="nappi nappi-ulkoreuna" href="#tietoa">Lue lisää</a>
```
 
### CSS
 
```css
/* ===== Painikkeet ===== */
.nappi {
  display: inline-block;
  min-height: 2.75rem;
  padding: 0.75rem 1.5rem;
  background-color: #0b57d0;
  color: #ffffff;
  border: 2px solid #0b57d0;
  border-radius: 0.5rem;
  font-weight: 600;
  text-decoration: none;
  transition: background-color 0.2s ease, transform 0.2s ease;
}
 
.nappi:hover {
  background-color: #08397f;
  border-color: #08397f;
  transform: translateY(-2px);
}
 
.nappi:focus-visible {
  outline: 3px solid #ffbf47;
  outline-offset: 3px;
}
 
/* Toissijainen painike: pelkkä ääriviiva */
.nappi-ulkoreuna {
  background-color: transparent;
  color: #0b57d0;
}
 
.nappi-ulkoreuna:hover {
  background-color: #0b57d0;
  color: #ffffff;
}
```
 
**Muokkaa:** vaihda `#0b57d0` omaksi pääväriksi ja tarkista kontrasti (valkoisen tekstin ja taustan välillä vähintään 4.5 : 1).
 
Jos painikkeen sisällä on tumma tausta ja se on hero-bannerin päällä, `#ffbf47` (keltainen) näkyy tummalla taustalla hyvin tarkennusreunuksena. Vaalealla taustalla voit käyttää tummaa sävyä.
 
> **Muista:** painike joka vie toiselle sivulle on `<a>`, ja painike joka tekee jotain sivulla (esim. lähettää lomakkeen) on `<button>`. Luokan `.nappi` voi antaa kummalle tahansa.
 
---
 
## 4. Gradientit eli liukuvärit
 
Gradientti on tasainen siirtymä värien välillä. Sitä käytetään taustoihin, tummennuksiin ja tehosteisiin. CSS:ssä gradientti tehdään koodilla, joten kuvaa ei tarvita.
 
![Esimerkit erilaisista gradienteista.](https://github.com/esalho/WebResources/blob/a244ddca7e3f668d2881931f49a6bd4327f1d181/img/web-05.png)
 
### a) Lineaarinen gradientti (suoraan viivaa pitkin)
 
```css
.gradientti-tausta {
  padding: 2rem;
  color: #ffffff;
  background-color: #0b57d0; /* varaväri */
  background-image: linear-gradient(135deg, #0b57d0, #5b21b6);
}
```
 
```html
<section class="gradientti-tausta">
  <h2>Gradienttiosio</h2>
  <p>Tämän osion tausta on liukuväri.</p>
</section>
```
 
- `135deg` on suunta. `0deg` on alhaalta ylös, `90deg` vasemmalta oikealle, `180deg` ylhäältä alas.
- Voit käyttää myös suuntasanoja: `to right`, `to bottom right`.
- Värejä voi olla useampi: `linear-gradient(90deg, #0b57d0, #5b21b6, #c2185b)`.
- Värin kohdan voi määrittää: `#0b57d0 0%, #5b21b6 60%, #c2185b 100%`.
### b) Säteittäinen gradientti (keskeltä ulospäin)
 
```css
.gradientti-sade {
  padding: 2rem;
  background-color: #ffffff;
  background-image: radial-gradient(circle at top left, #dbeafe, #ffffff 60%);
}
```
 
`circle at top left` kertoo, että gradientti alkaa vasemmasta yläkulmasta.
 
### c) Tummennus kuvan päällä
 
Tätä käytettiin hero-bannerissa. Gradientilla saa myös liukuvan tummennuksen, joka on vahvempi alhaalla (hyvä tekstin lukemiseen):
 
```css
.kuva-teksti {
  background-image:
    linear-gradient(to top, rgba(0, 0, 0, 0.8), rgba(0, 0, 0, 0) 60%),
    url("../kuvat/kuva.jpg");
  background-size: cover;
  background-position: center;
  min-height: 20rem;
  display: flex;
  align-items: flex-end;
  padding: 1rem;
  color: #ffffff;
}
```
 
### d) Gradienttiteksti
 
```css
.gradientti-teksti {
  color: #0b57d0; /* varaväri vanhoille selaimille */
  background-image: linear-gradient(90deg, #0b57d0, #c2185b);
  -webkit-background-clip: text;
  background-clip: text;
  -webkit-text-fill-color: transparent;
}
```
 
```html
<h2 class="gradientti-teksti">Värikäs otsikko</h2>
```
 
`-webkit-`-etuliitteet tarvitaan tässä (CSS-ohje, kappale "Selainkohtaiset etuliitteet"). Käytä tehostetta vain isoissa otsikoissa ja tarkista värien kontrasti taustaa vasten.
 
### Saavutettavuus
 
- Tarkista **molempien** päiden värit taustaa vasten. Gradientin keskellä kontrasti voi olla heikompi kuin reunoissa.
- Älä laita pitkää tekstiä värikkään gradientin päälle.
- Lisää aina `background-color`-varaväri.

### Apuvälineitä
 
- [CSS Gradient](https://cssgradient.io/) ja muut gradienttigeneraattorit: valitse värit hiirellä, kopioi valmis CSS-koodi
- Selaimen kehittäjätyökalut (`F12`) antavat värien ja gradienttien säätämiseen visuaalisen työkalun
---
 
## 5. Hover-efektit ja siirtymät (transition)
 
**Transition** saa muutoksen tapahtumaan sulavasti hetken kuluessa eikä välittömästi. Se sopii hover- ja focus-tiloihin. Esimerkkikuvassa korttien heittovarjo näyttää erilaiselta GIF pakkauksen takia. Alareunassa oleva gradientti on myös pakkautunut ja näyttää sahalaitaiselta.
 
![Kortti-elementin hover efektin demonstraatio.](https://github.com/esalho/WebResources/blob/e00a97818ce3394cb70debcf65c8ace7d06cb8ba/img/web-06.gif)
 
### Kortin nosto
 
```css
/* ===== Korttien hover-efekti ===== */
.kortti {
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}
 
.kortti:hover,
.kortti:focus-within {
  transform: translateY(-4px);
  box-shadow: 0 8px 20px rgba(0, 0, 0, 0.15);
}
```
 
`:focus-within` aktivoituu, kun kortin sisällä oleva linkki tai painike saa näppäimistötarkennuksen, joten efekti ei toimi vain hiirellä.
 
### Kuvan suurennus kortin sisällä
 
```css
.kuva-kehys {
  overflow: hidden;
  border-radius: 0.5rem;
}
 
.kuva-kehys img {
  display: block;
  width: 100%;
  transition: transform 0.4s ease;
}
 
.kuva-kehys:hover img {
  transform: scale(1.08);
}
```
 
```html
<div class="kuva-kehys">
  <img src="kuvat/kuva.jpg" alt="Kuvaus kuvasta">
</div>
```
 
`overflow: hidden` leikkaa suurentuvan kuvan kehyksen sisään.
 
### Transition-ominaisuudet
 
```css
transition: ominaisuus kesto toiminta viive;
transition: transform 0.2s ease-out 0s;
```
 
| Osa | Selitys | Esimerkki |
|---|---|---|
| Ominaisuus | Mikä arvo muuttuu sulavasti | `transform`, `opacity`, `background-color` |
| Kesto | Kuinka kauan muutos kestää | `0.2s`, `300ms` |
| Toiminta | Nopeuskäyrä | `ease` (oletus), `ease-in-out`, `linear` |
| Viive | Odotusaika ennen alkamista | `0.1s` |
 
Useita ominaisuuksia erotetaan pilkulla.
 
### Hyödyllisiä `transform`-arvoja
 
| Arvo | Vaikutus |
|---|---|
| `translateY(-4px)` | Siirtää ylös 4 pikseliä |
| `translateX(10px)` | Siirtää oikealle |
| `scale(1.1)` | Suurentaa 10 % |
| `rotate(5deg)` | Kääntää 5 astetta |
 
Voit yhdistää niitä: `transform: translateY(-4px) scale(1.02);`
 
### Hyvät käytännöt
 
- Pidä kesto lyhyenä: **0,15–0,4 sekuntia** tuntuu luontevalta.
- **Animoi mieluiten `transform` ja `opacity`.** Ne ovat sulavia ja kevyitä selaimelle. `width`, `height`, `top` ja `margin` pakottavat selaimen laskemaan asettelun uudelleen, mikä voi tehdä liikkeestä nykivää.
- **Vältä `transition: all`.** Luettele muuttuvat ominaisuudet, niin vältät yllätykset.
---
 
## 6. Animaatiot (`@keyframes`)
 
Transition tarvitsee aina laukaisijan (esimerkiksi hover), mutta **animaatio** voi käynnistyä itsestään ja toistua. Animaatiossa määritellään ensin avainkuvat (`@keyframes`) ja liitetään ne elementtiin `animation`-ominaisuudella. Esimerkkikuvassa sivu ladataan uudelleen, jotta hero-kuvan animaatiot näkyvät. Samassa esimerkissä on myös napin pulssi-animaatio.
 
![Animaatioiden demo.](https://github.com/esalho/WebResources/blob/76e13ec346c3a98c32bc9add1745704722d3aa17/img/web-09.gif)
 
### a) Sisääntulo: ilmestyminen ja nousu
 
```css
/* ===== Sisääntuloanimaatio ===== */
@keyframes nouse {
  from {
    opacity: 0;
    transform: translateY(1.5rem);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
 
.hero-sisalto {
  animation: nouse 0.8s ease-out both;
}
```
 
Elementti ilmestyy sivun latautuessa. Voit käyttää samaa animaatiota mille tahansa elementille lisäämällä `animation: nouse 0.8s ease-out both;`.
 
### b) Porrastettu sisääntulo (peräkkäin)
 
```css
.kortit .kortti {
  animation: nouse 0.6s ease-out both;
}
 
.kortit .kortti:nth-child(2) {
  animation-delay: 0.15s;
}
 
.kortit .kortti:nth-child(3) {
  animation-delay: 0.3s;
}
```
 
Kortit ilmestyvät yksi kerrallaan. `both` varmistaa, että kortti pysyy piilossa viiveen ajan ja jää lopuksi näkyviin.
 
### c) Pulssi: huomion herättäminen
 
```css
@keyframes pulssi {
  0%, 100% {
    transform: scale(1);
  }
  50% {
    transform: scale(1.06);
  }
}
 
.nappi-pulssi {
  animation: pulssi 2s ease-in-out 3;
}
```
 
`3` tarkoittaa, että animaatio toistuu kolme kertaa ja päättyy. Äärettömästi toistuva liike (`infinite`) häiritsee ja vaikeuttaa keskittymistä, joten käytä sitä vain harkiten.
 
### d) Liikkuva gradienttitausta
 
```css
@keyframes liuku {
  0%   { background-position: 0% 50%; }
  50%  { background-position: 100% 50%; }
  100% { background-position: 0% 50%; }
}
 
.liikkuva-tausta {
  padding: 2rem;
  color: #ffffff;
  background-color: #0b57d0;
  background-image: linear-gradient(120deg, #0b57d0, #5b21b6, #0b57d0);
  background-size: 200% 200%;
  animation: liuku 12s ease-in-out infinite;
}
```
 
Hidas ja hienovarainen liike (10 sekuntia tai pidempi) toimii taustalla, nopea liike ei.
 
### Animation-ominaisuudet
 
Lyhyt muoto: `animation: nimi kesto toiminta viive toistot suunta täyttötila;`
 
| Ominaisuus | Selitys | Esimerkkejä |
|---|---|---|
| `animation-name` | `@keyframes`-säännön nimi | `nouse` |
| `animation-duration` | Kesto | `0.8s` |
| `animation-timing-function` | Nopeuskäyrä | `ease-out`, `linear` |
| `animation-delay` | Viive ennen alkua | `0.2s` |
| `animation-iteration-count` | Toistojen määrä | `1`, `3`, `infinite` |
| `animation-direction` | Suunta | `normal`, `alternate` (edes takaisin) |
| `animation-fill-mode` | Tila ennen/jälkeen | `both`, `forwards` |
 
### Hyvät käytännöt animaatioissa
 
- **Vähemmän on enemmän.** Muutama harkittu animaatio näyttää ammattimaisemmalta kuin kaikki liikkeessä.
- **Animaation pitää palvella tarkoitusta**: opastaa katsetta, antaa palautetta tai tehdä siirtymästä pehmeä.
- **Älä käytä vilkkuvia animaatioita.** Sisältö, joka välähtää yli kolme kertaa sekunnissa, voi laukaista epileptisiä kohtauksia.
- **Älä piilota tärkeää sisältöä animaation taakse** niin, että se jää näkymättömäksi, jos animaatio ei toimi.
- Lisää aina `prefers-reduced-motion` (kappale 9).
---

## 7. Kirjoituskone-efekti (typewriter effect)

Efekti kirjoittaa sanan kirjain kerrallaan, odottaa hetken, pyyhkii sen pois ja kirjoittaa seuraavan. Sitä näkee usein portfolioiden ja esittelysivujen otsikoissa ("Hei, olen *ohjelmoija*").

![Kirjoituskone-efektin demo.](https://github.com/esalho/WebResources/blob/33ef1f8ccbfca3f525d3ea1b4e2f321bae424b76/img/web-07-2.gif)

### HTML

Efektin sana kirjoitetaan `span`-elementtiin. Sanat annetaan `data-sanat`-attribuutissa pilkulla erotettuna. Elementin sisään jää ensimmäinen sana, jotta sivu toimii järkevästi myös ilman JavaScriptiä.

```html
<h2>Hei, olen <span id="kirjoitus" data-sanat="opiskelija, pelinkehittäjä, taiteilija, ohjelmoija">opiskelija</span></h2>
```

### CSS

```css
/* ===== Kirjoituskone-efekti ===== */
#kirjoitus.kirjoitus-aktiivinen {
  border-right: 0.08em solid currentColor;   /* kursori */
  padding-right: 0.1em;
  animation: kursori 1s steps(1) infinite;
}

@keyframes kursori {
  50% {
    border-color: transparent;               /* kursori vilkkuu */
  }
}
```

Kursori on tehty `border-right`-reunuksella eikä erillisellä "|"-merkillä. Näin ruudunlukija ei lue kursoria tekstinä.

### JavaScript

Tallenna tiedostoon `script.js` ja liitä HTML:ään: `<script src="script.js" defer></script>`

```js
// ===== Kirjoituskone-efekti =====
const kohde = document.querySelector("#kirjoitus");

if (kohde) {
  const sanat = kohde.dataset.sanat.split(",").map((sana) => sana.trim());
  const vahennettyLiike = window.matchMedia("(prefers-reduced-motion: reduce)").matches;

  // Jos käyttäjä on pyytänyt vähemmän liikettä, sivulle jää pelkkä ensimmäinen sana
  if (!vahennettyLiike && sanat.length > 1) {
    const KIRJOITUSNOPEUS = 100;     // millisekuntia / kirjain
    const POISTONOPEUS = 50;         // millisekuntia / kirjain
    const TAUKO_VALMIINA = 1500;     // kauanko valmis sana näkyy
    const TAUKO_ENNEN_UUTTA = 400;   // tauko ennen seuraavan sanan alkua

    let sanaIndeksi = 0;             // monesko sana on vuorossa
    let merkkeja = 0;                // montako kirjainta näkyy juuri nyt
    let poistamassa = false;         // kirjoitetaanko vai pyyhitäänkö

    function askel() {
      const sana = sanat[sanaIndeksi];

      if (!poistamassa) {
        merkkeja++;
        kohde.textContent = sana.slice(0, merkkeja);

        if (merkkeja === sana.length) {
          poistamassa = true;                    // sana on valmis, odotetaan ja aletaan pyyhkiä
          setTimeout(askel, TAUKO_VALMIINA);
          return;
        }
        setTimeout(askel, KIRJOITUSNOPEUS);
      } else {
        merkkeja--;
        kohde.textContent = sana.slice(0, merkkeja);

        if (merkkeja === 0) {
          poistamassa = false;                   // sana on pyyhitty, siirrytään seuraavaan
          sanaIndeksi = (sanaIndeksi + 1) % sanat.length;
          setTimeout(askel, TAUKO_ENNEN_UUTTA);
          return;
        }
        setTimeout(askel, POISTONOPEUS);
      }
    }

    kohde.classList.add("kirjoitus-aktiivinen");
    kohde.textContent = "";
    askel();
  }
}
```

### Miten koodi toimii?

| Osa | Selitys |
|---|---|
| `data-sanat` ja `dataset.sanat` | HTML:ään kirjoitettu tieto luetaan JavaScriptissä. Sanat voi vaihtaa muokkaamatta JS-koodia. |
| `split(",")` ja `map(...trim())` | Pilkottaa tekstin taulukoksi ja poistaa ylimääräiset välilyönnit |
| `sana.slice(0, merkkeja)` | Ottaa sanasta ensimmäiset `merkkeja` kirjainta. Kun luku kasvaa, kirjaimia näkyy enemmän, ja kun se pienenee, ne katoavat. |
| `poistamassa` | Totuusarvo, joka kertoo, kirjoitetaanko vai pyyhitäänkö. Yksi funktio hoitaa molemmat. |
| `setTimeout(askel, ms)` | Kutsuu funktiota uudestaan annetun ajan kuluttua. Näin syntyy hidas, askeleittain etenevä liike. |
| `(sanaIndeksi + 1) % sanat.length` | Siirtyy seuraavaan sanaan ja palaa viimeisen jälkeen ensimmäiseen. Jäännösoperaattori `%` pitää luvun taulukon rajoissa. |
| `matchMedia("(prefers-reduced-motion: reduce)")` | Tarkistaa, onko käyttäjä pyytänyt vähemmän liikettä (kappale `prefers-reduced-motion`) |

### Muokkaa ja kokeile

- Vaihda sanat `data-sanat`-attribuutissa.
- Muuta nopeuksia ylhäällä olevista vakioista. Pienempi luku tarkoittaa nopeampaa liikettä.
- Kokeile pitkää ja lyhyttä sanaa. Miten ajoitus tuntuu?
- **Haaste:** tee kirjoitusnopeudesta hieman satunnainen, jolloin efekti tuntuu inhimillisemmältä. Vinkki: `KIRJOITUSNOPEUS + Math.random() * 60`.
- **Haaste:** tee efekti, joka kirjoittaa sanat vain kerran eikä toista niitä loputtomasti.
- **Haaste:** pyyhi vain sanan loppuosa, jos seuraava sana alkaa samoilla kirjaimilla.

### Yksinkertaisempi versio: pelkkä CSS (yksi lause, ei pyyhkimistä)

Jos riittää, että yksi lause kirjoitetaan kerran, JavaScriptiä ei tarvita:

```html
<p class="kirjoituskone">Hei maailma!</p>
```

```css
.kirjoituskone {
  font-family: monospace;        /* tasalevyinen fontti, jotta ch-yksikkö täsmää */
  width: 12ch;                   /* lauseen merkkien määrä: "Hei maailma!" = 12 */
  overflow: hidden;
  white-space: nowrap;
  border-right: 0.1em solid currentColor;
  animation:
    kirjoita 2s steps(12) 1 both,
    kursori 1s steps(1) infinite;
}

@keyframes kirjoita {
  from { width: 0; }
  to   { width: 12ch; }
}

@keyframes kursori {
  50% { border-color: transparent; }
}
```

- `ch` on yhden merkin leveys, joten luku `12` pitää vastata lauseen pituutta. Jos vaihdat tekstin, muuta myös numerot (`12ch` ja `steps(12)`).
- `steps(12)` saa leveyden kasvamaan 12 portaassa sulavan liukumisen sijaan.
- Tämä toimii vain tasalevyisellä fontilla (`monospace`) ja vain yhdelle rivillä olevalle tekstille.
- Lisää tähän ja kappaleeseen ylempänä myös `prefers-reduced-motion`-lohko (ks. kappale 10).

### Saavutettavuus ja hyvät käytännöt

- **Efekti on koriste, ei tiedon kantaja.** Kirjoita tärkeät asiat (kuka olet, mitä sivu käsittelee) myös tavalliseen tekstiin muualle sivulle. Ruudunlukija lukee sen, mikä sattuu olemaan elementissä latautumishetkellä, ja jatkuvasti muuttuva teksti voi olla hankalaa seurata.
- **Älä käytä efektiä pitkissä teksteissä.** Lukija ei voi lukea omaan tahtiinsa, jos teksti ilmestyy hitaasti.
- **Pidä vaihtuvat sanat lyhyinä.** Muutaman sekunnin odotus per sana on pitkä aika.
- **Kunnioita `prefers-reduced-motion`-asetusta.** Esimerkissä efekti jää pois ja ensimmäinen sana näkyy tavallisena tekstinä.
- **Vältä emojeja ja erikoismerkkejä sanoissa.** `slice` leikkaa tekstin merkki kerrallaan, ja jotkin emojit koostuvat useista osista. Ne voivat näkyä rikkinäisinä kirjoituksen aikana.
- **Älä aseta efektiä pääotsikkoon tai ainoaan sivun kuvaukseen**, jos haluat sivun löytyvän hakukoneilla tai ymmärrettävän ilman JavaScriptiä.

### Valmis kirjasto (valinnainen)

Samanlaisen efektin tekee valmis kirjasto [Typed.js](https://github.com/mattboldt/typed.js/). Oman koodin kirjoittaminen on silti hyvä harjoitus, ja se on kevyempi kuin ulkopuolisen kirjaston lisääminen sivulle. Jos käytät ulkopuolista kirjastoa, lataa se luotettavasta lähteestä ja tarkista, mitä koodia sivullesi tulee. Ulkoisten kirjastojen käyttöön suositellaan kuitenkin edistyksellisempiä työkaluja kuten NPM pakettihallintaa ym. jotka ovat laajempien full stack -kurssien sisältöä.
 
## 8. Himmennetty ja läpikuultava ylätunniste
 
Läpikuultava, taustaa sumentava valikko on moderni tehoste. Se perustuu `backdrop-filter`-ominaisuuteen, joka sumentaa sen takana olevaa sisältöä. Esimerkkikuva on taas pakattu GIF, jonka takia sumennus näyttää hieman oudolta. Selaimessa sumennus toimii ihan normaalisti.
 
![Sumennuksen demonstraatio.](https://github.com/esalho/WebResources/blob/a60949c4454aae7aa741be29087371963a5cb176/img/web-08.gif)
 
Lohko toimii kappaleen 1 `.ylapalkki`-valikon kanssa. Lisää tämä sen jälkeen:
 
```css
/* ===== Läpikuultava ylätunniste ===== */
.ylapalkki {
  background-color: rgba(255, 255, 255, 0.85);
  -webkit-backdrop-filter: blur(8px);
  backdrop-filter: blur(8px);
}
```
 
- `rgba(255, 255, 255, 0.85)` on valkoinen väri, joka on 85 % peittävä. Viimeinen luku (`0.85`) on läpinäkyvyys.
- `backdrop-filter` on uudehko ominaisuus, ja Safarissa on aiemmin tarvittu `-webkit-`etuliite. Siksi se on mukana.
- Jos selain ei tue ominaisuutta, valikko näkyy silti lähes valkoisena, joten sivu pysyy käyttökelpoisena.
- Varmista, että teksti erottuu selvästi myös silloin, kun valikon takana on kirjava sisältö. Pidä taustan peittävyys korkeana (0.8 tai yli).
---
 
## 9. Bonus: sisällön paljastus vierittäessä (vähän JavaScriptiä)
 
Sisältö ilmestyy sulavasti, kun se tulee näkyviin vierittäessä. Tämä vaatii vähän JavaScriptiä (JavaScript-ohje, kappale 9 ja 10).
 
> TODO!! **KUVAKAAPPAUS 9:** Sivu vieritettynä niin, että osa korteista on jo näkyvissä ja osa vielä piilossa.
 
### HTML
 
Lisää luokka `paljastuu` elementteihin, jotka haluat tuoda näkyviin vierittäessä:
 
```html
<section class="paljastuu">
  <h2>Otsikko</h2>
  <p>Teksti, joka ilmestyy vierittäessä.</p>
</section>
```
 
### CSS
 
```css
/* ===== Paljastus vierittäessä ===== */
.js .paljastuu {
  opacity: 0;
  transform: translateY(1.5rem);
  transition: opacity 0.6s ease, transform 0.6s ease;
}
 
.js .paljastuu.nakyy {
  opacity: 1;
  transform: none;
}
```
 
### JavaScript
 
Tallenna tiedostoon `script.js` ja liitä se HTML:ään: `<script src="script.js" defer></script>`
 
```js
// Merkitään, että JavaScript toimii. Ilman tätä sisältö pysyy näkyvissä.
document.documentElement.classList.add("js");
 
const kohteet = document.querySelectorAll(".paljastuu");
 
if ("IntersectionObserver" in window) {
  const tarkkailija = new IntersectionObserver((merkinnat) => {
    merkinnat.forEach((merkinta) => {
      if (merkinta.isIntersecting) {
        merkinta.target.classList.add("nakyy");
        tarkkailija.unobserve(merkinta.target);   // ei seurata enää
      }
    });
  }, { threshold: 0.15 });                         // 15 % elementistä näkyvissä
 
  kohteet.forEach((kohde) => tarkkailija.observe(kohde));
} else {
  // Vanha selain: näytetään kaikki heti
  kohteet.forEach((kohde) => kohde.classList.add("nakyy"));
}
```
 
### Selitykset
 
- Luokka `js` lisätään `html`-elementtiin vasta, kun JavaScript toimii. Piilotus tehdään vain silloin, joten sisältö ei jää piiloon, jos skripti ei lataudu. Tämä on tärkeä periaate: **älä piilota sisältöä JavaScriptin taakse**.
- `IntersectionObserver` seuraa, tuleeko elementti näkyviin ruudulla. Se on tehokkaampi kuin vieritystapahtuman jatkuva kuuntelu.
- Kun elementti on tullut näkyviin, `nakyy`-luokka lisätään ja CSS:n `transition` hoitaa sulavan ilmestymisen.
---
 
## 10. Liikeherkkyys: `prefers-reduced-motion`
 
Joillekin käyttäjille liikkuva sisältö aiheuttaa pahoinvointia tai häiritsee keskittymistä. Käyttöjärjestelmän asetuksista voi pyytää vähemmän liikettä, ja CSS voi lukea tämän asetuksen.
 
**Lisää tämä lohko aina viimeiseksi CSS-tiedostoosi, kun käytät animaatioita tai siirtymiä.**
 
```css
/* ===== Vähennetty liike ===== */
@media (prefers-reduced-motion: reduce) {
  html {
    scroll-behavior: auto;
  }
 
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
 
  .js .paljastuu {
    opacity: 1;
    transform: none;
  }
}
```
 
Lohko poistaa käytännössä kaikki animaatiot ja siirtymät niiltä käyttäjiltä, jotka ovat pyytäneet vähemmän liikettä, ja näyttää sisällön heti.
 
**Kokeile:**
- Windows: Asetukset → Helppokäyttöisyys → Visuaaliset tehosteet → **Animaatiotehosteet** pois päältä
- macOS: Järjestelmäasetukset → Saavutettavuus → Näyttö → **Vähennä liikettä**
- Selaimen kehittäjätyökaluilla voi myös simuloida asetusta: Chromessa `F12` → `Ctrl + Shift + P` → kirjoita "reduced motion" ja valitse **Emulate CSS prefers-reduced-motion**.
---
 
## 11. Mitä ei kannata tehdä
 
| Älä tee näin | Miksi | Tee sen sijaan |
|---|---|---|
| Teksti kuvan päälle ilman tummennusta | Teksti ei erotu, kontrasti heikko | Lisää tumma gradientti tai peittokerros |
| Valtava hero-kuva (useita megatavuja) | Sivu latautuu hitaasti, erityisesti puhelimella | Pienennä kuva (alle ~300 kt) ja käytä JPG- tai WebP-muotoa |
| Tärkeä teksti osana kuvaa | Ei skaalaudu, ruudunlukija ei lue | Käytä HTML-tekstiä |
| Animaatio jatkuvasti (`infinite`) kaikkialla | Häiritsee ja väsyttää | Käytä harkiten ja hitaasti, tai rajaa toistot |
| Vilkkuvat tai nopeasti välähtävät efektit | Voivat aiheuttaa kohtauksia | Pidä liike rauhallisena |
| Liian monta efektiä samalla sivulla | Sivu näyttää sekavalta | Valitse 1–2 tehostetta |
| Animoi `width`, `height`, `top` tai `margin` | Nykivä, raskas | Käytä `transform` ja `opacity` |
| `transition: all` | Odottamattomat tehosteet | Luettele ominaisuudet erikseen |
| Hover-tila ainoana tapana näyttää tietoa | Ei toimi kosketuksella eikä näppäimistöllä | Tee sama `:focus`- ja `:focus-within`-tiloille tai näytä tieto aina |
| Hyvin tumma tai värikäs gradientti ilman kontrastin tarkistusta | Teksti vaikea lukea | Tarkista kontrasti koko gradientin alueelta |
| Iso kiinnittyvä valikko puhelimella | Peittää suuren osan näytöstä | Kiinnitä vain leveillä näytöillä tai tee siitä pienempi |
| `background-attachment: fixed` (parallax) kaikkialla | Toimii huonosti monella mobiililaitteella | Jätä pois tai testaa huolellisesti |
| Sisällön piilottaminen JavaScriptin taakse | Sisältö ei näy, jos skripti ei lataudu | Piilota vain, kun JavaScript on toiminnassa (ks. kappale 8) |
 
---
 
## 12. Pikataulukko
 
| Tarkoitus | CSS |
|---|---|
| Kiinnittyvä elementti | `position: sticky; top: 0; z-index: 100;` |
| Sulava vieritys | `html { scroll-behavior: smooth; }` |
| Lineaarinen gradientti | `background-image: linear-gradient(135deg, #0b57d0, #5b21b6);` |
| Säteittäinen gradientti | `background-image: radial-gradient(circle at top left, #dbeafe, #fff);` |
| Taustakuva täyttää alueen | `background-size: cover; background-position: center;` |
| Tummennus kuvan päälle | `background-image: linear-gradient(rgba(0,0,0,.5), rgba(0,0,0,.5)), url("...");` |
| Läpinäkyvä väri | `rgba(255, 255, 255, 0.85)` |
| Sumea tausta | `backdrop-filter: blur(8px);` |
| Siirtymä | `transition: transform 0.2s ease;` |
| Nosto hoverilla | `:hover { transform: translateY(-4px); }` |
| Animaatio | `animation: nouse 0.8s ease-out both;` |
| Avainkuvat | `@keyframes nouse { from { ... } to { ... } }` |
| Viive animaatiolle | `animation-delay: 0.2s;` |
| Vähennä liikettä | `@media (prefers-reduced-motion: reduce) { ... }` |
 
## 13. Lisätietoa
 
- [MDN: CSS-gradientit](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_images/Using_CSS_gradients)
- [MDN: CSS-animaatiot](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_animations/Using_CSS_animations)
- [MDN: CSS-siirtymät (transitions)](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_transitions/Using_CSS_transitions)
- [MDN: position: sticky](https://developer.mozilla.org/en-US/docs/Web/CSS/position)
- [Easings.net](https://easings.net/): nopeuskäyrien esimerkkejä
- [CSS Gradient](https://cssgradient.io/): gradienttigeneraattori
- [Can I use](https://caniuse.com/): tarkista selaintuki ominaisuudelle
- [Squoosh](https://squoosh.app/): kuvien pakkaus selaimessa
- [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/): kontrastin tarkistus

## Lopuksi
 
Kaikkea ei tarvitse käyttää, ja kaikkea ei tarvitse ymmärtää heti. Hyvä tapa oppia on **ottaa yksi lohko, kokeilla sitä ja muuttaa arvoja**: mitä tapahtuu, jos nopeutta, väriä tai kokoa muuttaa? Kun jokin lohko toimii omalla sivullasi, katso rivi riviltä, mikä rivi tekee mitäkin, ja etsi tarvittaessa lisätietoa MDN:stä.
 
Näyttävä sivu ei ole sama asia kuin hyvä sivu. Hyvä sivu on selkeä, nopea ja kaikkien käytettävissä, ja tehosteet ovat vain mauste.