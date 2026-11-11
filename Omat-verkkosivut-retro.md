# Jatkon jatko: retro- ja Web 2.0 -nostalgiaa

**Tämä(kin) sivu on vielä kesken.**

Ennen verkkosivuja tehtiin hauskuuden ja itseilmaisun vuoksi. Kuka tahansa pystyi liittämään omaan MySpace-profiiliinsa HTML:ää ja CSS:ää, ja jokainen sivu näytti erilaiselta: liikkuvaa tekstiä, välkkyviä kuvia, kimaltavia hiiren jälkiä ja värejä, joita ei kukaan ollut suunnitellut sopivaksi yhteen.
 
Tämä sivu on pieni katsaus tuohon aikaan. **Esimerkit ovat mukana huvin vuoksi.** Niitä saa kokeilla omalla hupisivulla, mutta niitä ei suositella oikeisiin, virallisiin projekteihin tai asiakastöihin. Syyt on selitetty kappaleessa (TODO: kappale).

## Henkilökohtaiset muistoni

Omat ensimmäiset sivuni ovat (onneksi) kadonneet internetin historiasta, mutta muistan hämärästi miltä ne näyttivät. Ilmainen FreeWebs (myöhemmin Webs) ei tarjonnut (muistaakseni) kuin mahdollisuuden käyttää HTML, CSS ja JavaScript -koodia ja sivutilaa oli niin vähän, että kuvat piti ladata toiseen palveluun, joka yleensä oli Photobucket. Lapsena tiedon hakeminen internetistä oli vaikeaa ja informaatio oli suurilta osin englanniksi. Oma koodausympäristö koostui FreeWebsin omasta editorista, joka toimi tietenkin selaimessa sekä Windowsin Notepadista. Vasta myöhemmin kokeilin Notepad++:aa sekä Adoben Dreamweaveria ja ostettuani ensimmäisen Macbookini vuonna 2013 käytin joitakin satunnaisia editoreja ja Atomia. Nykyään Visual Studio Code on omaan työskentelyyn sopivin editori.

Olin 15, kun ostin ensimmäisen oman domainin ja pääsin harjoittelemaan ohjelmointia PHP:lla ja asensin jossain välissä myös WordPressin. Tutustuin netissä muihin saman ikäisiin, jotka koodasivat huvikseen omia kotisivuja ja taideportfolioita. Kaipa siinä muodostui jonkinlainen yhteisö, joka hiipui nykyaikaisen sosiaalisen median noustua suosioon. Ehkä jokin osa minusta haluaa tuoda takaisin sen ajan, kun henkilökohtaisten kotisivujen askartelu oli yleinen harrastus. Ehkä tämä kurssi innostaa jotakuta kokeilemaan siipiään web designin ja verkko-ohjelmoinnin parissa.
 
## Hieman historiaa
 
Termi "Web 2.0" viittaa suunnilleen 2000-luvun puoliväliin, jolloin verkon sisältöä alettiin tehdä yhdessä: blogit, yhteisöpalvelut ja MySpace, jossa profiilin ulkoasua sai muokata omalla koodilla. Moni tehoste on vielä vanhempaa, 1990-luvun verkkoa (esimerkiksi GeoCities-kotisivut), mutta ne elivät mukana pitkään myös myöhemmillä sivuilla.
 
| Muistoissa | Mikä se oli |
|---|---|
| `<marquee>` | Ruudun poikki vierivä teksti. Yksi verkon tunnetuimmista tehosteista. |
| `<blink>` | Vilkkuva teksti. Alun perin Netscape-selaimen oma tagi. |
| Kävijälaskuri | "Olet kävijä numero 001337" |
| "Rakenteilla" -kyltti | Kuvake, jossa lukee *Under construction* |
| Vierasvihko | Sivulla oleva lomake, johon vierailijat kirjoittivat terveisiä |
| Taustamusiikki | Sivu soitti MIDI-musiikkia heti avautuessaan |
| "Parhaiten nähtävissä selaimella X" | Sivu näytti oikealta vain sille tehdyllä selaimella ja tietyllä näytön koolla |
| Kimalle-kursori | Hiiren perässä kulkeva tähtijälki |
| Tiilimäinen taustakuva | Pieni kuva toistuu koko sivun taustana |
| Heittovarjot tekstissä | Kaikki teksti kunnolla varjostettuna |
 
