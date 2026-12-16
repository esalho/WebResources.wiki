# Hugo
 
Tällä sivulla tutustut **Hugoon**, joka on toisenlainen tapa tehdä verkkosivuja kuin WordPress. Näillä ohjeilla pääset alkuun ja kenties innostut uudesta tavasta toteuttaa stattisia sivustoja (HTML:n ja CSS:n opiskelu ei kuitenkaan ollut turhaa) jos asiakas haluaa kevyet sivut joita pystyy päivittämään hieman helpommin kuin kirjoittamalla suoraan koodia.
 
## Mikä Hugo on?
 
Hugo on **staattisen sivuston generaattori** (static site generator).
 
| | WordPress | Hugo |
|---|---|---|
| Missä sisältö on? | Tietokannassa | Tekstitiedostoina (Markdown) |
| Milloin HTML-sivu syntyy? | Joka kerta, kun joku avaa sivun (PHP hakee tiedot tietokannasta) | Kerran, kun ajat komennon `hugo` |
| Mitä palvelimelle laitetaan? | PHP, tietokanta ja WordPress | Pelkät valmiit HTML-, CSS- ja kuvatiedostot |
| Miten sisältöä muokataan? | Hallintapaneelista selaimessa | Koodieditorissa (esim. VS Code) |
 
Hugo siis kirjoittaa sinun puolestasi HTML-sivut valmiiksi. Siksi Hugo-sivut ovat nopeita ja turvallisia: palvelimella ei ole mitään, mitä voisi murtaa tai mikä pitäisi päivittää.
 
---
 
## 1. Asenna Git ja Hugo
 
Tee tämä **virtuaalikoneessa**, koska koulun koneelle ei voi asentaa ohjelmia.
 
Avaa **PowerShell** ja aja:
 
```powershell
winget install -e --id Git.Git
winget install -e --id Hugo.Hugo
```
 
**Sulje PowerShell ja avaa se uudelleen**, jotta uudet komennot löytyvät.
 
Tarkista, että asennus onnistui:
 
```powershell
hugo version
git --version
```
 
Jos molemmat tulostavat versionumeron, olet valmis.
 
> 💡 Jos PowerShell sanoo, ettei `winget`-komentoa löydy, katso alta kohta **Jos winget puuttuu**.
 
### Jos winget puuttuu
 
**Kokeile ensin tätä.** Uudessa tai juuri palautetussa koneessa winget ei välttämättä ole vielä ehtinyt käyttöön. Aja PowerShellissä:
 
```powershell
Add-AppxPackage -RegisterByFamilyName -MainPackage Microsoft.DesktopAppInstaller_8wekyb3d8bbwe
```
 
Sulje PowerShell, avaa se uudelleen ja kokeile `winget --version`. Jos komento toimii nyt, jatka kohdasta 1.
 
**Jos winget ei vieläkään toimi, asenna ohjelmat käsin:**
 
