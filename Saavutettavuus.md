# Saavutettavuus – tärkeimmät asiat
 
Saavutettava sivusto on sellainen, jota **mahdollisimman moni pystyy käyttämään**, myös esimerkiksi:
 
- ruudunlukijaa käyttävä näkövammainen (kone lukee sivun ääneen)
- käyttäjä, joka liikkuu sivulla pelkällä näppäimistöllä
- värisokea tai heikkonäköinen
- ikääntynyt, jolle pieni teksti on vaikea
- kuka tahansa, jolla on puhelin kirkkaassa auringossa tai käsi kipsissä

Kaikkea ei tarvitse osata kerralla – jo nämä kymmenen asiaa tekevät sivustosta selvästi paremman. Tee parhaasi sivuston saavutettavuuden suhteen, sillä se on parempi kuin et olisi tehnyt mitään sen eteen.

> 💡 **Miksi tällä on väliä työelämässä?** Suomessa digipalvelulaki koskee julkista sektoria, ja kesäkuusta 2025 alkaen saavutettavuusvaatimukset koskevat myös **verkkokauppoja** (pienimmät mikroyritykset on rajattu ulkopuolelle). Jos teet asiakkaalle WooCommerce-kaupan, saavutettavuus kuuluu työhön.

---

## Kymmenen tärkeintä asiaa

### 1. Kuville vaihtoehtoinen teksti (alt)

Ruudunlukija lukee kuvan alt-tekstin ääneen. Kerro lyhyesti, **mitä kuvassa on tai mitä se tarkoittaa**. Tekstien kirjoittamiseen on erilaisia tyylejä ja tapoja joten kannattaakin katsoa mallia esimerkiksi Yleltä ja muilta isoilta julkisilta toimijoilta. Vältä emojeja ja symboleja jos ne eivät ole tarpeellisia.

- ✅ `alt="Punainen villapaita, edestä kuvattuna"`
- ❌ `alt="IMG_2034.jpg"` tai `alt="kuva"`
- Pelkkä koristekuva (taustakuvio, viiva): jätä alt tyhjäksi `alt=""`, niin ruudunlukija ohittaa sen.

**WordPress:** Mediakirjasto → valitse kuva → *Vaihtoehtoinen teksti*.

**Bootstrap Studio:** valitse kuva → *Options*-paneeli → *Alt Text*.

### 2. Otsikot oikeassa järjestyksessä

Otsikot ovat sivun sisällysluettelo. Ruudunlukijan käyttäjä hyppii niiden välillä. Kirjoita siis mahdollisimman kuvaavia otsikoita, jotta ruudunlukijaa käyttävä voi nopeasti päättää, onko otsikon alla oleva tieto relevanttia. Myös tavallinen lukija hyötyy siitä silmäillessään sivua.

- Yksi `H1` per sivu (sivun pääotsikko).
- Älä hyppää tasoja yli: `H2` → `H3` on ok, `H2` → `H5` ei.
- **Älä valitse otsikkotasoa koon takia.** Jos haluat isomman tai pienemmän tekstin, muuta kokoa CSS:llä tai asetuksista.

**WordPress:** Otsikko-lohkon työkalupalkista valitaan taso (H2, H3…).

**Bootstrap Studio:** Heading-komponentin *Options* → tyyppi (H1–H6).

### 3. Riittävä värikontrasti

Vaalean harmaa teksti valkoisella taustalla näyttää tyylikkäältä, mutta moni ei pysty lukemaan sitä.

- Tavallinen teksti: kontrasti vähintään **4,5 : 1**
- Iso teksti (otsikot): vähintään **3 : 1**
- Tarkista: [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/) – syötä tekstin ja taustan värikoodit.

### 4. Älä kerro asioita pelkällä värillä

Esim. "pakolliset kentät on merkitty punaisella" ei toimi värisokealle. Lisää aina myös teksti tai merkki: **Nimi \*** tai *"(pakollinen)"*. Myös linkit pitää muotoilla siten, että ne erottuvat muusta tekstistä.

### 5. Kuvaavat linkkitekstit

Ruudunlukijan käyttäjä voi listata kaikki sivun linkit. Lista "Lue lisää, Lue lisää, Klikkaa tästä" ei kerro mitään.

- ❌ "Klikkaa **tästä** nähdäksesi hinnasto"
- ✅ "Katso **hinnasto**"

### 6. Sivu toimii näppäimistöllä

Kokeile itse: paina **Tab**-näppäintä ja kulje sivun läpi.

