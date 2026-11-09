# Visual Studio Code ja GitHub-repositorion kloonaus
 
Tämä ohje kertoo, miten Visual Studio Code (VS Code) asennetaan, miten sen perustoiminnot löytyvät ja miten kurssin pohjatiedostot haetaan GitHubista omalle koneelle. Lisäosat ovat vapaaehtoisia, eikä kurssin tehtävien tekeminen vaadi niitä.
 
## 1. Mikä VS Code on?
 
Visual Studio Code on ilmainen **koodieditori**, jolla voi kirjoittaa HTML-, CSS-, JavaScript-, Python- ja monia muita ohjelmointikielten tiedostoja. Se värittää koodin, ehdottaa täydennyksiä, huomauttaa virheistä ja sisältää valmiina terminaalin ja Git-tuen.
 
VS Code on eri asia kuin **Visual Studio**. Visual Studio on isompi, raskaampi kehitysympäristö. Tällä kurssilla käytetään VS Codea.
 
## 2. Asennus
 
### a) Koulun kone: Software Center
 
1. Avaa **Software Center** (Käynnistä-valikosta hakusanalla "Software Center").
2. Etsi listasta **Visual Studio Code** ja valitse **Asenna** (Install).
3. Odota, että asennus valmistuu. Sen jälkeen VS Code löytyy Käynnistä-valikosta.

Koulun koneella asennus tehdään vain tätä kautta. Älä lataa asennusohjelmaa internetistä, koska sinulla ei yleensä ole oikeuksia asentaa ohjelmia muulla tavalla. Jos asennuksessa ilmenee ongelmia, ilmoita siitä opettajalle.
 
### b) Virtuaalikone
 
Virtuaalikoneessa asennus tehdään kuten tavallisella tietokoneella:
 