*Git:*
1. Mene osoitteeseen [git-scm.com/downloads/win](https://git-scm.com/downloads/win) ja lataa asennusohjelma (64-bit).
2. Asenna oletusasetuksilla, eli paina vain *Next* loppuun asti.
 
*Hugo:*
1. Mene osoitteeseen [github.com/gohugoio/hugo/releases](https://github.com/gohugoio/hugo/releases).
2. Avaa uusimman version kohdalta **Assets** ja lataa tiedosto, jonka nimi on muotoa `hugo_X.XXX.X_windows-amd64.zip`. Älä valitse tiedostoja, joiden nimessä lukee `arm64` tai `deploy`.
3. Luo kotikansioosi kansio `Hugo` (esim. `C:\Users\omanimi\Hugo`) ja pura zip-tiedosto sinne. Kansiossa pitää nyt olla tiedosto `hugo.exe`.
4. Lisää kansio PATH-muuttujaan, jotta Windows löytää `hugo`-komennon. Aja PowerShellissä:
 
```powershell
[Environment]::SetEnvironmentVariable("Path", [Environment]::GetEnvironmentVariable("Path", "User") + ";$HOME\Hugo", "User")
```
 
5. Sulje PowerShell, avaa se uudelleen ja tarkista asennus komennoilla `hugo version` ja `git --version`.
 
> 💡 **Mikä PATH on?** Se on lista kansioista, joista Windows etsii ohjelmia, kun kirjoitat komennon. Kun lisäät Hugo-kansion listaan, `hugo` toimii missä tahansa kansiossa.
 
---
 
## 2. Luo sivusto
 
```powershell
cd ~\Documents
hugo new site omasivu
cd omasivu
git init
git submodule add https://github.com/theNewDynamic/gohugo-theme-ananke.git themes/ananke
```
 
Mitä tapahtui?
 
- `hugo new site omasivu` loi kansion `omasivu` ja Hugon tarvitsemat alikansiot.
- `git submodule add ...` latasi valmiin teeman (Ananke) kansioon `themes/ananke`.
 
### Sivuston kansiorakenne
 
```
omasivu/
├── archetypes/   ← pohjat uusille postauksille
├── content/      ← SINUN SISÄLTÖSI (postaukset ja sivut)
├── static/       ← kuvat ja muut tiedostot sellaisenaan
├── themes/       ← teemat
└── hugo.toml     ← sivuston asetukset
```
 
---
 
## 3. Ota teema käyttöön
 
Avaa kansio VS Codessa:
 
```powershell
code .
```
 
Avaa tiedosto `hugo.toml` ja muokkaa se tällaiseksi:
 
```toml
baseURL = 'https://example.org/'
languageCode = 'fi'
title = 'Minun sivuni'
theme = 'ananke'
```
 
Vaihda `title` omaksi otsikoksesi ja tallenna.
 
---
 
## 4. Käynnistä esikatselu
 
```powershell
hugo server -D
```
 
Avaa selaimessa **http://localhost:1313**.
 
- Jätä PowerShell-ikkuna auki. Palvelin pyörii niin kauan kuin ikkuna on auki.
- Kun tallennat tiedoston, sivu päivittyy selaimessa automaattisesti.
- Palvelin pysähtyy näppäinyhdistelmällä **Ctrl + C**.
- `-D` tarkoittaa, että myös luonnokset (drafts) näytetään.
 
> 💡 Avaa toinen PowerShell-ikkuna komentoja varten, jotta palvelin saa pyöriä ensimmäisessä.
 
---
 
## 5. Kirjoita ensimmäinen postaus
 
Luo uusi postaus:
 
```powershell
hugo new content posts/eka-postaus.md
```
 
Hugo loi tiedoston `content/posts/eka-postaus.md`. Avaa se VS Codessa. Se näyttää suunnilleen tältä:
 
```toml
+++
date = '2026-12-16T18:50:00+02:00'
draft = true
title = 'Eka Postaus'
+++
```
 
Plussien `+++` välissä on **front matter** eli postauksen tiedot. Plussien **alle** kirjoitetaan itse teksti Markdownina.
 
### Esimerkkipostaus
 
Korvaa tiedoston sisältö tällä ja tallenna:
 
````markdown
+++
title = 'Ensimmäinen postaukseni'
date = '2026-12-16T18:50:00+02:00'
draft = false
tags = ['hugo', 'harjoitus']
description = 'Kokeilen, miten Hugolla kirjoitetaan postauksia.'
+++
 
Tämä on ensimmäinen Hugolla tehty postaukseni. Kirjoitin sen Markdownilla,
ja Hugo teki siitä HTML-sivun.
 
## Mitä opin tänään
 
- Hugo on staattisen sivuston generaattori
- Postaukset kirjoitetaan **Markdownilla**
- Sivu päivittyy, kun tallennan tiedoston
 
## Seuraavaksi aion
 
1. Kirjoittaa lisää postauksia
2. Lisätä postaukseen kuvan
3. Kokeilla toista teemaa
 
Lisää tietoa löytyy [Hugon kotisivulta](https://gohugo.io).
 
> Tämä on lainaus. Sen saa aikaan rivin alussa olevalla >-merkillä.
 
Tässä on pieni pätkä koodia:
 
```html
<h1>Hei maailma!</h1>
```
````
 
Katso selaimesta, miltä postaus näyttää!
 
### Front matterin kentät
 
| Kenttä | Mitä tekee |
|---|---|
| `title` | Postauksen otsikko |
| `date` | Julkaisupäivä. Uusin postaus näkyy ensimmäisenä. |
| `draft` | `true` = luonnos, näkyy vain komennolla `hugo server -D`. `false` = julkaistu. |
| `tags` | Tunnisteet. Hugo tekee jokaiselle tunnisteelle oman sivun. |
| `description` | Lyhyt kuvaus postauksesta |
 
### Markdown-lunttilappu
 
| Kirjoitat | Tulos |
|---|---|
| `## Otsikko` | Väliotsikko (`<h2>`) |
| `**lihava**` | **lihava** |
| `*kursiivi*` | *kursiivi* |
| `- asia` | Luettelo |
| `1. asia` | Numeroitu lista |
| `[teksti](https://osoite.fi)` | Linkki |
| `![kuvaus](/kuvat/kuva.jpg)` | Kuva |
| `` `koodi` `` | `koodi` |
 
Hauska detalji tähän väliin, mutta esimerkiksi nämä wiki-sivut on kirjoitettu markdown-muodossa. Myös tietoteknisten ihmisten suosiossa oleva Obsidian lukee markdownilla kirjoitettuja tiedostoja. Markdown ei ehkä vaikuta kauhean jännittävältä, mutta sen opettelu on hyödyllistä ja siihen törmää yllättävissä paikoissa.

---
 
## 6. Lisää uusi sivu
 
Postausten lisäksi sivustolla on usein **erillisiä sivuja**, kuten "Tietoa minusta" tai "Yhteystiedot".
 
| | Postaus | Sivu |
|---|---|---|
| Missä tiedosto on? | `content/posts/` | Suoraan `content/`-kansiossa |
| Näkyykö postauslistassa? | Kyllä | Ei |
| Esimerkki | Blogikirjoitus, uutinen | Tietoa, Yhteystiedot |
 
### Luo sivu
 
```powershell
hugo new content tietoa.md
```
 
Hugo loi tiedoston `content/tietoa.md`. Avaa se ja korvaa sisältö tällä:
 
```markdown
+++
title = 'Tietoa minusta'
draft = false
menus = 'main'
weight = 10
+++
 
Hei! Olen ensimmäisen vuoden opiskelija, ja tämä on harjoitussivustoni.
 
## Kiinnostuksen kohteet
 
- Pelit
- Verkkosivut
- Musiikki
```
 
Tallenna ja avaa selaimessa **http://localhost:1313/tietoa/**.
 
Uudet front matter -kentät:
 
| Kenttä | Mitä tekee |
|---|---|
| `menus = 'main'` | Lisää sivun sivuston päävalikkoon |
| `weight` | Valikon järjestys. Pienempi numero näkyy ensin. |
 
Sivun osoite tulee tiedoston nimestä: `tietoa.md` → `/tietoa/`. Käytä tiedostonimissä vain pieniä kirjaimia, numeroita ja väliviivoja (ei ääkkösiä tai välilyöntejä). Esimerkiksi `yhteystiedot.md` on hyvä nimi.
 
### Lisää valikkoon linkki postauksiin (vapaaehtoinen)
 
Postauslistalla ei ole omaa tiedostoa, joten sen saa valikkoon `hugo.toml`-tiedoston kautta. Lisää tiedoston loppuun:
 
```toml
[menus]
  [[menus.main]]
    name = 'Postaukset'
    pageRef = '/posts'
    weight = 5
```
 
Nyt valikossa näkyy ensin **Postaukset** (weight 5) ja sitten **Tietoa minusta** (weight 10).
 
---
 
## 7. Lisää kuva
 
1. Luo kansio `static/kuvat/`.
2. Laita sinne kuva, esim. `talvi.jpg`.
3. Lisää postaukseen rivi:
 
```markdown
![Lumista metsää](/kuvat/talvi.jpg)
```
 
Huomaa: polussa **ei** ole sanaa `static`, mutta alussa on `/`.
 
> 💡 Kirjoita hakasulkeisiin aina kuvaus siitä, mitä kuvassa on. Ruudunlukijaa käyttävä kuulee sen kuvan sijaan.
 
Ilmaisia kuvia löytyy esimerkiksi [Unsplashista](https://unsplash.com) ja [Pexelsistä](https://www.pexels.com).
 
---
 
## 8. Rakenna valmis sivusto
 
Pysäytä palvelin (**Ctrl + C**) ja aja:
 
```powershell
hugo
```
 
Sivustollesi ilmestyy kansio `public`. Avaa se Resurssienhallinnassa ja tutki:
 
- Löydätkö postauksesi HTML-tiedoston?
- Avaa `public/index.html` ja katso sen koodia VS Codessa.
 
**Tämä kansio on koko valmis sivusto.** Sen voisi kopioida mille tahansa verkkopalvelimelle sellaisenaan.
 
---
 
## Ongelmia?
 
| Ongelma | Ratkaisu |
|---|---|
| `winget`-komentoa ei löydy | Katso kohta [Jos winget puuttuu](#jos-winget-puuttuu) |
| `hugo`-komentoa ei löydy | Sulje PowerShell ja avaa se uudelleen. Jos asensit Hugon käsin, tarkista, että `hugo.exe` on kansiossa, jonka lisäsit PATH-muuttujaan. |
| Sivu on tyhjä | Tarkista, että `hugo.toml`-tiedostossa on rivi `theme = 'ananke'`. Jos `themes/ananke`-kansio on tyhjä, aja `git submodule update --init`. |
| Postaus ei näy | Onko `draft = true`? Onko `date` tulevaisuudessa? Hugo ei näytä tulevaisuuteen päivättyjä postauksia. |
| Punainen virheilmoitus | Lue virheilmoitus. Se kertoo tiedoston ja rivin. Usein front matterista puuttuu lainausmerkki tai `+++`-rivi. |
| Kuva ei näy | Onko polun alussa `/`? Onko kuva kansiossa `static/kuvat/`? Onko tiedostonimi kirjoitettu täsmälleen oikein? |
 
---
 
## Tehtävä
 
### Perustehtävä
 
Tee Hugo-sivusto aiheesta, joka kiinnostaa sinua (harrastus, peli, musiikki, lemmikki...). Kysy tarvittaessa tekoälyltä apua ja ehdotuksia kuinka voisit toteuttaa jonkin haluamasi ominaisuuden jos Hugon dokumentaatiota on vaikea lukea. Tarkoituksena on tutustua työkaluun, ei suinkaan oppia sen kaikkia ominaisuuksia yhden päivän aikana. Eli **kokeile** mitä Hugolla pystyy tehdä. Tämä saattaa olla hyödyllinen tietää tulevaisuudessa. Nyt ei myöskään ole kiire minnekään joten katsele rauhassa.
 
- [ ] Sivuston nimi (`title`) on vaihdettu
- [ ] Sivustolla on vähintään **3 postausta**
- [ ] Postauksissa on väliotsikoita, lista ja linkki
- [ ] Ainakin yhdessä postauksessa on **kuva**, jolla on kuvaus
- [ ] Postauksilla on **tunnisteita** (`tags`)
- [ ] Sivustolla on **Tietoa-sivu**, joka näkyy valikossa
- [ ] Olet ajanut komennon `hugo` ja tutkinut `public`-kansiota
 
### Lisähaasteet
 
Valitse yksi tai useampi:
 
1. **Luonnos:** Tee postaus, joka on luonnos. Käynnistä palvelin ilman `-D`-lippua. Näkyykö postaus?
2. **Valikko:** Lisää vielä yksi sivu (esim. Yhteystiedot) ja järjestä valikko `weight`-arvoilla haluamaasi järjestykseen.
3. **Toinen teema:** Etsi teema osoitteesta [themes.gohugo.io](https://themes.gohugo.io) ja ota se käyttöön. Lue teeman omat asennusohjeet!
4. **Oma tyyli:** Selvitä, miten Anaken värejä tai fonttia voi muuttaa omalla CSS:llä.
 
### Pohdi seuraavia kysymyksiä
 
1. Mikä oli Hugossa helpompaa kuin WordPressissä? Mikä vaikeampaa?
2. Miksi Hugo-sivustoa on vaikeampi hakkeroida kuin WordPress-sivustoa?
3. Asiakas A on kahvila, joka haluaa sivulle aukioloajat ja menun. Asiakas B haluaa verkkokaupan. Kummalle suosittelisit Hugoa ja kummalle WordPressiä? Miksi?
 
---
 
## Lisätietoa
 
- [Hugon dokumentaatio](https://gohugo.io/documentation/) (englanniksi)
- [Ananke-teeman ohjeet](https://github.com/theNewDynamic/gohugo-theme-ananke)
- [Markdown-opas (GitHub)](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)