- Pääsetkö jokaiseen linkkiin, painikkeeseen ja lomakkeen kenttään?
- **Näetkö koko ajan, missä kohdassa olet?** (fokuksen korostus, yleensä reunaviiva)
- Älä koskaan poista fokuksen korostusta CSS:llä (`outline: none;`) ilman, että tilalle tulee jokin muu näkyvä korostus.
Bootstrapin omat komponentit toimivat näppäimistöllä valmiiksi hyvin – ongelmat tulevat yleensä itse tehdyistä "nappeina toimivista" diveistä.

### 7. Lomakkeissa näkyvät otsikot (label)

Jokaisella kentällä pitää olla oma otsikko. **Placeholder** (harmaa vihjeteksti kentän sisällä) ei riitä, koska se katoaa, kun kenttään aletaan kirjoittaa.

**WordPress:** yleiset lomakelisäosat (esim. WPForms, Contact Form 7) ja WooCommercen kassa tekevät labelit oikein, kunhan et poista niitä.

**Bootstrap Studio:** käytä *Form*-komponentteja ja lisää jokaiselle kentälle *Label*-komponentti.

### 8. Sivun kieli on asetettu

Ruudunlukija tarvitsee tiedon kielestä, muuten se lukee suomenkielistä tekstiä englannin ääntämyksellä. HTML:ssä: `<html lang="fi">`.

**WordPress:** Asetukset → Yleiset → *Sivuston kieli*.

**Bootstrap Studio:** vie sivu (Export) ja tarkista, että `<html>`-tagissa on `lang="fi"`. Jos ei ole, lisää se html-elementin attribuutiksi.

### 9. Zoomaus ja tekstin koko

- Zoomaa selaimessa **200 %** (Ctrl + plus). Mahtuuko kaikki edelleen ruudulle ja onko teksti luettavaa?
- Leipätekstin koko vähintään noin 16 px.
- Älä estä zoomausta mobiilissa (`user-scalable=no` pois viewport-metatagista).

### 10. Videot ja ääni

- Videoihin tekstitys (YouTube tekee automaattiset tekstitykset, mutta ne kannattaa tarkistaa).
- Ei automaattisesti käynnistyvää ääntä.

---

## WordPress: valitse saavutettava pohja

- WordPress.orgin teemahakemistossa voi suodattaa teemoja tunnisteella **Accessibility Ready**. Nämä teemat on tarkistettu perusasioiden osalta.
- WordPressin omat oletusteemat (Twenty Twenty-…) ovat hyvä lähtökohta.

> ⚠️ **Varo "yhden klikkauksen saavutettavuus" -lisäosia** (ns. overlay-työkalut, jotka lisäävät sivun reunaan saavutettavuusvalikon). Ne eivät korjaa varsinaisia ongelmia ja voivat jopa haitata ruudunlukijan käyttöä. Saavutettavuus tehdään sisällössä ja rakenteessa, ei päälle liimattavalla lisäosalla.

---

## 5 minuutin tarkistus ennen julkaisua

| # | Testi | Miten |
|---|-------|-------|
| 1 | Tab-testi | Kulje sivu läpi pelkällä Tab-näppäimellä |
| 2 | Zoom-testi | Ctrl + plus, kunnes 200 % |
| 3 | Kuvat | Onko jokaisella sisältökuvalla järkevä alt-teksti? |
| 4 | Otsikot | Yksi H1, ei hyppyjä tasoissa |
| 5 | Automaattinen testi | Chrome tai Edge: F12 → **Lighthouse** → valitse *Accessibility* → *Analyze* |

Lighthouse on valmiina selaimessa, mitään ei tarvitse asentaa. Huomaa: **automaattinen testi löytää vain osan ongelmista.** Pisteet 100/100 eivät tarkoita, että sivu on täysin saavutettava – siksi tarvitaan myös testit 1–4.

---

## Mitä sinun EI tarvitse vielä osata

Saavutettavuusohjeissa vastaan tulee paljon asioita, joita ei tässä vaiheessa tarvitse hallita:

- **WCAG-ohjeiston kaikki kohdat** – ohjeistossa on kymmeniä kriteerejä. Yllä olevat kattavat tärkeimmät.
- **ARIA-attribuutit** (`aria-label`, `role` jne.) – oikein tehty HTML ja valmiit komponentit hoitavat suurimman osan. Väärin käytettynä ARIA tekee enemmän haittaa kuin hyötyä.
- **Saavutettavuusseloste** – pakollinen julkisen sektorin sivustoilla; asiakasprojektissa asiasta sovitaan erikseen.

---

## Lisätietoa

- [Saavutettavuusvaatimukset.fi](https://www.saavutettavuusvaatimukset.fi/) – virallinen suomenkielinen tieto laista ja vaatimuksista
- [MDN: Accessibility](https://developer.mozilla.org/en-US/docs/Web/Accessibility) – tekninen tausta
- [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/) – värikontrastin tarkistus