Kaikki tehosteet voi toteuttaa nykyisellä CSS:llä ja vähällä JavaScriptillä. Vanhat tagit (`<marquee>`, `<blink>`) ovat vanhentuneita (*deprecated*), eikä niitä kannata käyttää. Niiden sijaan käytetään CSS:ää.

## Näin käytät tätä sivua
 
Jokainen esimerkki on itsenäinen lohko (HTML, CSS ja tarvittaessa JS), jonka voi kopioida erikseen. Retrotyylit kannattaa pitää **erillään pääprojektista**, jotta oma oikea sivu pysyy siistinä:
 
```
projekti/
├── index.html
├── yhteys.html
├── retro.html          ← uusi hupisivu
├── css/
│   ├── style.css
│   └── retro.css       ← kaikki retrotyylit tänne
└── js/
    └── retro.js        ← retro-JavaScript tänne
```
 
### Pohja `retro.html`
 
```html
<!DOCTYPE html>
<html lang="fi">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Retro-nostalgiasivu</title>
  <link rel="stylesheet" href="css/style.css">
  <link rel="stylesheet" href="css/retro.css">
  <script src="js/retro.js" defer></script>
</head>
<body class="retro-sivu">
 
  <button type="button" id="tauko-nappi" class="nappi-90s">Pysäytä animaatiot</button>
 
  <main>
    <h1>Retro-nostalgiasivu</h1>
 
    <!-- Tähän kopioidaan esimerkkilohkoja yksi kerrallaan -->
 
  </main>
 
</body>
</html>
```
 
### Pohja `retro.css`
 
```css
/* ===== Retron perustyylit ===== */
.retro-sivu {
  background-color: #14001f;
  color: #ffffff;
  font-family: "Comic Sans MS", "Comic Sans", cursive;
}
 
/* Jokainen esimerkki sijoitetaan omaan laatikkoonsa */
.demo {
  margin-block: 1.5rem;
  padding: 1rem;
  background-color: #14001f;
  color: #ffffff;
  border: 2px dashed #ff69b4;
}
 
.demo h2 {
  margin-top: 0;
  font-size: 1rem;
  color: #ffd1e8;
}
```
 
Esimerkkien HTML kääritään laatikkoon `<section class="demo">...</section>`.
 
> TODO!! **KUVAKAAPPAUS 1:** Koko retro-sivu kokonaisuutena.
 
---
 
## 1. Ruudun halki vierivä teksti (marquee)
 
> TODO!! **KUVAKAAPPAUS 2:** Vierivä teksti kesken liikkeen.
 
### HTML
 
```html
<section class="demo">
  <div class="marquee">
    <span class="marquee-teksti">★ Tervetuloa kotisivulleni! ★ Kiitos kun kävit! ★ Jätä terveisiä! ★</span>
  </div>
</section>
```
 
### CSS
 
```css
/* ===== Marquee ===== */
.marquee {
  overflow: hidden;
  white-space: nowrap;
}
 
.marquee-teksti {
  display: inline-block;
  padding-left: 100%;                  /* teksti alkaa ruudun oikeasta reunasta */
  animation: marquee 12s linear infinite;
}
 
@keyframes marquee {
  from { transform: translateX(0); }
  to   { transform: translateX(-100%); }  /* siirtyy oman leveytensä verran vasemmalle */
}
 
/* Pysähtyy, kun hiiri tai näppäimistötarkennus on päällä */
.marquee:hover .marquee-teksti,
.marquee:focus-within .marquee-teksti {
  animation-play-state: paused;
}
```
 
### Miten tämä toimii?
 
- Teksti on `inline-block`-elementti, joka on aluksi työnnetty `padding-left: 100%` -arvolla ulos ruudun oikeasta reunasta.
- Animaatio siirtää elementtiä `-100%` vasemmalle eli sen oman leveyden verran. Leveyteen kuuluu tyhjä tila (padding) ja teksti, joten teksti kulkee koko ruudun läpi ja katoaa vasemmalle.
- `linear` pitää nopeuden tasaisena ja `infinite` toistaa loputtomiin.
- **Kokeile:** pienennä aikaa `12s` → `5s` ja katso mitä tapahtuu.
### Vanha tapa (älä käytä)
 
```html
<marquee>Tämä teksti vierii</marquee>
```
 
Tagi toimii yhä monissa selaimissa, mutta se on poistettu standardista, eikä sen toimintaan voi luottaa.
 
---