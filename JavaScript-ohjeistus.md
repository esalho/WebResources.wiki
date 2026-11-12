# JavaScriptin perusteet

**Tämä sivu on vielä hieman kesken!**

Tämä sivu on lyhyt johdanto JavaScriptiin (JS) niille, joita ohjelmointi kiinnostaa. Esimerkit on valittu niin, että ne toimivat suoraan HTML- ja CSS-pohjan kanssa. Tarkemmat tiedot löytyvät dokumentaatiosta: [MDN Web Docs: JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript).
 
## 1. Mikä JavaScript on?
 
HTML tekee sivun rakenteen, CSS ulkoasun ja **JavaScript toiminnallisuuden**: napin painallukset, valikon avaamisen, lomakkeen tarkistuksen, sisällön muuttamisen ilman sivun lataamista uudelleen.
 
Toisin kuin HTML ja CSS, JavaScript on **ohjelmointikieli**: sillä voi tallentaa tietoa, tehdä päätöksiä, toistaa asioita ja laskea.
 
- Selain suorittaa JavaScriptin käyttäjän koneella (front end).
- Samaa kieltä voi käyttää myös palvelimella (back end), ks. kappale 13.
- JavaScript ja Java ovat kaksi eri kieltä. Nimi on vain historiallinen sattuma.
## 2. JavaScriptin liittäminen sivuun
 
Kirjoita koodi omaan tiedostoon (esim. `script.js`) ja liitä se HTML:ään:
 
```html
<head>
  <meta charset="UTF-8">
  <title>Sivu</title>
  <link rel="stylesheet" href="style.css">
  <script src="script.js" defer></script>
</head>
```
 
- `defer` tarkoittaa, että selain lataa skriptin taustalla ja suorittaa sen vasta, kun koko HTML on luettu. Silloin koodi löytää sivun elementit.
- Vaihtoehto: laita `<script src="script.js"></script>` juuri ennen `</body>`-tagia.
- Vältä koodin kirjoittamista suoraan HTML:n sekaan, kuten `<button onclick="...">`. Pidä HTML, CSS ja JS erillään.
## 3. Ensimmäinen koodi ja konsoli
 
Avaa selaimessa kehittäjätyökalut (F12) ja valitse **Console**-välilehti. Sinne voi tulostaa viestejä ja siellä näkyvät virheilmoitukset.
 
```js
console.log("Hei maailma!");
```
 
Kun jokin ei toimi, **katso ensin konsolista virheilmoitus**. Se kertoo yleensä tiedoston ja rivin, jossa vika on.
 
```js
// Tämä on yhden rivin kommentti
 
/* Tämä on
   usean rivin kommentti */
```
 
## 4. Muuttujat ja tietotyypit
 
Muuttuja on nimetty paikka, johon tieto tallennetaan.
 
```js
const nimi = "Aino";      // ei muutu myöhemmin
let pisteet = 0;          // voi muuttua
pisteet = pisteet + 10;   // nyt 10
```
 
- **`const`**: käytä oletuksena. Arvoa ei voi asettaa uudelleen.
- **`let`**: käytä, kun arvon pitää muuttua.
- **Älä käytä `var`-sanaa.** Se on vanhaa tyyliä ja toimii yllättävillä tavoilla.
- Muuttujien nimet kirjoitetaan yleensä muodossa `omaNimi` (camelCase), eikä niissä käytetä välilyöntejä.

| Tyyppi | Esimerkki | Selitys |
|---|---|---|
| Merkkijono (string) | `"Hei"`, `'Hei'` | Teksti |
| Luku (number) | `42`, `3.14` | Kokonais- ja desimaaliluvut (desimaalipiste, ei pilkku) |
| Totuusarvo (boolean) | `true`, `false` | Tosi tai epätosi |
| Taulukko (array) | `[1, 2, 3]` | Lista arvoista |
| Olio (object) | `{ nimi: "Aino" }` | Nimettyjä arvoja yhdessä |
| `null`, `undefined` | | Tyhjä arvo / arvoa ei ole asetettu |
 
### Merkkijonot ja template literal
 
