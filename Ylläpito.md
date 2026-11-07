# Ylläpito

Tämä sivu kuvaa SF-Bibliografian ylläpitotoiminnot: miten tietoja lisätään, muokataan ja poistetaan sekä mitä ylläpitäjän työkaluja sivustolla on.

## Ylläpitäjän oikeudet

Ylläpitäjä on tavallinen rekisteröitynyt käyttäjä, jolle on annettu ylläpito-oikeudet. Oikeuksia ei voi pyytää eikä antaa sivuston kautta, vaan ne asetetaan suoraan tietokantaan. Jos haluat ylläpitäjäksi, ota yhteyttä sivuston ylläpitoon.

Oikeudet luetaan kirjautumisen yhteydessä. Jos oikeuksia muutetaan, muutos tulee voimaan vasta, kun kirjaudut ulos ja uudelleen sisään.

Kun olet kirjautunut ylläpitäjänä, sivustolla näkyy tavalliseen käyttäjään verrattuna seuraavat lisäykset:

* **Ylläpito-valikko** päävalikossa (ks. [Ylläpitovalikko](#ylläpitovalikko)).
* **Toimintopainike** sivun oikeassa alakulmassa niillä sivuilla, joiden tietoja voi muokata: teokset, henkilöt, novellit, lehdet ja numerot, kustantajat, kirjasarjat, kustantajan sarjat, asiasanat ja palkinnot. Painikkeesta (**+**) aukeaa pystyrivi toimintoja, ja kunkin toiminnon nimi näkyy, kun hiiren vie kuvakkeen päälle. Alla olevassa kuvassa on teossivun toiminnot.
* **Muokkauskuvakkeet** sivujen sisällä, esimerkiksi painosten tiedoissa (muokkaa, kopioi ja poista painos).
* Teossivulla **Kirjasampo-asiasanojen tuonti** ja tieto siitä, milloin asiasanat on viimeksi tuotu (ks. [Asiasanat](Asiasanat)).
* Muutoshistoriassa **Poista**-sarake ja Tilastot-sivulla välilehdet **Kävijät** ja **Käynnit**.

![Teossivun toimintopainike avattuna, Muokkaa-toiminnon nimi näkyvissä](images/yllapito/toimintopainike.png)

Poistot kysyvät lähes aina vahvistuksen, mutta niitä **ei voi perua**. Poistettua tietoa ei saa takaisin sivuston kautta.

## Ylläpitovalikko

Ylläpito-valikko (ruuvitaltta- ja jakoavainkuvake) näkyy päävalikossa vain ylläpitäjille. Siinä on pikakomennot, joita tarvitsee usein riippumatta siitä, millä sivulla on.

![Ylläpito-valikko avattuna](images/yllapito/yllapitovalikko.png)

### Uusi teos

Avaa tyhjän teoslomakkeen. Kun teos on tallennettu, siirrytään uuden teoksen sivulle, jossa sille voi lisätä painoksia ja muita tietoja. Lomake on sama kuin teossivun toimintopainikkeen *Uusi teos*, ja se on kuvattu tarkemmin kohdassa [Teoksen lisääminen](#teoksen-lisääminen).

### Uusi henkilö

Avaa tyhjän henkilölomakkeen. Lomake on kuvattu kohdassa [Henkilön lisääminen ja muokkaaminen](#henkilön-lisääminen-ja-muokkaaminen).

Henkilöitä voi lisätä myös suoraan teoksen tai painoksen lomakkeelta kirjoittamalla tekijän nimen, jota ei vielä löydy. Erillistä henkilölomaketta tarvitaan lähinnä silloin, kun halutaan heti täyttää henkilön muut tiedot.

### Ylläpitotyökalut

Siirtyy [Ylläpitotyökalut-sivulle](#ylläpitotyökalut-sivu) (`/admin`).

## Ylläpitotyökalut-sivu

Ylläpitotyökalut-sivulle on koottu työkaluja, joilla löytää korjattavaa ja siivota tietokantaa. Kukin työkalu on omana korttinaan.

![Ylläpitotyökalut-sivun yläosa](images/yllapito/yllapitotyokalut.png)

### Satunnainen keskeneräinen teos

Hakee satunnaisia teoksia, joilta puuttuu valittuja tietoja. Tällä on helppo löytää täydennettävää, kun ei ole mitään tiettyä teosta mielessä.

Valitse puuttuvat tiedot, hakujen lukumäärä (1–100) ja paina *Hae teoksia*. Vasemman sarakkeen valinnat koskevat teosta ja oikean painoksia:

| Valinta | Teos löytyy, kun |
|---|---|
| Kuvaus | teokselle ei ole kirjoitettu kuvausta |
| Asiasanat | teoksella ei ole yhtään asiasanaa |
| Genret | teoksella ei ole yhtään genreä |
| Kieli | teoksen alkukieli puuttuu |
| Linkit | teoksella ei ole yhtään linkkiä |
| Novellit | teos on kokoelma, mutta siihen ei ole liitetty novelleja |
| Sivumäärä | jostain painoksesta puuttuu sivumäärä |
| Koko | jostain painoksesta puuttuu koko |
| Sidonta | jostain painoksesta puuttuu sidonta |
| Kuva | yhdelläkään painoksella ei ole kansikuvaa |

Kun valitaan useampi tieto, teokselta pitää puuttua ne kaikki. Painosten sivumäärä, koko ja sidonta ovat poikkeus: niistä riittää, että jostain painoksesta puuttuu jokin valituista. Jos mitään ei valita, haku palauttaa ihan mitä tahansa teoksia.

Tuloslistan otsikossa näkyy, montako teosta näytetään ja montako ehdot täyttäviä teoksia on kaikkiaan. Teoksen nimestä pääsee suoraan teossivulle. Uusi haku arpoo uudet teokset.

![Haku teoksista, joilta puuttuu kuvaus ja jonkin painoksen sivumäärä](images/yllapito/keskenerainen-teos.png)

### Kirjasampo-asiasanat tuomatta

Hakee satunnaisia teoksia, joille on lisätty linkki Kirjasampoon, mutta joille ei ole vielä kertaakaan tuotu Kirjasampo-asiasanoja. Valitse lukumäärä ja paina *Hae teoksia*. Teossivulla asiasanat tuodaan *Tuo Kirjasampo-asiasanat* -napilla, ks. [Asiasanat](Asiasanat#asiasanojen-lisääminen-teokselle).

Kun asiasanat on tuotu, teos ei enää näy tässä haussa, vaikka tuonti ei olisi lisännyt yhtään uutta asiasanaa. Jos kaikki teokset on käyty läpi, haku vastaa "Teoksia ei löytynyt".

### Samankaltaiset asiasanat

Listaa asiasanapareja, jotka voivat olla saman asiasanan kaksoiskappaleita (esim. *tv-sarjat* ja *tv-sarja*) tai muuten toisiinsa liittyviä. Ehdotukset tulevat taustalla ajettavasta vertailusta, ja kortin yläosassa kerrotaan, milloin vertailu on viimeksi päivittänyt ne.

![Samankaltaiset asiasanat -kortti](images/yllapito/samankaltaiset-asiasanat.png)

Ylärivin valinnoista näkee joko kaksoiskappale-ehdotukset, liittyvät asiasanat tai hylätyt ehdotukset. Kunkin parin kohdalla näkyy, kuinka monessa teoksessa, novellissa ja artikkelissa asiasanaa käytetään, millä perusteella pari on löytynyt sekä vertailun antamat pisteet (mitä lähempänä yhtä, sitä varmempi ehdotus). Rivin lopun painikkeilla parin voi merkitä tarkistetuksi, yhdistää, siirtää kaksoiskappaleista liittyviin (tai päinvastoin) tai hylätä, jolloin sitä ei enää ehdoteta.

Toiminnot on kuvattu tarkemmin kohdassa [Samankaltaiset asiasanat](#samankaltaiset-asiasanat-1) Asiasanat-osiossa.

### Teosten linkkien lähteet

Teosten linkeillä on lähde, esimerkiksi *Kirjasampo* tai *Wikipedia*. Lähde on teoslomakkeen linkin *Kuvaus*-kenttä, ja se näytetään linkin nimenä teossivulla. Tämä kortti listaa kaikki lähteet sekä sen, montako linkkiä ja teosta kullakin lähteellä on. Listaa voi rajata hakukentällä ja järjestää sarakkeiden otsikoista.

![Teosten linkkien lähteet -kortti](images/yllapito/linkkien-lahteet.png)

* **Linkkien katsominen:** rivin alussa olevasta nuolesta aukeaa lista lähteen linkeistä ja teoksista, joihin ne kuuluvat.
* **Uudelleennimeäminen:** valitse yksi lähde ja paina *Nimeä uudelleen*. Kirjoita uusi nimi; kaikki lähteen linkit saavat sen.
* **Yhdistäminen:** valitse kaksi tai useampia lähteitä (esim. *Wikipedia* ja *fi.wikipedia.org*) ja paina *Yhdistä valitut*. Valitse jokin valittujen lähteiden nimistä tai kirjoita uusi. Kaikki valittujen lähteiden linkit saavat tämän nimen.
* **Poisto:** rivin lopun roskakori poistaa lähteen **ja kaikki sen linkit** kaikista teoksista. Vahvistusikkuna kertoo, montako linkkiä ja teosta poisto koskee. Poistoa ei voi perua.

Lähde *(ei lähdettä)* tarkoittaa linkkejä, joiden kuvaus on tyhjä. Ne kannattaa nimetä, koska muuten linkillä ei ole teossivulla näkyvää nimeä.

## Teokset
### Teoksen lisääminen
### Teoksen muokkaaminen
### Kokoomateoksen ja novellien muokkaaminen
### Painokset
#### Uusi painos
#### Painoksen muokkaaminen ja kopioiminen
#### Kansikuvat
### Palkinnot
### Hinnat

## Henkilöt
### Henkilön lisääminen ja muokkaaminen
### Kuva
### Palkinnot
### Henkilön poistaminen

## Novellit
### Novellin muokkaaminen
### Palkinnot

## Lehdet
### Lehden lisääminen ja muokkaaminen
### Numeron lisääminen ja muokkaaminen
### Artikkelit ja novellit
### Kansikuvat
### Lehden ja numeron poistaminen

## Kustantajat ja sarjat
### Kustantajat
### Kirjasarjat
### Kustantajan sarjat

## Asiasanat
### Asiasanan muokkaaminen
### Asiasanojen yhdistäminen
### Asiasanan poistaminen
### Samankaltaiset asiasanat
### Kirjasampo-asiasanojen tuonti

## Palkinnot
### Palkinnon lisääminen ja muokkaaminen
### Voittajien tuonti

## Kuvat

## Muutoshistoria

## Tilastot
### Kävijät
### Käynnit
