# SQLite ja SQL:n perusteet
 
Tämä sivu on lyhyt johdanto relaatiotietokantoihin ja SQL-kyselyihin SQLiten avulla. Esimerkit toimivat sellaisinaan omassa projektissa, ja sama SQL-osaaminen siirtyy muihin tietokantoihin (MySQL, MariaDB, PostgreSQL). Tarkemmat tiedot löytyvät dokumentaatiosta: [SQLite Documentation](https://www.sqlite.org/docs.html).
 
## 1. Mikä tietokanta on?
 
Tietokanta on järjestelmällinen tapa tallentaa ja hakea tietoa. Tiedostoon kirjoitettu teksti tai CSV-tiedosto toimii pienessä projektissa, mutta ongelmia tulee, kun:
 
- tietoa on paljon ja haun pitää olla nopea
- samaa tietoa käyttää useampi osa ohjelmasta yhtä aikaa
- tiedon pitää pysyä eheänä (esim. ei kahta samaa sähköpostiosoitetta)
- tietoja pitää yhdistellä (esim. opiskelijat ja heidän kurssinsa)
Tietokanta hoitaa nämä asiat puolestasi.
 
### Mikä SQLite on?
 
SQLite on pieni tietokantamoottori, jossa **koko tietokanta on yksi tiedosto** (esim. `koulu.db`).
 
| Ominaisuus | Selitys |
|---|---|
| Ei erillistä palvelinta | Ohjelma lukee ja kirjoittaa tiedostoa suoraan. Asennettavaa ja konfiguroitavaa on vähän. |
| Ilmainen ja avoin | Julkinen käyttöoikeus |
| Laajasti käytössä | Puhelimissa, selaimissa ja sovelluksissa. Hyvä oppimiseen ja pieniin ja keskikokoisiin projekteihin. |
| Käyttää SQL-kieltä | Sama kieli kuin isoissa tietokannoissa |
 
**Rajoitus:** kun tietokantaan kirjoittaa samaan aikaan paljon käyttäjiä (esim. suuri verkkopalvelu), erillinen tietokantapalvelin (MySQL, MariaDB, PostgreSQL) on sopivampi.
 
### Työkalut
 
- **`sqlite3`**-komentorivityökalu (asennettuna usein valmiiksi tai paketinhallinnasta)
- [DB Browser for SQLite](https://sqlitebrowser.org/): graafinen sovellus tietokannan selaamiseen ja kyselyjen kokeiluun. Hyvä aloittelijalle.
- [DBeaver](https://dbeaver.io/): toinen hyvä sovellus tietokannan selaamiseen ja kyselyjen kokeiluun.
- Ohjelmointikielten omat kirjastot (esim. Pythonin `sqlite3`, kappale 11)

## 2. Miten relaatiotietokanta muodostuu?
 
**Relaatiotietokanta** tallentaa tiedon **tauluihin**, ja taulut voivat viitata toisiinsa. Tieto jaetaan niin, että kutakin asiaa säilytetään vain yhdessä paikassa.
 
### Perustermit
 
| Termi | Selitys | Vertaus |
|---|---|---|
| Taulu (table) | Yhden asian tiedot, esim. opiskelijat | Taulukko |
| Sarake (column) | Yksi ominaisuus, esim. etunimi | Taulukon sarake |
| Rivi (row) / tietue (record) | Yksi kohde taulussa, esim. yksi opiskelija | Taulukon rivi |
| Perusavain (primary key) | Sarake, joka tunnistaa rivin yksilöllisesti | Henkilötunnus |
| Viiteavain (foreign key) | Sarake, joka viittaa toisen taulun perusavaimeen | Viittaus toisaalle |
 
Esimerkki taulusta `opiskelija`:
 
| id | etunimi | sukunimi | sahkoposti |
|---|---|---|---|
| 1 | Aino | Virtanen | aino@ example.com |
| 2 | Eero | Korhonen | eero@ example.com |
| 3 | Liisa | Mäkinen | liisa@ example.com |
 
- `id` on perusavain. Se on jokaisella rivillä erilainen eikä muutu.
- Nimien, vaikka saman nimisten opiskelijoiden, ei tarvitse olla yksilöllisiä: `id` tunnistaa heidät.
### Miksi tietoa jaetaan useaan tauluun?
 
Kuvitellaan, että kaikki on yhdessä taulussa:
 
| opiskelija | kurssi | opintopisteet |
|---|---|---|
| Aino Virtanen | Ohjelmointi | 5 |
| Aino Virtanen | Tietokannat | 3 |
| Eero Korhonen | Ohjelmointi | 5 |
 
Ongelmat:
- Kurssin nimi ja pistemäärä toistuvat (jos pistemäärä muuttuu, jokainen rivi pitää korjata)
- Jos kurssin nimeä kirjoittaa vahingossa eri tavalla, tieto ei täsmää
- Opiskelijan tiedot toistuvat jokaisella kurssilla
Ratkaisu on **jakaa tieto tauluihin** ja yhdistää ne viiteavaimilla. Tätä kutsutaan **normalisoinniksi**.
 
### Taulujen väliset suhteet
 
**1. Yksi moneen (1:N)**: yksi rivi voi liittyä moneen toiseen. Esimerkiksi yhdellä opettajalla on monta kurssia, mutta kurssilla on vain yksi opettaja. Viiteavain on "monen" puolella (kurssi-taulussa `opettaja_id`).
 
**2. Moni moneen (N:M)**: opiskelija voi käydä monta kurssia ja kurssilla voi olla monta opiskelijaa. Tähän tarvitaan **liitostaulu**, jossa on viiteavaimet molempiin tauluihin:
 
```
opiskelija                ilmoittautuminen              kurssi
┌────────────┐            ┌──────────────────┐          ┌────────────┐
│ id (PK)    │◄───────────│ opiskelija_id(FK)│          │ id (PK)    │
│ etunimi    │            │ kurssi_id (FK)  ─┼─────────►│ nimi       │
│ sukunimi   │            │ arvosana         │          │ opintopist.│
└────────────┘            └──────────────────┘          └────────────┘
```
 
(PK = perusavain, FK = viiteavain.)
 
Tämän esimerkkitietokannan kolmea taulua käytetään tämän sivun loppuun asti.
 
### Tietotyypit SQLitessä
 
| Tyyppi | Käyttö | Esimerkki |
|---|---|---|
| `INTEGER` | Kokonaisluvut | `42` |
| `REAL` | Desimaaliluvut | `3.14` |
| `TEXT` | Teksti | `'Aino'` |
| `BLOB` | Binääridata (esim. kuva) | |
| `NULL` | "Ei arvoa" | `NULL` |
 
SQLite on tietotyypeissä joustava: sarakkeen tyyppi on enemmän suositus kuin tiukka sääntö, joten siihen voi vahingossa tallentaa väärän tyyppisiä arvoja. Tiukempaa tarkistusta haluavan kannattaa lisätä taulun määrittelyn loppuun `STRICT` (SQLite 3.37 tai uudempi).
 
- **Totuusarvo:** ei ole omaa tyyppiä. Käytä `INTEGER`-tyyppiä: `0` = epätosi, `1` = tosi.
- **Päivämäärä:** ei ole omaa tyyppiä. Tallenna `TEXT`-muodossa muodossa `'2026-11-09'` (ISO 8601).
## 3. SQL-kielen perusteet
 
SQL (Structured Query Language) on kieli, jolla tietokannalle kerrotaan, mitä halutaan tehdä.
 
- Komentoja ei tarvitse kirjoittaa isoilla kirjaimilla, mutta **avainsanat kirjoitetaan yleensä isoilla** luettavuuden vuoksi.
- Jokainen komento päättyy puolipisteeseen `;`
- Teksti kirjoitetaan **yksinkertaisten lainausmerkkien** sisään: `'Aino'`
- Kommentti: `-- yhden rivin kommentti`
Neljä peruskomentoa (CRUD):
 
| Toiminto | SQL | Selitys |
|---|---|---|
| **C**reate (luo) | `INSERT` | Lisää rivejä |
| **R**ead (lue) | `SELECT` | Hae tietoa |
| **U**pdate (päivitä) | `UPDATE` | Muuta rivejä |
| **D**elete (poista) | `DELETE` | Poista rivejä |
 
## 4. Taulujen luominen
 
```sql
CREATE TABLE opiskelija (
  id INTEGER PRIMARY KEY,
  etunimi TEXT NOT NULL,
  sukunimi TEXT NOT NULL,
  sahkoposti TEXT UNIQUE
);
 
CREATE TABLE kurssi (
  id INTEGER PRIMARY KEY,
  nimi TEXT NOT NULL,
  opintopisteet INTEGER NOT NULL DEFAULT 5
);
 
CREATE TABLE ilmoittautuminen (
  opiskelija_id INTEGER NOT NULL,
  kurssi_id INTEGER NOT NULL,
  arvosana INTEGER,
  PRIMARY KEY (opiskelija_id, kurssi_id),
  FOREIGN KEY (opiskelija_id) REFERENCES opiskelija(id),
  FOREIGN KEY (kurssi_id) REFERENCES kurssi(id)
);
```
 
Rajoitteet (constraints), jotka tietokanta valvoo puolestasi:
 
| Rajoite | Selitys |
|---|---|
| `PRIMARY KEY` | Rivin yksilöllinen tunniste. `INTEGER PRIMARY KEY` -sarake numeroituu SQLitessä automaattisesti 1, 2, 3, ... |
| `NOT NULL` | Arvoa ei saa jättää tyhjäksi |
| `UNIQUE` | Sama arvo ei saa toistua |
| `DEFAULT arvo` | Oletusarvo, jos arvoa ei anneta |
| `FOREIGN KEY ... REFERENCES` | Viittaus toisen taulun riviin |
| `CHECK (ehto)` | Oma ehto, esim. `CHECK (arvosana BETWEEN 1 AND 5)` |
 
> **Tärkeä SQLite-erikoisuus:** viiteavainten tarkistus on oletuksena **pois päältä**. Ota se käyttöön jokaisessa yhteydessä komennolla `PRAGMA foreign_keys = ON;`. Muuten tietokanta sallii esimerkiksi ilmoittautumisen kurssille, jota ei ole olemassa.
 
**Nimeämisvinkki:** käytä taulujen ja sarakkeiden nimissä pieniä kirjaimia, alaviivoja sanojen välissä ja välttäen ä, ö ja å. Valitse joko yksikkö (`opiskelija`) tai monikko (`opiskelijat`) ja pysy valinnassa koko projektin ajan.
 
Taulun voi poistaa komennolla `DROP TABLE taulun_nimi;`. **Se poistaa kaiken taulun tiedon pysyvästi.**
 
## 5. Tietojen lisääminen: INSERT
 
```sql
INSERT INTO opiskelija (etunimi, sukunimi, sahkoposti)
VALUES ('Aino', 'Virtanen', 'aino@example.com');
 
-- Useita rivejä kerralla
INSERT INTO opiskelija (etunimi, sukunimi, sahkoposti) VALUES
  ('Eero', 'Korhonen', 'eero@example.com'),
  ('Liisa', 'Mäkinen', 'liisa@example.com');
 
INSERT INTO kurssi (nimi, opintopisteet) VALUES
  ('Ohjelmointi', 5),
  ('Tietokannat', 3),
  ('Verkkosivut', 5);
 
INSERT INTO ilmoittautuminen (opiskelija_id, kurssi_id, arvosana) VALUES
  (1, 1, 5),
  (1, 2, 4),
  (2, 1, 3),
  (3, 3, NULL);   -- arvosanaa ei ole vielä annettu
```
 
- Luettele aina sarakkeiden nimet (`(etunimi, sukunimi, ...)`). Silloin `id` täyttyy itsestään, eikä koodi hajoa, jos taulun rakenne muuttuu.
- Jos rajoite rikkoutuu (esim. sama sähköpostiosoite kahdesti), tietokanta antaa virheen eikä lisää riviä.
## 6. Tietojen hakeminen: SELECT
 
### Peruskysely
 
```sql
SELECT * FROM opiskelija;                  -- kaikki sarakkeet, kaikki rivit
SELECT etunimi, sukunimi FROM opiskelija;  -- vain valitut sarakkeet
```
 
`*` tarkoittaa "kaikki sarakkeet". Se sopii kokeiluun, mutta valmiissa ohjelmassa kannattaa luetella tarvittavat sarakkeet.
 
### Rajaus: WHERE
 
```sql
SELECT * FROM kurssi WHERE opintopisteet >= 5;
 
SELECT * FROM opiskelija WHERE etunimi = 'Aino';
 
SELECT * FROM opiskelija
WHERE etunimi = 'Aino' AND sukunimi = 'Virtanen';
 
SELECT * FROM kurssi
WHERE nimi = 'Ohjelmointi' OR nimi = 'Tietokannat';
```
 
Vertailuoperaattorit: `=`, `<>` (eri suuri), `<`, `>`, `<=`, `>=`. Ehtoja yhdistetään sanoilla `AND`, `OR` ja `NOT`. **SQL käyttää vertailuun yhtä yhtäsuuruusmerkkiä (`=`)**, ei kahta.
 
### Hyödyllisiä ehtoja
 
```sql
-- Tekstin osuus: % tarkoittaa mitä tahansa merkkejä
SELECT * FROM opiskelija WHERE sukunimi LIKE 'K%';       -- alkaa K:lla
SELECT * FROM opiskelija WHERE sahkoposti LIKE '%@example.com';
 
-- Väli
SELECT * FROM ilmoittautuminen WHERE arvosana BETWEEN 3 AND 5;
 
-- Lista
SELECT * FROM kurssi WHERE nimi IN ('Ohjelmointi', 'Verkkosivut');
 
-- Tyhjä arvo (NULL): käytä IS NULL, ei = NULL
SELECT * FROM ilmoittautuminen WHERE arvosana IS NULL;
SELECT * FROM ilmoittautuminen WHERE arvosana IS NOT NULL;
```
 
> **NULL** tarkoittaa "tieto puuttuu". Se ei ole sama kuin `0` tai tyhjä merkkijono, eikä sitä voi vertailla `=`-merkillä. Käytä aina `IS NULL` tai `IS NOT NULL`.
 
### Järjestys ja rajaus: ORDER BY ja LIMIT
 
```sql
SELECT * FROM opiskelija ORDER BY sukunimi;          -- aakkosjärjestys
SELECT * FROM kurssi ORDER BY opintopisteet DESC;    -- suurimmasta pienimpään
SELECT * FROM kurssi ORDER BY opintopisteet DESC, nimi;
 
SELECT * FROM opiskelija ORDER BY sukunimi LIMIT 2;  -- vain kaksi ensimmäistä
```
 
`ASC` (nouseva) on oletus ja `DESC` (laskeva) on käänteinen järjestys.
 
### Nimien lyhentäminen: AS
 
```sql
SELECT etunimi || ' ' || sukunimi AS koko_nimi FROM opiskelija;
```
 
`||` yhdistää tekstejä ja `AS` antaa sarakkeelle uuden nimen tulokseen.
 
## 7. Laskeminen ja ryhmittely
 
### Yhteenvetofunktiot
 
```sql
SELECT COUNT(*) FROM opiskelija;                  -- rivien määrä
SELECT AVG(arvosana) FROM ilmoittautuminen;       -- keskiarvo
SELECT MIN(arvosana), MAX(arvosana) FROM ilmoittautuminen;
SELECT SUM(opintopisteet) FROM kurssi;            -- summa
```
 
`NULL`-arvot ohitetaan laskuissa (esim. `AVG` ei laske arvosanattomia).
 
### Ryhmittely: GROUP BY
 
Ryhmittely laskee yhteenvedon jokaiselle ryhmälle erikseen:
 
```sql
-- Kuinka monta ilmoittautunutta kullakin kurssilla on?
SELECT kurssi_id, COUNT(*) AS ilmoittautuneita
FROM ilmoittautuminen
GROUP BY kurssi_id;
 
-- Vain ne ryhmät, joissa on vähintään kaksi
SELECT kurssi_id, COUNT(*) AS ilmoittautuneita
FROM ilmoittautuminen
GROUP BY kurssi_id
HAVING COUNT(*) >= 2;
```
 
- `WHERE` rajaa **rivit ennen** ryhmittelyä.
- `HAVING` rajaa **ryhmät ryhmittelyn jälkeen**.
## 8. Taulujen yhdistäminen: JOIN
 
JOIN yhdistää taulut viiteavainten avulla. Näin viiteavaimen numerot muuttuvat takaisin luettavaksi tiedoksi.
 
```sql
SELECT opiskelija.etunimi, opiskelija.sukunimi, kurssi.nimi, ilmoittautuminen.arvosana
FROM ilmoittautuminen
JOIN opiskelija ON ilmoittautuminen.opiskelija_id = opiskelija.id
JOIN kurssi ON ilmoittautuminen.kurssi_id = kurssi.id;
```
 
Tulos:
 
| etunimi | sukunimi | nimi | arvosana |
|---|---|---|---|
| Aino | Virtanen | Ohjelmointi | 5 |
| Aino | Virtanen | Tietokannat | 4 |
| Eero | Korhonen | Ohjelmointi | 3 |
| Liisa | Mäkinen | Verkkosivut | NULL |
 
Selitys:
- `FROM` kertoo päätaulun.
- `JOIN taulu ON ehto` liittää toisen taulun. Ehto kertoo, mikä viiteavain vastaa mitäkin perusavainta.
- `taulu.sarake` selventää, minkä taulun sarakkeesta on kyse.
### Lyhyempi kirjoitus: aliakset
 
```sql
SELECT o.etunimi, k.nimi, i.arvosana
FROM ilmoittautuminen AS i
JOIN opiskelija AS o ON i.opiskelija_id = o.id
JOIN kurssi AS k ON i.kurssi_id = k.id
WHERE k.nimi = 'Ohjelmointi'
ORDER BY i.arvosana DESC;
```
 
### JOIN-tyypit
 
| Tyyppi | Tulos |
|---|---|
| `JOIN` (eli `INNER JOIN`) | Vain rivit, joille löytyy pari molemmista tauluista |
| `LEFT JOIN` | Kaikki vasemman taulun rivit, ja oikean taulun tiedot jos pari löytyy (muuten `NULL`) |
 
Esimerkki: opiskelijat, joilla ei ole yhtään ilmoittautumista, löytyvät `LEFT JOIN` -yhdistyksellä ja ehdolla `WHERE i.kurssi_id IS NULL`:
 
```sql
SELECT o.etunimi, o.sukunimi
FROM opiskelija AS o
LEFT JOIN ilmoittautuminen AS i ON i.opiskelija_id = o.id
WHERE i.kurssi_id IS NULL;
```
 
(Sivun esimerkkidatalla tulos on tyhjä, koska jokaisella opiskelijalla on vähintään yksi ilmoittautuminen. Lisää uusi opiskelija ilman ilmoittautumisia, niin hän ilmestyy tulokseen.)
 
## 9. Tietojen muuttaminen ja poistaminen
 
### UPDATE
 
```sql
UPDATE ilmoittautuminen
SET arvosana = 4
WHERE opiskelija_id = 3 AND kurssi_id = 3;
 
UPDATE opiskelija
SET sahkoposti = 'liisa.makinen@example.com'
WHERE id = 3;
```
 
### DELETE
 
```sql
DELETE FROM ilmoittautuminen
WHERE opiskelija_id = 2 AND kurssi_id = 1;
```
 
> **Muista aina `WHERE`!** Ilman sitä `UPDATE` muuttaa **kaikki** taulun rivit ja `DELETE` poistaa **kaikki** rivit. Tietokanta ei kysy varmistusta, eikä muutosta voi peruuttaa. Hyvä tapa: kirjoita ensin `SELECT`-kysely samalla `WHERE`-ehdolla, tarkista, että rivit ovat oikeat, ja vaihda vasta sitten komento `UPDATE`- tai `DELETE`-komennoksi.
 
> Jos yrität poistaa rivin, johon toiset rivit viittaavat (esim. opiskelijan, jolla on ilmoittautumisia) ja `PRAGMA foreign_keys = ON`, tietokanta estää poiston. Poista ensin viittaavat rivit.
 
## 10. Tietokannan käyttäminen komentoriviltä
 
```bash
sqlite3 koulu.db
```
 
Jos tiedostoa ei ole, se luodaan. Komentorivillä SQL-komennot päättyvät puolipisteeseen, ja lisäksi on omia pistekomentoja (ei puolipistettä):
 
| Komento | Selitys |
|---|---|
| `.tables` | Listaa taulut |
| `.schema` | Näyttää taulujen luontikomennot |
| `.schema opiskelija` | Yhden taulun rakenne |
| `.headers on` | Näyttää sarakkeiden nimet tuloksessa |
| `.mode column` | Siistimpi taulukkomuoto |
| `.read tiedosto.sql` | Ajaa SQL-komennot tiedostosta |
| `.quit` | Poistuu |
 
Vinkki: kirjoita taulujen luonti- ja testidatakomennot omaan `.sql`-tiedostoon (esim. `schema.sql`). Silloin tietokannan voi luoda uudelleen millä tahansa koneella ja se on helppo jakaa versionhallinnassa.
 
## 11. SQLite ohjelmointikielessä (esimerkki: Python)
 
Pythonin mukana tulee valmiina `sqlite3`-moduuli.
 
```python
import sqlite3
 
yhteys = sqlite3.connect("koulu.db")
yhteys.row_factory = sqlite3.Row          # rivit luettavissa sarakkeen nimellä
yhteys.execute("PRAGMA foreign_keys = ON")
 
# Haku
rivit = yhteys.execute(
    "SELECT etunimi, sukunimi FROM opiskelija WHERE sukunimi LIKE ?",
    ("K%",)
).fetchall()
 
for rivi in rivit:
    print(rivi["etunimi"], rivi["sukunimi"])
 
# Lisäys (with tallentaa muutokset tai peruu ne virheessä)
with yhteys:
    yhteys.execute(
        "INSERT INTO opiskelija (etunimi, sukunimi, sahkoposti) VALUES (?, ?, ?)",
        ("Matti", "Meikäläinen", "matti@example.com")
    )
 
yhteys.close()
```
 
Perusperiaate on sama kaikissa kielissä (Python, JavaScript/Node.js, Java, C#, PHP, Swift ja muut): avaa yhteys, lähetä SQL-komento, käsittele tulos ja sulje yhteys.
 
### SQL-injektio: älä koskaan rakenna kyselyä liittämällä käyttäjän syötettä tekstiin
 
```python
# VAARALLINEN: älä tee näin!
nimi = input("Anna sukunimi: ")
yhteys.execute(f"SELECT * FROM opiskelija WHERE sukunimi = '{nimi}'")
```
 
Jos käyttäjä kirjoittaa kenttään esimerkiksi `' OR '1'='1`, kyselystä tulee muotoa `WHERE sukunimi = '' OR '1'='1'`, joka palauttaa **kaikki rivit**. Pahimmillaan hyökkääjä voi lukea, muuttaa tai poistaa tietoja. Tätä kutsutaan **SQL-injektioksi**, ja se on yksi yleisimmistä tietoturva-aukoista.
 
```python
# TURVALLINEN: käytä parametreja (?)
yhteys.execute("SELECT * FROM opiskelija WHERE sukunimi = ?", (nimi,))
```
 
Kun käytät `?`-paikkamerkkejä, kirjasto käsittelee arvon aina **datana**, ei koodina. Tämä pätee **kaikkiin** kieliin ja tietokantoihin: lähetä käyttäjän arvot aina parametreina, älä koskaan merkkijonon osana.
 
## 12. Hyvät käytännöt ja mitä ei kannata tehdä
 
| Tee näin | Älä tee näin |
|---|---|
| Anna jokaiselle taululle `INTEGER PRIMARY KEY` | Älä käytä nimeä tai sähköpostia perusavaimena (ne voivat muuttua) |
| Tallenna kukin tieto vain yhteen paikkaan ja viittaa viiteavaimella | Älä toista samaa tietoa monessa taulussa |
| Käytä liitostaulua moni-moneen-suhteessa | Älä tallenna listaa yhteen sarakkeeseen (`'1,2,3'`) |
| Ota viiteavaimet käyttöön: `PRAGMA foreign_keys = ON;` | Älä oleta, että SQLite tarkistaa ne itsestään |
| Käytä parametrisoituja kyselyjä (`?`) | Älä koskaan liitä käyttäjän syötettä SQL-tekstiin (SQL-injektio) |
| Kirjoita `WHERE` aina `UPDATE`- ja `DELETE`-komentoihin | Älä aja `DELETE FROM taulu;` ilman ehtoa, ellet halua tyhjentää taulua |
| Kokeile `SELECT` ennen `UPDATE`/`DELETE` | Älä muokkaa tärkeää dataa arvaamalla |
| Luettele sarakkeet `INSERT`- ja `SELECT`-komennoissa | Älä riipu sarakkeiden järjestyksestä (`SELECT *` valmiissa koodissa) |
| Tallenna päivämäärät ISO-muodossa (`2026-11-09`) | Älä keksi omia päivämäärämuotoja (`9.11.26`) |
| Ota varmuuskopio ennen isoja muutoksia (kopioi `.db`-tiedosto) | Älä testaa tuhoavia komentoja ainoalla kopiolla |
| Pidä taulujen luonti `.sql`-tiedostossa | Älä luo rakennetta vain klikkailemalla, jos et voi toistaa sitä |
| Tallenna salasanat vain tiivisteinä (hash), esim. `bcrypt` tai `argon2` | Älä tallenna salasanoja selkotekstinä |
| Pidä `.db`-tiedosto poissa julkisesta versionhallinnasta, jos siinä on oikeaa dataa | Älä lataa henkilötietoja sisältävää tietokantaa GitHubiin |
 
## 13. Pikataulukko
 
| Tarkoitus | SQL |
|---|---|
| Taulun luonti | `CREATE TABLE nimi (id INTEGER PRIMARY KEY, sarake TEXT NOT NULL);` |
| Rivin lisäys | `INSERT INTO taulu (a, b) VALUES ('x', 1);` |
| Kaikki rivit | `SELECT * FROM taulu;` |
| Tietyt sarakkeet | `SELECT a, b FROM taulu;` |
| Rajaus | `... WHERE a = 'x' AND b > 3` |
| Tekstihaku | `... WHERE a LIKE 'K%'` |
| Tyhjä arvo | `... WHERE a IS NULL` |
| Järjestys | `... ORDER BY a DESC` |
| Rivimäärän rajaus | `... LIMIT 10` |
| Laskeminen | `SELECT COUNT(*), AVG(b) FROM taulu;` |
| Ryhmittely | `... GROUP BY a HAVING COUNT(*) > 1` |
| Taulujen yhdistäminen | `... JOIN toinen ON taulu.toinen_id = toinen.id` |
| Muutos | `UPDATE taulu SET a = 'y' WHERE id = 1;` |
| Poisto | `DELETE FROM taulu WHERE id = 1;` |
| Taulun poisto | `DROP TABLE taulu;` |
| Viiteavaimet käyttöön | `PRAGMA foreign_keys = ON;` |
 
## 14. Lisätietoa
 
- [SQLite Documentation](https://www.sqlite.org/docs.html): virallinen dokumentaatio
- [SQLite Tutorial](https://www.sqlitetutorial.net/): selkeät esimerkit vaiheittain
- [SQLBolt](https://sqlbolt.com/): interaktiiviset SQL-harjoitukset selaimessa
- [SQLite Online](https://sqliteonline.com/): kokeile kyselyjä ilman asennusta
- [DB Browser for SQLite](https://sqlitebrowser.org/): graafinen työkalu
- [DBeaver](https://dbeaver.io/): toinen graafinen työkalu
- [Python: sqlite3-moduuli](https://docs.python.org/3/library/sqlite3.html)
- [OWASP: SQL Injection](https://owasp.org/www-community/attacks/SQL_Injection): lisätietoa SQL-injektiosta