1. Mene osoitteeseen [code.visualstudio.com](https://code.visualstudio.com/) ja lataa virtuaalikoneen käyttöjärjestelmälle sopiva versio (Windows, macOS tai Linux).
2. Käynnistä asennusohjelma ja noudata ohjeita. Windowsissa oletusasetukset sopivat hyvin. Voit rastittaa myös **"Add to PATH"** ja **"Open with Code"** -valinnat, jotka helpottavat myöhemmin työskentelyä.
3. Linuxissa asennus onnistuu usein ladatulla `.deb`-paketilla (Debian, Ubuntu) tai `.rpm`-paketilla (Fedora). Tarkat ohjeet löytyvät [VS Coden Linux-asennussivulta](https://code.visualstudio.com/docs/setup/linux).
 
Kun VS Code avautuu ensimmäisen kerran, näet vasemmalla **sivupalkin** ja oikealla **muokkausalueen**.
 
### Projektin avaaminen
 
VS Codella ei kannata avata yksittäisiä tiedostoja, vaan koko **projektikansio**:
 
1. Valitse **File → Open Folder...** (Tiedosto → Avaa kansio).
2. Valitse projektin kansio.
3. Jos VS Code kysyy luotatko kansion tekijöihin (**Workspace Trust**), valitse **Yes, I trust the authors** vain, jos tiedät, mistä kansio on peräisin (esim. opettajan antama pohja tai oma projekti).
Kansion tiedostot näkyvät vasemmassa **Explorer**-paneelissa.
 
### Sivupalkin kuvakkeet
 
| Kuvake / paneeli | Käyttö |
|---|---|
| **Explorer** | Tiedostot ja kansiot |
| **Search** | Haku kaikista projektin tiedostoista |
| **Source Control** | Git: muutokset ja tallennus (commit) |
| **Run and Debug** | Ohjelman ajo ja virheiden etsintä |
| **Extensions** | Lisäosat (jos asennus on sallittu) |
 
### Hyödyllisiä pikanäppäimiä
 
| Pikanäppäin | Toiminto |
|---|---|
| `Ctrl + S` | Tallenna tiedosto |
| `Ctrl + P` | Avaa tiedosto nimen perusteella |
| `Ctrl + Shift + P` | **Komentopaletti**: kaikki VS Coden komennot hakukentästä |
| `Ctrl + ö` (englanninkielisellä näppäimistöllä `` Ctrl + ` ``) | Avaa tai sulje terminaali |
| `Ctrl + B` | Piilota tai näytä sivupalkki |
| `Ctrl + /` | Kommentoi rivi tai poista kommentti |
| `Alt + ↑` / `Alt + ↓` | Siirrä rivi ylös tai alas |
| `Shift + Alt + ↓` | Kopioi rivi alapuolelle |
| `Ctrl + D` | Valitse seuraava samanlainen sana |
| `Ctrl + F` | Hae tiedostosta |
| `Shift + Alt + F` | Muotoile tiedosto siististi |
 
Jos et muista pikanäppäintä, paina `Ctrl + Shift + P` ja kirjoita komennon nimi.
 
### Hyödyllisiä asetuksia
 
Avaa asetukset: **File → Preferences → Settings** (tai `Ctrl + ,`).
 
- **Auto Save**: hae asetuksista "auto save" ja valitse `afterDelay`. Tiedostot tallentuvat itsestään.
- **Word Wrap**: hae "word wrap" ja valitse `on`, jos pitkät rivit menevät ruudun ulkopuolelle.
- **Font Size**: suurenna kirjasinkoko, jos teksti on liian pientä.
### Emmet: nopeampi HTML-kirjoitus (valmiina mukana)
 
VS Codessa on valmiina **Emmet**, joka laajentaa lyhenteitä HTML:ksi. Kirjoita HTML-tiedostoon seuraava rivi ja paina `Tab`:
 
```
ul>li*3
```
 
Tuloksena:
 
```html
<ul>
  <li></li>
  <li></li>
  <li></li>
</ul>
```
 
Vielä helpompaa: kirjoita tyhjään HTML-tiedostoon pelkkä `!` ja paina `Tab`, niin VS Code luo koko HTML-perusrungon.
 
## 4. GitHub-repositorion hakeminen omalle koneelle
 
**Repositorio** (repo) on projektin kansio, jonka tiedostot ja muutoshistoria on tallennettu GitHubiin. **Kloonaaminen** tarkoittaa, että repositorion tiedostot kopioidaan omalle koneelle, ja koneelle jää yhteys alkuperäiseen repositorioon.
 
### Vaihtoehto A: kloonaus VS Codessa (suositeltu)
 
1. Avaa GitHubissa repositorion sivu selaimessa.
2. Paina vihreää **Code**-painiketta ja kopioi **HTTPS**-osoite. Se näyttää tältä: `https://github.com/käyttäjä/repositorio.git`
3. Avaa VS Code ja paina `Ctrl + Shift + P`.
4. Kirjoita **Git: Clone** ja paina `Enter`.
5. Liitä kopioimasi osoite ja paina `Enter`.
6. Valitse kansio, johon repositorio tallennetaan. Valitse paikka, jonka löydät myöhemmin ja johon sinulla on kirjoitusoikeus.
7. Kun VS Code kysyy "Would you like to open the cloned repository?", valitse **Open**.
Nyt projektin tiedostot ovat Explorer-paneelissa ja voit alkaa muokata niitä.
 
Vaihtoehtoisesti voit avata VS Coden aloitusnäkymästä (**Welcome**) kohdan **Clone Git Repository...**.
 
### Vaihtoehto B: kloonaus terminaalissa
 
Avaa terminaali (VS Codessa `Ctrl + ö` tai erillinen komentorivi), siirry kansioon, jossa haluat työskennellä, ja kirjoita:
 
```bash
git clone https://github.com/käyttäjä/repositorio.git
```
 
Git luo uuden kansion repositorion nimellä. Avaa kansio sen jälkeen VS Codessa (**File → Open Folder...**).
 
### Vaihtoehto C: ladataan ZIP-tiedostona (jos Gitiä ei voi käyttää)
 
1. Paina GitHubissa vihreää **Code**-painiketta.
2. Valitse **Download ZIP**.
3. Pura ZIP-tiedosto kansioon ja avaa kansio VS Codessa.
ZIP-tiedostosta ei tule yhteyttä GitHubiin, joten päivityksiä ei voi hakea automaattisesti ja muutoksia ei voi lähettää takaisin. Kurssin pohjatiedostojen hakemiseen se kuitenkin riittää.
 
### Pohjarepositorio omaksi kopioksi: "Use this template"
 
Jos repositorio on tehty **pohjaksi** (template), sivulla on vihreä painike **Use this template**. Sillä voit luoda siitä **oman kopion** omalle GitHub-tilillesi ja kloonata sen sitten edellä kuvatulla tavalla. Silloin omat muutoksesi tallentuvat omaan repositorioosi eivätkä vaikuta alkuperäiseen.
 
### Kirjautuminen GitHubiin
 
- **Julkisen repositorion kloonaaminen ei vaadi kirjautumista.**
- Jos repositorio on yksityinen tai haluat lähettää muutoksia GitHubiin, tarvitset GitHub-tilin. VS Code avaa selaimen ja pyytää kirjautumaan.
- Älä koskaan kirjoita GitHub-salasanaasi tai tokenia tiedostoihin, äläkä jaa niitä toisille.
- **Yhteiskäyttöisellä koulun koneella** kirjaudu ulos käytön päätteeksi (VS Coden vasemmassa alakulmassa oleva tili-kuvake → **Sign out**). Muuten seuraava käyttäjä voi päästä tilillesi.
### Päivitysten hakeminen ja oman työn tallentaminen
 
Näihin tarvitaan GitHub-tili ja kirjautuminen.
 
```bash
git pull                              # hae uusimmat muutokset GitHubista
git add .                             # valitse muutetut tiedostot mukaan
git commit -m "Lisää etusivun tyylit" # tallenna muutokset paikallisesti kuvauksella
git push                              # lähetä muutokset GitHubiin
```
 
VS Codessa sama onnistuu **Source Control** -paneelista: kirjoita viesti kenttään, paina **Commit** ja sen jälkeen **Sync Changes**.
 
## 5. Lisäosat (vapaaehtoisia)
 
Lisäosat (extensions) täydentävät VS Codea. Niiden **asentaminen on täysin vapaaehtoista** eikä kurssin tehtäviä tarvitse tehdä niiden avulla. Osa koulun koneista ei myöskään salli lisäosien asentamista, ja tällöin kaikki tarvittava löytyy VS Coden perusominaisuuksista. Virtuaalikoneessa voit kokeilla vapaasti.
 
### Lisäosan asentaminen
 
1. Avaa **Extensions**-paneeli (`Ctrl + Shift + X`).
2. Kirjoita lisäosan nimi hakukenttään.
3. Tarkista lisäosan julkaisija ja ladattujen kertojen määrä, valitse **Install**.
> **Varoitus:** lisäosa voi toimia koneellasi samoin oikeuksin kuin sinä. Asenna vain tunnettuja, paljon ladattuja lisäosia, joiden julkaisija on luotettava. Älä asenna lisäosia, joita et tunne tai joiden tarkoitusta et ymmärrä.
 
### Ehdotuksia
 
| Lisäosa | Mitä tekee | Milloin hyödyllinen |
|---|---|---|
| **Finnish Language Pack** (Microsoft) | Suomentaa VS Coden valikot | Jos haluat suomenkielisen käyttöliittymän (ohjeet englanniksi voivat silloin poiketa valikkojen nimistä) |
| **Live Server** (Ritwick Dey) tai **Live Preview** (Microsoft) | Avaa sivun selaimeen ja päivittää sen automaattisesti tallennettaessa | HTML-, CSS- ja JavaScript-harjoitukset |
| **Prettier – Code formatter** | Muotoilee koodin siististi | Jos koodin sisennykset menevät sekaisin |
| **Code Spell Checker** | Tarkistaa kirjoitusvirheet koodissa ja kommenteissa | Vähentää nimeämisvirheitä |
| **Error Lens** | Näyttää virheilmoitukset suoraan koodirivillä | Virheet huomaa nopeammin |
| **Material Icon Theme** | Tiedostotyypeille omat kuvakkeet | Tiedostojen erottaminen toisistaan on helpompaa |
| **Python** (Microsoft) | Python-tuki: ajo, virheiden tarkistus, täydennys | Python-projekteissa |
| **SQLite Viewer** | Avaa `.db`-tiedoston VS Codessa taulukkona | SQLite-tietokannan selaaminen |
 
Kaikkia näitä ei tarvita. Aloita tarvittaessa Live Serverillä tai Live Previewillä sekä Prettieristä, ja lisää muita vasta, kun huomaat niille tarvetta.
 
### Perusominaisuudet, joille ei tarvita lisäosaa
 
- Värit, täydennys ja Emmet-lyhenteet ovat valmiina
- HTML-tagin nimen muutos päivittää myös parin: asetus `editor.linkedEditing`
- Tiedoston muotoilu: `Shift + Alt + F`
- Terminaali, Git ja haku koko projektista
## 6. Pikataulukko
 
| Tarkoitus | Miten |
|---|---|
| Avaa projektikansio | **File → Open Folder...** |
| Komentopaletti | `Ctrl + Shift + P` |
| Kloonaa repositorio | `Ctrl + Shift + P` → **Git: Clone** → liitä osoite |
| Kloonaus terminaalissa | `git clone https://github.com/käyttäjä/repositorio.git` |
| Hae päivitykset | `git pull` |
| Tallenna muutokset | `git add .` ja `git commit -m "viesti"` |
| Lähetä GitHubiin | `git push` |
| Avaa terminaali | `Ctrl + ö` (englanninkielisellä näppäimistöllä `` Ctrl + ` ``) |
| Lisäosat | `Ctrl + Shift + X` |
| HTML-perusrunko | Kirjoita `!` ja paina `Tab` |
 
## 7. Lisätietoa
 
- [VS Code: Getting started](https://code.visualstudio.com/docs/getstarted/introvideos): lyhyet esittelyvideot
- [VS Code: Käyttöliittymän esittely](https://code.visualstudio.com/docs/getstarted/userinterface) (englanniksi)
- [GitHub Docs: Cloning a repository](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository)
- [VS Code: Pikanäppäimet (Windows)](https://code.visualstudio.com/shortcuts/keyboard-shortcuts-windows.pdf)
- [Pro Git -kirja](https://git-scm.com/book/en/v2) (englanniksi): kattava Git-opas
- [Voi vittu, Git!?!](https://ohshitgit.com/fi): kun jotain menee Gitin kanssa pieleen