Gravis-merkit (`` ` ``) mahdollistavat muuttujien liittämisen tekstiin:
 
```js
const nimi = "Aino";
const ika = 17;
 
console.log(`Hei ${nimi}, olet ${ika}-vuotias.`);
```
 
## 5. Operaattorit ja ehtolauseet
 
### Laskeminen ja vertailu
 
```js
5 + 3     // 8
5 - 3     // 2
5 * 3     // 15
5 / 2     // 2.5
5 % 2     // 1 (jakojäännös)
 
5 === 5       // true  (yhtä suuri)
5 !== 3       // true  (eri suuri)
5 > 3         // true
ika >= 18 && onTunnus    // JA: molempien pitää olla tosia
onJasen || onKoodi       // TAI: toisen tai molempien pitää olla tosia
!onKirjautunut           // EI: kääntää totuusarvon
```
 
**Käytä vertailuun aina `===` ja `!==`**, älä `==` tai `!=`. Kaksoismerkit muuttavat arvojen tyyppejä taustalla, ja se tuottaa yllättäviä tuloksia (esim. `0 == ""` on `true`).
 
### if / else
 
```js
const ika = 17;
 
if (ika >= 18) {
  console.log("Täysi-ikäinen");
} else if (ika >= 13) {
  console.log("Nuori");
} else {
  console.log("Lapsi");
}
```
 
## 6. Taulukot ja silmukat
 
```js
const hedelmat = ["omena", "banaani", "päärynä"];
 
console.log(hedelmat[0]);       // "omena" (laskenta alkaa nollasta!)
console.log(hedelmat.length);   // 3
 
hedelmat.push("kiivi");         // lisää loppuun
```
 
### Silmukat: toista asia jokaiselle alkiolle
 
```js
// for...of: helpoin tapa käydä taulukko läpi
for (const hedelma of hedelmat) {
  console.log(hedelma);
}
 
// Perinteinen for: kun tarvitaan laskuria
for (let i = 0; i < 5; i++) {
  console.log(`Kierros ${i}`);
}
```
 
## 7. Oliot
 
Olio kokoaa yhteen asiaan liittyvät tiedot:
 
```js
const kayttaja = {
  nimi: "Aino",
  ika: 17,
  harrastukset: ["piirtäminen", "ohjelmointi"]
};
 
console.log(kayttaja.nimi);          // "Aino"
console.log(kayttaja.harrastukset[1]);   // "ohjelmointi"
 
kayttaja.ika = 18;                   // arvon muuttaminen
```
 
## 8. Funktiot
 
Funktio on nimetty koodinpätkä, jonka voi suorittaa uudelleen aina tarvittaessa.
 
```js
function tervehdi(nimi) {
  return `Hei ${nimi}!`;
}
 
console.log(tervehdi("Aino"));   // "Hei Aino!"
```
 
**Nuolifunktio** on lyhyempi tapa kirjoittaa sama:
 
```js
const tervehdi = (nimi) => `Hei ${nimi}!`;
```
 
Molemmat ovat hyväksyttäviä. Funktiot ovat tärkeitä erityisesti **tapahtumankäsittelijöinä** (kappale 10).
 
## 9. DOM: sivun elementtien hallinta
 
**DOM** (Document Object Model) on selaimen sisäinen malli HTML-sivusta. JavaScriptilla voi hakea elementtejä, lukea niitä ja muuttaa niitä.
 
### Elementin hakeminen
 
```html
<h1 id="otsikko">Tervetuloa</h1>
<p class="ilmoitus">Tämä on ilmoitus.</p>
```
 
```js
// Hakee ensimmäisen osuman (käyttää samaa CSS-valitsinta kuin tyylitiedostossa)
const otsikko = document.querySelector("#otsikko");
const ilmoitus = document.querySelector(".ilmoitus");
 
// Hakee kaikki osumat
const kappaleet = document.querySelectorAll("p");
```
 
Valitsimet ovat samoja kuin CSS:ssä: `.luokka`, `#id`, `elementti`.
 
### Elementin muuttaminen
 
```js
// Tekstin vaihtaminen
otsikko.textContent = "Hei, maailma!";
 
// CSS-luokan lisääminen, poistaminen tai vaihtaminen
ilmoitus.classList.add("nakyva");
ilmoitus.classList.remove("nakyva");
ilmoitus.classList.toggle("nakyva");   // lisää jos ei ole, poistaa jos on
 
// Attribuutin muuttaminen
const kuva = document.querySelector("img");
kuva.setAttribute("alt", "Uusi kuvaus kuvasta");
```
 
**Hyvä tapa:** muuta ulkoasua lisäämällä tai poistamalla **CSS-luokka** (`classList`), ei kirjoittamalla tyylejä suoraan JavaScriptiin. Silloin ulkoasu pysyy CSS-tiedostossa.
 
### Uuden elementin luominen
 
```js
const lista = document.querySelector("#tehtavalista");
 
const uusi = document.createElement("li");
uusi.textContent = "Uusi tehtävä";
lista.append(uusi);
```
 
### Huomaa: `textContent` vs. `innerHTML`
 
```js
elementti.textContent = kayttajanSyote;   // turvallinen: teksti pysyy tekstinä
elementti.innerHTML = kayttajanSyote;     // vaarallinen!
```
 
`innerHTML` tulkitsee annetun merkkijonon HTML:nä. Jos siihen laitetaan käyttäjän kirjoittamaa tekstiä (lomake, kommentti, hakukenttä), joku voi syöttää mukaan `<script>`-koodia tai muuta haitallista HTML:ää. Tätä kutsutaan **XSS-hyökkäykseksi** (cross-site scripting). **Käytä `textContent`-ominaisuutta aina, kun näytät muuta kuin omaa luotettavaa sisältöäsi.**
 
## 10. Tapahtumat
 
Tapahtuma tarkoittaa jotain, mitä käyttäjä tekee: klikkaa, kirjoittaa, lähettää lomakkeen tai painaa näppäintä. `addEventListener` kertoo selaimelle, mitä funktiota kutsutaan, kun tapahtuma tapahtuu.
 
```html
<button id="nappi">Paina minua</button>
<p id="viesti"></p>
```
 
```js
const nappi = document.querySelector("#nappi");
const viesti = document.querySelector("#viesti");
 
nappi.addEventListener("click", () => {
  viesti.textContent = "Kiitos painalluksesta!";
});
```
 
Yleisiä tapahtumia: `click`, `submit` (lomake), `input` (kentän sisältö muuttuu), `keydown`, `change`, `DOMContentLoaded`.
 
## 11. Käytännön esimerkit sivupohjaan
 
Nämä toimivat sellaisenaan perussivupohjan kanssa. Kopioi ja muokkaa.
 
### a) Mobiilivalikon avaus ja sulku
 
**HTML:**
 
```html
<header>
  <button id="valikko-nappi" aria-expanded="false" aria-controls="paavalikko">
    Valikko
  </button>
  <nav id="paavalikko" class="piilossa">
    <ul>
      <li><a href="index.html">Etusivu</a></li>
      <li><a href="tietoa.html">Tietoa</a></li>
      <li><a href="yhteys.html">Yhteystiedot</a></li>
    </ul>
  </nav>
</header>
```
 
**CSS:**
 
```css
.piilossa {
  display: none;
}
```
 
**JavaScript:**
 
```js
const valikkoNappi = document.querySelector("#valikko-nappi");
const valikko = document.querySelector("#paavalikko");
 
valikkoNappi.addEventListener("click", () => {
  const onAuki = valikko.classList.toggle("piilossa") === false;
  valikkoNappi.setAttribute("aria-expanded", String(onAuki));
});
```
 
Huomioita:
- Nappi on oikea `<button>`, joten se toimii näppäimistöllä (`Tab` + `Enter`) automaattisesti.
- `aria-expanded` kertoo ruudunlukijalle, onko valikko auki vai kiinni.
- Ulkoasu pysyy CSS:ssä: JavaScript vain vaihtaa luokkaa.
### b) Tumma/vaalea teema, joka muistetaan
 
```css
:root {
  --tausta: #ffffff;
  --teksti: #222222;
}
 
body.tumma {
  --tausta: #121212;
  --teksti: #eeeeee;
}
 
body {
  background-color: var(--tausta);
  color: var(--teksti);
}
```
 
```html
<button id="teema-nappi">Vaihda teemaa</button>
```
 
```js
const teemaNappi = document.querySelector("#teema-nappi");
 
// Palauta tallennettu valinta sivua ladattaessa
if (localStorage.getItem("teema") === "tumma") {
  document.body.classList.add("tumma");
}
 
teemaNappi.addEventListener("click", () => {
  const onTumma = document.body.classList.toggle("tumma");
  localStorage.setItem("teema", onTumma ? "tumma" : "vaalea");
});
```
 
`localStorage` tallentaa tietoa selaimeen niin, että se säilyy sivun uudelleenlatauksen yli. **Älä tallenna sinne salasanoja tai muuta arkaluonteista tietoa**, koska kuka tahansa laitteen käyttäjä ja sivulla toimiva skripti voi lukea sen.
 
### c) Lomakkeen tarkistus ennen lähettämistä
 
```html
<form id="lomake" novalidate>
  <label for="sahkoposti">Sähköposti</label>
  <input type="email" id="sahkoposti" name="sahkoposti" required>
  <p id="virhe" role="alert"></p>
  <button type="submit">Lähetä</button>
</form>
```
 
```js
const lomake = document.querySelector("#lomake");
const kentta = document.querySelector("#sahkoposti");
const virhe = document.querySelector("#virhe");
 
lomake.addEventListener("submit", (tapahtuma) => {
  if (!kentta.checkValidity()) {
    tapahtuma.preventDefault();   // estää lomakkeen lähetyksen
    virhe.textContent = "Kirjoita kelvollinen sähköpostiosoite.";
    kentta.focus();               // siirtää kohdistuksen virheelliseen kenttään
  } else {
    virhe.textContent = "";
  }
});
```
 
Huomioita:
- Selaimen oma `checkValidity()` käyttää HTML:n `type="email"` ja `required` -tietoja, joten sääntöjä ei tarvitse kirjoittaa kahteen kertaan.
- `role="alert"` saa ruudunlukijan lukemaan virheilmoituksen heti, kun teksti ilmestyy.
- **Selaimessa tehtävä tarkistus on vain käyttäjän avuksi.** Sen voi ohittaa helposti, joten jos lomake lähettää tietoja palvelimelle, **tiedot on tarkistettava aina myös palvelimella**.
### d) Yksinkertainen laskuri
 
```html
<p>Painalluksia: <span id="maara">0</span></p>
<button id="lisaa">Lisää</button>
```
 
```js
let maara = 0;
const maaraTeksti = document.querySelector("#maara");
 
document.querySelector("#lisaa").addEventListener("click", () => {
  maara++;
  maaraTeksti.textContent = maara;
});
```
 
### e) Aktiivisen vuosiluvun näyttö alatunnisteessa
 
```html
<footer>&copy; <span id="vuosi"></span> Sivuston nimi</footer>
```
 
```js
document.querySelector("#vuosi").textContent = new Date().getFullYear();
```
 
## 12. Hyvät käytännöt ja mitä ei kannata tehdä
 
| Tee näin | Älä tee näin |
|---|---|
| Käytä `const` ja `let` | Älä käytä `var` |
| Vertaile `===`-operaattorilla | Älä käytä `==` |
| Käytä `textContent`-ominaisuutta käyttäjän syötteelle | Älä liitä käyttäjän tekstiä `innerHTML`-ominaisuuteen (XSS-riski) |
| Käytä `addEventListener` | Älä kirjoita `onclick="..."` suoraan HTML:ään |
| Vaihda CSS-luokkia `classList`-ominaisuudella | Älä kirjoita tyylejä JS-koodiin (`element.style.color = ...`) ilman hyvää syytä |
| Käytä oikeaa `<button>`-elementtiä klikattaviin toimintoihin | Älä tee `div`-elementistä klikattavaa nappia (ei toimi näppäimistöllä eikä ruudunlukijalla) |
| Anna elementeille selkeät nimet (`valikkoNappi`) | Älä nimeä muuttujia `a`, `b`, `x1` |
| Kirjoita kommentti, kun koodin tarkoitus ei ole ilmeinen | Älä jätä `console.log`-rivejä valmiiseen sivuun |
| Tarkista konsolista virheet | Älä arvaa, mikä on rikki |
| Tarkista käyttäjän syöte palvelimella | Älä luota pelkkään selaimessa tehtyyn tarkistukseen |
| Varmista, että sivu toimii myös ilman JavaScriptiä perustoiminnoiltaan | Älä piilota koko sisältöä JS:n taakse |
| Älä käytä `alert()`-ikkunoita tavallisessa käyttöliittymässä | Ne keskeyttävät käyttäjän ja ovat huonoja saavutettavuuden kannalta |
| Käytä kirjastoja ja kooditaulukoita luotettavista lähteistä | Älä liitä koodia, jota et ymmärrä, tai käytä `eval()`-funktiota |
 
## 13. Mitä JavaScriptilla voi tehdä back endissä?
 
Selaimessa JavaScript hallitsee sivun käyttäytymistä. Sama kieli toimii myös palvelimella **Node.js**-ympäristössä, jolloin sillä voi tehdä esimerkiksi:
 
- **Verkkopalvelimia ja rajapintoja (API)**: käsitellä lomakkeiden tietoja, palvella sivuja ja data JSON-muodossa (kirjastoja esim. Express, Fastify)
- **Tietokantayhteyksiä**: tallentaa ja hakea tietoa esimerkiksi SQLitestä, MySQL:stä tai MongoDB:stä
- **Käyttäjätunnuksia ja kirjautumista**
- **Tiedostojen käsittelyä** palvelimella ja ajastettuja tehtäviä
- **Komentorivityökaluja ja automaatiota** (esim. koodin paketointityökalut)
- **Reaaliaikaisia sovelluksia**, kuten chatit (WebSocket)
Sama JavaScript-osaaminen siirtyy sellaisenaan: muuttujat, funktiot, oliot ja taulukot toimivat samoin. Erona on, että palvelimella ei ole `document`- tai `window`-oliota, koska siellä ei ole selainta.
 
JavaScriptiä käytetään myös muualla: mobiilisovellukset, työpöytäsovellukset (esim. Electron) ja pelit. **TypeScript** on JavaScriptin päälle rakennettu kieli, joka lisää tietotyypit ja tekee isojen projektien ylläpidosta helpompaa. Sitä kannattaa katsoa, kun perusteet ovat hallussa.
 
## 14. Pikataulukko
 
| Tarkoitus | JavaScript |
|---|---|
| Tulostus konsoliin | `console.log("teksti");` |
| Vakio | `const nimi = "Aino";` |
| Muuttuja | `let pisteet = 0;` |
| Teksti + muuttuja | `` `Hei ${nimi}` `` |
| Ehto | `if (ika >= 18) { ... } else { ... }` |
| Taulukko | `const lista = [1, 2, 3];` |
| Läpikäynti | `for (const alkio of lista) { ... }` |
| Olio | `const o = { nimi: "Aino" };` |
| Funktio | `function nimi() { ... }` tai `const nimi = () => { ... };` |
| Elementin haku | `document.querySelector(".luokka")` |
| Kaikkien elementtien haku | `document.querySelectorAll("p")` |
| Tekstin vaihto | `elementti.textContent = "Uusi";` |
| Luokan vaihto | `elementti.classList.toggle("nimi");` |
| Tapahtuma | `elementti.addEventListener("click", () => { ... });` |
| Tallennus selaimeen | `localStorage.setItem("avain", "arvo");` |
| Lukeminen selaimesta | `localStorage.getItem("avain");` |
 
## 15. Lisätietoa
 
- [MDN: JavaScript-oppimateriaali](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Scripting): perusteet askel askeleelta
- [MDN: JavaScript-viitteistö](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference): kaikki kielen osat
- [javascript.info](https://javascript.info/): selkeä ja kattava oppimateriaali
- [Node.js](https://nodejs.org/): JavaScript palvelimella
- [OWASP: XSS](https://owasp.org/www-community/attacks/xss/): lisätietoa XSS-hyökkäyksistä