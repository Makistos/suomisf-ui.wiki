# Ylläpito

Tämä sivu kuvaa SF-Bibliografian ylläpitotoiminnot: miten tietoja lisätään, muokataan ja poistetaan sekä mitä ylläpitäjän työkaluja sivustolla on.

## Ylläpitäjän oikeudet

Ylläpitäjä on tavallinen rekisteröitynyt käyttäjä, jolle on annettu ylläpito-oikeudet. Oikeuksia ei voi pyytää eikä antaa sivuston kautta, vaan ne asetetaan suoraan tietokantaan. Jos haluat ylläpitäjäksi, ota yhteyttä sivuston ylläpitoon.

Oikeudet luetaan kirjautumisen yhteydessä. Jos oikeuksia muutetaan, muutos tulee voimaan vasta, kun kirjaudut ulos ja uudelleen sisään.

Käyttäjätunnuksia ei hallita sivuston kautta. Rekisteröityminen luo aina tavallisen käyttäjän, eikä ylläpitäjäkään voi sivustolla luoda, muokata tai poistaa käyttäjiä. Unohtuneen salasanan käyttäjä vaihtaa itse kirjautumissivun linkistä *Unohtuiko salasana?*.

Kun olet kirjautunut ylläpitäjänä, sivustolla näkyy tavalliseen käyttäjään verrattuna seuraavat lisäykset:

* **Ylläpito-valikko** päävalikossa (ks. [Ylläpitovalikko](#ylläpitovalikko)).
* **Toimintopainike** sivun oikeassa alakulmassa niillä sivuilla, joiden tietoja voi muokata: teokset, henkilöt, novellit, lehdet ja numerot, kustantajat, kirjasarjat, kustantajan sarjat, asiasanat ja palkinnot. Painikkeesta (**+**) aukeaa pystyrivi toimintoja, ja kunkin toiminnon nimi näkyy, kun hiiren vie kuvakkeen päälle. Alla olevassa kuvassa on teossivun toiminnot.
* **Muokkauskuvakkeet** sivujen sisällä, esimerkiksi painosten tiedoissa (muokkaa, kopioi ja poista painos).
* Teossivulla **Kirjasampo-asiasanojen tuonti** ja tieto siitä, milloin asiasanat on viimeksi tuotu (ks. [Asiasanat](Asiasanat)).
* Teossivulla painike **Samankaltaisia teoksia** (ks. [Samankaltaiset teokset](#samankaltaiset-teokset)). Se on toistaiseksi vain ylläpitäjien testikäytössä.
* Muutoshistoriassa **Poista**-sarake (ja *Avaa muutoshistoria* -ikkunassa rivikohtainen roskakori, joka kysyy vahvistuksen) ja Tilastot-sivulla välilehdet **Kävijät** ja **Käynnit**.

![Teossivun toimintopainike avattuna, Muokkaa-toiminnon nimi näkyvissä](images/yllapito/toimintopainike.png)

Poistot kysyvät lähes aina vahvistuksen, mutta niitä **ei voi perua**. Poistettua tietoa ei saa takaisin sivuston kautta.

### Muokkausikkunat

Kaikki lisäys- ja muokkauslomakkeet (teos, painos, henkilö, novelli, palkinnot, kirjasarja, kustantajan sarja, kustantaja, lehti, numero, asiasana) sekä novellien ja kokoomateoksen osien valinta ja painoksen hinnat toimivat samoin:

* **Tallentamattomat muutokset eivät katoa huomaamatta.** Jos suljet ikkunan Esc-näppäimellä, ruksista tai *Peruuta*-painikkeesta, kun lomakkeessa on tallentamattomia muutoksia, sivu kysyy *Hylätäänkö muutokset?* ja kertoo, mitä kenttiä muutit. *Jatka muokkausta* palaa lomakkeeseen, *Hylkää muutokset* sulkee ikkunan. Myös sivun uudelleenlataus tai välilehden sulkeminen kysyy ensin. (Selaimen Takaisin-painike ei vielä kysy.)
* **Peruuta ja Tallenna ovat aina näkyvissä** ikkunan alareunassa, vaikka lomake olisi pitkä. Leveällä näytöllä alareunassa lukee myös, mitä on muutettu tallentamatta (esim. *2 muutosta tallentamatta: Alaotsikko, Muuta*), ja muutetun kentän vasemmassa reunassa on sininen viiva. Uutta tietoa lisättäessä painike kertoo, mitä se tekee: *Lisää teos*, *Lisää painos*, *Lisää henkilö* jne. Painoksen hinnoilla on omat painikkeensa rivien alla.
* **Onnistunut tallennus sulkee ikkunan** ja kertoo sen ruudun kulmassa: *Tallennettu*, uudesta tiedosta esim. *Teos lisätty*.
* **Epäonnistunut tallennus ei sulje ikkunaa.** Syy näkyy ikkunan yläreunassa, ja kirjoittamasi tiedot ovat tallessa; korjaa ja tallenna uudelleen.
* **Painikkeet ovat pois käytöstä tallennuksen ajan** (*Tallennetaan…*), joten yksi painallus tallentaa kerran.
* **Ikkunan otsikko kertoo, mitä muokataan:** ylempänä toiminto (*Muokkaa teosta*, *Novellit*), alla tiedon nimi. Ikkuna on leveällä näytöllä 760 pikseliä leveä ja puhelimessa koko näytön kokoinen.
* **Kenttien nimet ovat kenttien yläpuolella** aina samassa paikassa, olipa kenttä tyhjä tai täytetty. Pakolliset kentät on merkitty tähdellä (*). Tekijä-, linkki- ja aliasriveillä on sarakkeiden nimet; rivi lisätään *Lisää tekijä* (*Lisää linkki*, *Lisää alias*) -painikkeella ja poistetaan rivin roskakorista.
* **Kuvauksen muokkaimessa** ovat lihavointi, kursiivi, linkki, luettelot ja *Poista muotoilu*, joka poistaa myös toisesta lähteestä liitetyt värit ja fontit.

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
| Sidonta | jostain painoksesta puuttuu sidonta tai se on *Ei tietoa/muu* |
| Kuva | yhdelläkään painoksella ei ole kansikuvaa |

Kun valitaan useampi tieto, teokselta pitää puuttua ne kaikki. Painosten sivumäärä, koko ja sidonta ovat poikkeus: niistä riittää, että jostain painoksesta puuttuu jokin valituista. Jos mitään ei valita, haku palauttaa ihan mitä tahansa teoksia.

Tuloslistan otsikossa näkyy, montako teosta näytetään ja montako ehdot täyttäviä teoksia on kaikkiaan. Teoksen nimestä pääsee suoraan teossivulle. Uusi haku arpoo uudet teokset.

![Haku teoksista, joilta puuttuu kuvaus ja jonkin painoksen sivumäärä](images/yllapito/keskenerainen-teos.png)

### Kirjasampo-asiasanat tuomatta

Hakee satunnaisia teoksia, joiden Kirjasampo-tiedoissa on tekemistä. Valitse ensin haku:

* **Asiasanat tuomatta**: teokset, joille on lisätty linkki Kirjasampoon, mutta joille ei ole vielä kertaakaan tuotu Kirjasampo-asiasanoja.
* **Ei Kirjasampo-linkkiä**: teokset, joilla ei ole linkkiä Kirjasampoon. Pois jätetään teokset, joilla on asiasana *puuttuu_kirjasammosta*; lisää se teokselle, jota ei löydy Kirjasammosta, niin teos ei tule enää tässä haussa vastaan. Asiasanan voi nimetä uudelleen, haku tunnistaa sen silti.

Valitse lukumäärä ja paina *Hae teoksia*. Teossivulla asiasanat tuodaan *Tuo Kirjasampo-asiasanat* -napilla, ks. [Asiasanat](Asiasanat#asiasanojen-lisääminen-teokselle). Jos teokselta puuttuu Kirjasampo-linkki, sen voi lisätä samassa ikkunassa, ks. [Kirjasampo-asiasanojen tuonti](#kirjasampo-asiasanojen-tuonti).

![Kirjasampo-asiasanat tuomatta -kortti, haku Ei Kirjasampo-linkkiä](images/yllapito/kirjasampo-ei-linkkia.png)

### Kirjasampo: puuttuvat

Tarkistaa, onko Kirjasampo lisännyt teoksia, joilla on asiasana *puuttuu_kirjasammosta*. Paina *Aloita tarkistus*. Tarkistus käy läpi merkittyjen teosten kirjoittajat:

* Jos kirjoittajalla on Kirjasampo-linkki, luetaan hänen Kirjasampo-sivunsa teosluettelo.
* Jos linkkiä ei ole, kirjoittajaa haetaan Kirjasammosta nimellä. Kun samanniminen henkilö löytyy, hänelle tallennetaan Kirjasampo-linkki (muutoshistoriaan tarkistuksen aloittajan nimissä), jolloin seuraava tarkistus ei hae häntä enää. Jos henkilöä ei löydy, hänen teoksensa ovat yhä Kirjasammosta poissa.
* Teokset, joilla ei ole kirjoittajaa, haetaan nimellä. Niiden löydöissä lukee *vain nimi*, koska tekijää ei ole voitu tarkistaa.

Sivulla näkyy, montako teosta ja tekijää tarkistettavana on nyt ja montako teoksista on tekijättömiä. Kirjasampoon tehdään yksi haku minuutissa, joten tarkistus kestää useita tunteja. Se jatkuu palvelimella, vaikka sivun sulkee, ja jatkaa siitä mihin jäi, jos palvelin käynnistetään uudelleen. Kerrallaan voi olla käynnissä vain yksi tarkistus. Kaikki ylläpitäjät näkevät käynnissä olevan tarkistuksen edistymisen, aloittajan ja aloitusajan, ja sen voi keskeyttää *Keskeytä*-napilla. Muuten sivulla näkyy, milloin edellinen tarkistus tehtiin ja mitä se löysi.

Löytyneet-listassa on teos, sen kirjoittaja ja linkki teokseen Kirjasammossa. Tarkistus ei muuta teoksia itse. Kun löytö on oikea, paina sen kohdalla *Lisää linkki ja poista asiasana*: teokselle lisätään löydetty Kirjasampo-linkki (ellei sillä jo ole Kirjasampo-linkkiä) ja siltä poistetaan asiasana *puuttuu_kirjasammosta*. Molemmat muutokset kirjataan muutoshistoriaan napin painajan nimissä. *Vain nimi* -löydöissä katso ensin Kirjasammosta, että kyse on samasta teoksesta. Käsitelty löytö näkyy listassa yliviivattuna ja merkinnällä *(käsitelty)*.

Kun asiasanat on tuotu, teos ei enää näy tässä haussa, vaikka tuonti ei olisi lisännyt yhtään uutta asiasanaa. Jos kaikki teokset on käyty läpi, haku vastaa "Teoksia ei löytynyt".

### Samankaltaiset asiasanat

Listaa asiasanapareja, jotka voivat olla saman asiasanan kaksoiskappaleita (esim. *tv-sarjat* ja *tv-sarja*) tai muuten toisiinsa liittyviä. Ehdotukset tulevat taustalla ajettavasta vertailusta, ja kortin yläosassa kerrotaan, milloin vertailu on viimeksi päivittänyt ne.

![Samankaltaiset asiasanat -kortti](images/yllapito/samankaltaiset-asiasanat.png)

Ylärivin valinnoista näkee joko kaksoiskappale-ehdotukset, liittyvät asiasanat tai hylätyt ehdotukset. Kunkin parin kohdalla näkyy, kuinka monessa teoksessa, novellissa ja artikkelissa asiasanaa käytetään, millä perusteella pari on löytynyt sekä vertailun antamat pisteet (mitä lähempänä yhtä, sitä varmempi ehdotus). Rivin lopun painikkeilla parin voi merkitä tarkistetuksi, yhdistää, siirtää kaksoiskappaleista liittyviin (tai päinvastoin) tai hylätä, jolloin sitä ei enää ehdoteta.

Toiminnot on kuvattu tarkemmin kohdassa [Samankaltaiset asiasanat](#samankaltaiset-asiasanat-1) Asiasanat-osiossa.

### Teosten linkkien lähteet

Teosten linkeillä on lähde, esimerkiksi *Kirjasampo* tai *Wikipedia*. Lähde on teoslomakkeen linkin *Sivusto*-kenttä, ja se näytetään linkin nimenä teossivulla. Tämä kortti listaa kaikki lähteet sekä sen, montako linkkiä ja teosta kullakin lähteellä on. Listaa voi rajata hakukentällä ja järjestää sarakkeiden otsikoista.

![Teosten linkkien lähteet -kortti](images/yllapito/linkkien-lahteet.png)

* **Linkkien katsominen:** rivin alussa olevasta nuolesta aukeaa lista lähteen linkeistä ja teoksista, joihin ne kuuluvat.
* **Uudelleennimeäminen:** valitse yksi lähde ja paina *Nimeä uudelleen*. Kirjoita uusi nimi; kaikki lähteen linkit saavat sen.
* **Yhdistäminen:** valitse kaksi tai useampia lähteitä (esim. *Wikipedia* ja *fi.wikipedia.org*) ja paina *Yhdistä valitut*. Valitse jokin valittujen lähteiden nimistä tai kirjoita uusi. Kaikki valittujen lähteiden linkit saavat tämän nimen.
* **Poisto:** rivin lopun roskakori poistaa lähteen **ja kaikki sen linkit** kaikista teoksista. Vahvistusikkuna kertoo, montako linkkiä ja teosta poisto koskee. Poistoa ei voi perua.

Lähde *(ei lähdettä)* tarkoittaa linkkejä, joiden kuvaus on tyhjä. Ne kannattaa nimetä, koska muuten linkillä ei ole teossivulla näkyvää nimeä.

## Teokset

Teos on kirjallinen teos riippumatta siitä, monessako painoksessa se on julkaistu. Teokseen kuuluvat mm. nimeke, alkuperäinen nimeke, kirjoittaja, genret ja asiasanat. Painoksella taas on omat tietonsa, kuten kustantaja, vuosi, kääntäjä, sivumäärä ja kansikuva (ks. [Painokset](#painokset)).

Teoksen toiminnot löytyvät teossivun [toimintopainikkeesta](#ylläpitäjän-oikeudet) oikeasta alakulmasta. Toiminnot ovat alhaalta ylöspäin: *Uusi teos*, *Muokkaa*, *Poista*, *Palkinnot*, *Uusi painos*, *Muokkaa novelleja*, *Muokkaa kokoomateosta* ja *Hinnat*.

### Teoksen lisääminen

Uuden teoksen voi lisätä joko [Ylläpito-valikosta](#ylläpitovalikko) tai minkä tahansa teossivun toimintopainikkeen *Uusi teos* -toiminnolla. Molemmat avaavat saman, tyhjän teoslomakkeen kuin muokkaus (ks. seuraava kohta).

Pakollisia tietoja ovat **nimeke**, **julkaisuvuosi** ja **tyyppi** (romaani, kokoelma jne.). Julkaisuvuosi on teoksen ensimmäisen julkaisun vuosi, eli käännöksen kohdalla alkuteoksen ilmestymisvuosi.

Kun teos tallennetaan (*Lisää teos*), sille luodaan automaattisesti **ensimmäinen painos**, jolle kopioidaan teoksen nimeke, alaotsikko ja julkaisuvuosi. Siirry tallennuksen jälkeen teossivulle ja täydennä painoksen tiedot, kuten kustantaja ja kääntäjä (ks. [Painoksen muokkaaminen ja kopioiminen](#painoksen-muokkaaminen-ja-kopioiminen)). Huomaa, että käännöksen painosvuosi on yleensä eri kuin teoksen julkaisuvuosi.

Ennen lisäämistä kannattaa tarkistaa haulla, ettei teosta ole jo tietokannassa.

### Teoksen muokkaaminen

Toimintopainikkeen *Muokkaa* avaa teoslomakkeen. Ikkunan otsikossa näkyy teoksen nimi, ja lomake on jaettu osiin: *Perustiedot*, *Kirjasarja*, *Tekijät*, *Luokittelu*, *Kuvaus* ja *Linkit*. Saman lomakkeen saa auki myös henkilösivun teoslistasta, ks. [Teosten muokkaaminen henkilösivulta](#teosten-muokkaaminen-henkilösivulta).

![Teoksen muokkauslomake](images/yllapito/teoksen-muokkaus.png)

| Kenttä | Sisältö |
|---|---|
| Nimeke | Teoksen suomenkielinen nimi. |
| Alaotsikko | Mahdollinen alaotsikko. |
| Alkuperäinen nimeke | Alkuteoksen nimi. Voi olla tyhjä kotimaisilla teoksilla. |
| Julkaisuvuosi | Teoksen ensimmäinen julkaisuvuosi millä tahansa kielellä. |
| Kieli | Alkuteoksen kieli. |
| Kirjasarja | Sarja, johon teos kuuluu (esim. *Jules Vernen romaanit*). Kirjasarja kuvaa teosten yhteyttä, kustantajan sarja on painoksen tieto. |
| Kirjasarjan numero (*Numero*) | Teoksen numero sarjassa sellaisena kuin se näytetään, esim. *8* tai *1A*. |
| Kirjasarjan järjestys (*Järjestys*) | Numero, jonka mukaan sarjan teokset järjestetään. Tarvitaan vain, jos lukujärjestys poikkeaa numerosta; muuten tyhjä. Teoksella, joka ei kuulu sarjaan, kenttä on tyhjä, ja tallennus tyhjentää vanhan arvon 0. |
| Tyyppi | Valinta: romaani, kokoelma, sarjakuva, tietokirja, vihko tai kokoomateos. |
| Tekijät | Teoksen tekijät rooleineen: kirjoittaja, toimittaja tai esiintyy (kun henkilö esiintyy teoksessa, esim. elämäkerrat). *Lisätieto*-kenttään voi kirjoittaa lisätietoa. Rivi lisätään *Lisää tekijä* -painikkeella ja poistetaan rivin roskakorista. |
| Genret | Yksi tai useampi järjestelmän genreistä; kaikki genret näkyvät valintoina, ja valinta tehdään napsauttamalla. |
| Asiasanat | Asiasanat valitaan kirjoittamalla ja valitsemalla ehdotuksista. Uuden asiasanan saa kirjoittamalla sen nimen ja valitsemalla ehdotuksista *Lisää uusi: …*. Katso asiasanojen periaatteet sivulta [Asiasanat](Asiasanat). |
| Linkit | Linkit teosta käsitteleville sivuille, esim. Kirjasampoon tai Wikipediaan: *Osoite* ja *Sivusto*. Sivusto on linkin lähde, ja se näytetään linkin nimenä (ks. [Teosten linkkien lähteet](#teosten-linkkien-lähteet)). Rivi lisätään *Lisää linkki* -painikkeella ja poistetaan rivin roskakorista. |
| Kuvaus | Teoksen kuvaus muotoiltuna tekstinä. |
| Kuvauksen lähde | Mistä kuvaus on peräisin, jos se ei ole itse kirjoitettu. |
| Muuta | Muut teosta koskevat tiedot. |

Tekijän nimeä kirjoitettaessa lomake ehdottaa tietokannassa olevia henkilöitä. Jos kirjoitat nimen, jota ei löydy, tallennus luo samalla uuden henkilön. Tarkista siis ensin, ettei henkilö ole kannassa eri kirjoitusasulla. Nimet kirjoitetaan muodossa *Sukunimi, Etunimi*.

Painosten tekijät (kääntäjä, kansikuvan tekijä, kuvittaja, päätoimittaja) lisätään painoksen lomakkeella, ei tässä.

### Teoksen poistaminen

Toimintopainikkeen *Poista* poistaa teoksen vahvistuksen jälkeen. Poisto vie mukanaan **kaikki teoksen painokset** ja muut teokseen liittyvät tiedot, eikä sitä voi perua. Jos tarkoitus on poistaa vain yksi painos, käytä painoksen poistoa (ks. [Painokset](#painokset)).

### Kokoomateoksen ja novellien muokkaaminen

**Novellit.** Kokoelmalle ja antologialle lisätään novellit toiminnolla *Muokkaa novelleja*. Valitse ensin henkilö, jolloin *Novelli*-valikkoon tulevat hänen novellinsa, valitse novelli ja paina *Lisää*. Jos novellia ei vielä ole tietokannassa, *Uusi* avaa novellilomakkeen. Novellien järjestystä muutetaan vasemman reunan nuolilla, ja rivin **×** poistaa novellin kokoelmasta (itse novelli jää tietokantaan). Lopuksi paina *Tallenna*.

![Kokoelman novellien muokkaus](images/yllapito/novellien-muokkaus.png)

Novellit liitetään teokseen, jolloin ne näkyvät kaikissa sen painoksissa. Jos jonkin painoksen sisältö poikkeaa muista, painoksen omat novellit ja artikkelit voi määrittää painoksen *Novellit ja artikkelit* -kuvakkeesta (näkyy vain, jos teoksella on novelleja).

**Kokoomateos.** Kokoomateos on teos, joka koostuu kokonaisista muista teoksista, esim. kaikki Narnia-kirjat yhdessä niteessä. Sen osat valitaan toiminnolla *Muokkaa kokoomateosta* samaan tapaan kuin novellit: valitse henkilö ja teos ja paina *Lisää*. Osien järjestystä voi muuttaa nuolilla tai vetämällä. Kunkin osan *Selitys*-kenttään voi kirjoittaa, miten teos kokoomateoksessa esiintyy (esim. lyhennettynä). Lopuksi paina *Tallenna*.

![Kokoomateoksen osien muokkaus](images/yllapito/kokoomateos.png)

Kokoomateoksen sivulla osat näkyvät otsikon *Sisältää teokset* alla, ja kunkin osan sivulla on vastaavasti *Myös teoksessa* -linkki kokoomateokseen.

### Samankaltaiset teokset

Teossivun oikeassa sarakkeessa on painike **Samankaltaisia teoksia**, joka avaa listan teoksen kahdeksasta samankaltaisimmasta teoksesta. Kunkin kohdalla on kansikuva, nimeke, kirjoittaja ja julkaisuvuosi. Nimekkeen perässä oleva kysymysmerkki (*Miksi samankaltainen?*) avaa teoksen perustelut, ja samassa kohdassa oleva rasti sulkee ne; oletuksena ne ovat piilossa. Perusteluissa on ensin kaksi vahvinta syytä, esimerkiksi *Yhteinen alagenre: korkea fantasia · Samankaltainen kuvaus*. Jos teoksilla on vähintään kaksi yhteistä aihetta, ne näytetään aina (enintään neljä).

Syiden alla on kolme riviä lukuja, joiden avulla tuloksia voi arvioida. Ikkunan yläreunan ohjeteksti kertoo kysymysmerkistä ja selittää rivit:

1. **Asiasanat**, **Kuvaus**, **Genre** ja **Vuosi**: kunkin tekijän painotettu osuus ja suluissa sen oma arvo (0–1). Osuudet lasketaan yhteen, ja summa on rivin lopussa. Esimerkiksi *Vuosi 0,01 (0,52)* tarkoittaa, että vuodet ovat melko lähellä toisiaan, mutta vuosi vaikuttaa tulokseen vain vähän. Asiasanat ja kuvaus on skaalattu niin, että keskimääräinen teospari saa 0 ja samankaltaisimmat 1.
2. Asiasanojen osuus jaettuna tyypeittäin (Aihe, Alagenre, Tyyli, Aika, Toimija, Paikka), samoin osuus ja suluissa tyypin oma arvo. Lopussa *ei yhteisiä* luettelee tyypit, joita on ainakin toisella teoksella mutta joissa teoksilla ei ole yhteisiä asiasanoja: ne eivät vaikuta osuuteen, mutta laskevat asiasanojen arvoa. Siksi tyyppien omat arvot voivat olla pienempiä kuin ensimmäisen rivin asiasanojen arvo, joka on lisäksi skaalattu.
3. **Pisteet**, jotka järjestävät listan: summa kerrottuna kattavuudella (kuinka suuri osa vertailusta oli käytettävissä) sekä tarvittaessa kertoimella *sama sarja* (0,25) tai *ikäryhmä* (0,50, nuorten ja aikuisten kirja).

Painike näkyy toistaiseksi vain ylläpitäjille, jotta tuloksia voi arvioida ennen kuin ne avataan kaikille. Jos teokselle ei ole laskettu samankaltaisia teoksia, painiketta ei näy.

![Samankaltaisia teoksia -ikkuna](images/yllapito/samankaltaiset-teokset.png)

Samankaltaiset teokset lasketaan kaikille teoksille, joilla on vähintään 20 sanan kuvaus. Suositeltavaksi teos tulee vasta, kun sillä on lisäksi vähintään kolme asiasanaa (Lista-tyyppisiä asiasanoja ei lasketa). Teoksen, jolla on vähän asiasanoja, lista perustuu siis lähinnä kuvaukseen, genreen ja vuoteen, eikä teosta näy muiden listoilla. Kun teokselle lisätään kuvaus tai kolmas asiasana, muutos näkyy seuraavassa laskennassa. Vertailussa painavat:

* **asiasanat** tyypeittäin: eniten aihe ja alagenre, sitten tyyli, vähiten aika, toimija ja paikka. Harvinainen yhteinen asiasana painaa selvästi enemmän kuin yleinen (esim. kahden teoksen yhteinen aihe noin kolme kertaa enemmän kuin *seikkailu*). Myös yhteinen alagenre ja tyyli painavat harvinaisuutensa mukaan: yleinen *dystopia* tai *seikkailu* noin kolmanneksen siitä, mitä harvinainen. Runsaasti asiasanoitettu teos ei häviä vertailussa, ja vain yhdellä teoksella olevat asiasanat jätetään pois, koska niitä ei voi olla yhteisiä.
* **kuvaus**: kuvausten merkitysten samankaltaisuus (monikielinen kielimalli).
* **genre** vähemmän ja **julkaisuvuosi** vain vähän: se ratkaisee lähinnä lähes tasaväkiset.

Lisäksi samaan kirjasarjaan kuuluvia teoksia näytetään vain yksi ja muista sarjoista enintään yksi kustakin, samalta kirjailijalta enintään kaksi. Lastenkirjoja suositellaan vain lastenkirjoille ja tietokirjoja vain tietokirjoille, ja nuorten kirjan ja aikuisten kirjan samankaltaisuus puolitetaan. Kirjailija tai nimeke ei itsessään lisää samankaltaisuutta.

Listoja ei lasketa sivua avattaessa. Ne laskee taustalla ajettava ohjelma `scripts/work_similarity.py`, joka ajetaan tarvittaessa, esimerkiksi asiasanoitusten jälkeen. Jos tiedot eivät ole muuttuneet edellisestä ajosta, ohjelma ei tee mitään. Muokattu teos näkyy siis listoilla vasta seuraavan ajon jälkeen.

### Sovitukset

Teossivun *Sovitukset*-osiossa näkyvät teoksesta tehdyt elokuvat ja tv-sarjat. Ne muodostetaan teoksen linkeistä: TMDb-, Wikipedia- ja Wikidata-linkeistä luetaan sovituksen tiedot (tyyppi, nimet, ohjaajat tai kanavat, vuodet), ja saman sovituksen IMDb-, Elonet- ja Internet Archive -linkit näytetään samalla rivillä. Osio näkyy teoksille, joilla on asiasana *elokuva* tai *tv-sarja*.

**Lisää sovitus** (uudella teossivulla Sovitukset-otsikon vieressä tai ylläpitolaatikossa, vanhalla sivulla pikavalikossa) hakee sovituksen Wikidata-tunnisteella (esim. *Q114819*) tai suomen- tai englanninkielisen Wikipedia-sivun osoitteella. Esikatselun jälkeen *Tallenna* lisää teokselle suomenkielisen Wikipedia-sivun linkin tai, jos sellaista ei ole, englanninkielisen. Jos kummallakaan kielellä ei ole sivua, lisätään Wikidata-linkki. Teokselle lisätään tarvittaessa myös asiasana *elokuva* tai *tv-sarja*. Jos tunniste tai sivu onkin kirjan tai novellin eikä elokuvan tai sarjan (esim. *Q968314*, *Rita Hayworth ja Shawshankin vankila*), ikkuna kertoo sen ("… ei ole elokuva eikä sarja. Siihen perustuvat:") ja näyttää painikkeina ne elokuvat ja sarjat, jotka Wikidatan mukaan perustuvat siihen (nimi, vuosi ja laji, esim. *Rita Hayworth – avain pakoon (1994, elokuva)*). Painike vaihtaa elokuvan tunnisteen kenttään ja hakee esikatselun saman tien.

**Muokkaa sovituksia** (Sovitukset-otsikon vieressä tai pikavalikossa, kun teoksella on sovituksia) avaa ikkunan, jossa on teoksen kaikki sovitukset:

* **Lisääminen:** *Lisää Wikidatasta / Wikipediasta* avaa Lisää sovitus -ikkunan. *Lisää linkillä* avaa tyhjän kortin, johon voi kirjoittaa yhden tai useamman linkin (TMDb, Wikipedia, Wikidata, IMDb, Elonet tai Internet Archive).
* **Muokkaaminen:** *Muokkaa* avaa sovituksen kortin. Linkkejä voi lisätä (*+ Linkki*) ja poistaa. Tyypin, nimet, ohjaajat tai kanavat (pilkulla erotettuina) ja vuodet voi kirjoittaa käsin. Kentän alla näkyy, mitä lähteessä on (*Lähde: …* tai *Lähteessä ei tietoa*), ja ↺ palauttaa lähteen tiedon. Käsin kirjoitetut tiedot ovat sovituksen, eivät teoksen: ne näkyvät kaikilla teoksilla, joilla on sama sovitus (kortti kertoo, montako niitä on), eikä lähteen uudelleenluku kumoa niitä.
* **Poistaminen:** *Poista sovitus* poistaa sovituksen linkit tältä teokselta. Muut teokset eivät muutu. Kun poistettava on teoksen viimeinen sovitus, vahvistusikkunassa on valinta (oletuksena päällä), joka poistaa myös asiasanan *elokuva* tai *tv-sarja*.

**Kirjasarjan sovitukset.** Jos elokuva tai sarja perustuu koko kirjasarjaan, sen linkit lisätään kirjasarjalle eikä jokaiselle kirjalle: kirjasarjan sivulla (uudella sivulla *Sovitukset*-osion otsikon vieressä tai pikavalikossa, vanhalla sivulla pikavalikossa) ovat samat *Lisää sovitus*- ja *Muokkaa sovituksia* -ikkunat, ja Lisää sovitus antaa kirjasarjalle asiasanan *elokuva* tai *tv-sarja*. Kirjasarjan sovitus näkyy sarjan ja sen alasarjojen jokaisen teoksen sivulla rivillä *Kirjasarjan sovitus: <sarja>*, vaikkei teoksella olisi asiasanaa, ja Sovitukset-sivulla yhtenä kirjasarjan rivinä, jonka otsikko kertoo sarjan ja alasarjojen kirjojen määrän (*kirjasarja · 8 teosta*) ja jonka kuvana on sarjan ensimmäisen kannellisen kirjan kansi (sarjan omat kirjat sarjanumeron mukaan ennen alasarjojen kirjoja; numero 0, kuten kokoomateos tai oheiskirja, ja numeroimattomat kirjat numeroitujen jälkeen ilmestymisjärjestyksessä). *Perustuu teoksiin* luettelee vain kirjat, joilla on yhteinen oma linkki samaan elokuvaan. Ylläpidon työkalu *Sovitukset: linkit puuttuvat* ei listaa kirjaa, jonka kirjasarjalla (tai sarjalla, johon se kuuluu) on sovituslinkki. Teoksen Muokkaa sovituksia -ikkunassa kirjasarjan linkit ja sovituksen tiedot näkyvät harmaina (*Muokkaa kirjasarjan sivulla*); teoksen omat linkit samaan sovitukseen voi poistaa siellä. Jos elokuva on linkitetty sekä kirjaan että sen kirjasarjaan, sitä muokataan kirjasarjan sivulla: kirjan Muokkaa sovituksia -ikkunassa sovituksen tiedot ovat lukittuja ja yhteinen linkki näkyy harmaana kirjasarjan linkkinä. Sen vieressä oleva *Poista teoksen oma linkki* poistaa vain kirjan oman kopion linkistä; kirjasarjan linkki ja sovitus kirjan sivulla säilyvät.

**Novellin sovitukset.** Jos elokuva tai sarja perustuu novelliin (esim. *Rita Hayworth ja Shawshankin vankila*), sen linkit lisätään novellille eikä kokoelmalle: novellin sivulla (uudella sivulla *Sovitukset*-osion otsikon vieressä tai, kun sovituksia ei vielä ole, pikavalikossa; vanhalla sivulla pikavalikossa) ovat samat *Lisää sovitus*- ja *Muokkaa sovituksia* -ikkunat, ja Lisää sovitus antaa novellille asiasanan *elokuva* tai *tv-sarja*. Linkit voi lisätä myös novellilomakkeen *Linkit*-osassa. Novellin sovitus näkyy jokaisen kokoelman ja antologian sivulla, jossa novelli on, rivillä *Novellista: <novelli>*, vaikkei kokoelmalla olisi asiasanaa, ja Sovitukset-sivulla novellin rivinä kirjailijan teosten joukossa (*Kokoelmissa:* luettelee kokoelmat). Kokoelman Muokkaa sovituksia -ikkunassa novellin sovitus näkyy harmaana (*Muokkaa novellin sivulla*): sitä muokataan novellin sivulla; kokoelman oman kopion samasta linkistä voi poistaa kokoelman ikkunassa (*Poista teoksen oma linkki*). Jos sama elokuva on linkitetty myös novellin kokoelman kirjasarjaan, se näkyy kirjasarjan sovituksena.

Jos toinen ylläpitäjä on muuttanut sovitusta sillä välin, tallennus ilmoittaa *Sovitus on muuttunut, avaa lomake uudelleen.* ja ikkuna lukee sovitukset uudelleen. Muutokset näkyvät teoksen muutoshistoriassa (*Linkit*, *Sovitus*).

Teoslomakkeessa lisätty Wikipedia-linkki on tavallinen linkki (yleensä kirjan oma artikkeli), eikä siitä lueta sovitusta. Elokuvan tai sarjan Wikipedia-sivu kannattaa siksi lisätä Lisää sovitus- tai Muokkaa sovituksia -ikkunassa. Taustalla ajettava ohjelma lukee päivittäin uudelleen vielä käynnissä olevat sarjat ja lukemiset, jotka epäonnistuivat.

### Painokset

Teossivun *Painokset*-välilehdellä ovat teoksen kaikki painokset. Ylläpitäjän painoskohtaiset kuvakkeet (muokkaa, kopioi, poista) näkyvät vain, kun painos näytetään yksinään. Näkymissä *Lyhyt* ja *Tiivistetty* samankaltaiset painokset yhdistetään yhdeksi riviksi, eikä niitä voi muokata. Valitse siksi näkymä **Kaikki**, kun haluat muokata painoksia.

![Painoksen ylläpitokuvakkeet: muokkaa, kopioi ja poista](images/yllapito/painoksen-kuvakkeet.png)

#### Uusi painos

Toimintopainikkeen *Uusi painos* avaa tyhjän painoslomakkeen, jossa nimeksi ja vuodeksi on valmiiksi täytetty teoksen tiedot. Lomake on sama kuin muokkauksessa (ks. alla).

Jos uusi painos on lähes samanlainen kuin jokin olemassa oleva, kopiointi on yleensä nopeampaa.

#### Painoksen muokkaaminen ja kopioiminen

Kynäkuvake avaa painoslomakkeen. Ikkunan otsikossa näkyy, mitä painosta muokataan (*Muokkaa painosta* ja sen alla esim. *Kapteeni Nemo, 1. painos 1935*), ja lomake on jaettu osiin: *Painos*, *Kustantaja ja sarja*, *Tekijät*, *Kirja esineenä* sekä *Lähde ja tila*.

![Painoksen muokkauslomake](images/yllapito/painoksen-muokkaus.png)

| Kenttä | Sisältö |
|---|---|
| Nimi, Alaotsikko | Painoksen nimi, jos se poikkeaa teoksen nimestä. |
| Kustantaja | Valitaan tietokannan kustantajista. |
| Vuosi | Painoksen julkaisuvuosi. |
| Painopaikka | Painotalo tai -paikka. |
| Painos, Laitos | Painoksen ja laitoksen numero. Laitos muuttuu, kun tekstiä tai käännöstä muutetaan, esim. uusi suomennos. Saman laitoksen uusintapainokset ovat painoksia 1, 2, 3 jne. |
| Kustantajan sarja, Numero | Kustantajan sarja (esim. *Kariston nuorisonkirjoja*) ja numero siinä. |
| ISBN | Painoksen ISBN. |
| Tekijät | Painoksen tekijät: kääntäjä, kansikuvan tekijä, kuvittaja tai päätoimittaja. |
| Sivuja, Korkeus | Sivumäärä ja kirjan korkeus senttimetreinä. |
| Sidonta | Valinta: *Ei tietoa/muu*, *Nidottu* tai *Sidottu*. |
| Kansipaperi, Ylivetokannet | Valinta: *On*, *Ei* tai *Ei tiedossa*. |
| Muuta | Muut tiedot. |
| Lähde | Tiedon lähde. Vanhoissa painoksissa tähän on tallennettu alkuperäisen bibliografian rivi. Lähde näytetään sellaisena kuin se näkyy (nimi lihavoituna); *Muokkaa lähdettä* avaa tekstin, jossa muotoilu on HTML-merkintöinä, esim. `<b>nimi</b>`. |
| Tarkastettu kirjasta | Merkitään, kun painoksen tiedot on tarkistettu kirjasta. Tarkastettu painos näytetään ylläpitäjälle merkinnällä *Tarkastettu*. |

**Kopioi painos** (kaksi paperia -kuvake) luo painoksesta tarkan kopion heti, ilman lomaketta. Kopioon tulevat kaikki painoksen tiedot, tekijät, novellit, kansikuvat, linkit ja hinnat. Muokkaa sen jälkeen jompaakumpaa painosta ja muuta ainakin painoksen numero ja vuosi.

**Poisto** (roskakori) poistaa painoksen vahvistuksen jälkeen. Teoksen viimeistä painosta ei voi poistaa; poista silloin koko teos.

#### Kansikuvat

Jos painoksella ei ole kansikuvaa, painoksen kohdalla on ylläpitäjälle *Lisää kuva* -painike, josta valitaan kuvatiedosto koneelta tai puhelimesta (puhelimessa myös kameralla otettu kuva). Kuva tallentuu heti valinnan jälkeen.

Palvelin pienentää tai suurentaa kuvan tallennettaessa tasan 500 pikselin korkuiseksi; leveys muuttuu samassa suhteessa. Pienennys tehdään laadukkaasti (pikselien keskiarvoistus), joten teksti pysyy terävänä; valmiiksi 500 pikselin korkuista JPEG-kuvaa ei muuteta. Selain muuntaa muut kuvamuodot JPEGiksi, joten myös PNG-kuvat ja kuvakaappaukset käyvät, ja pienentää yli 2000 pikselin korkuiset ja yli 900 kt:n kuvat (esim. puhelinkuvat) ennen lähetystä, koska palvelin ottaa vastaan enintään 1 Mt kerrallaan. Jos selain ei osaa lukea kuvaa (esim. HEIC-kuva Android-puhelimessa), sivulle tulee virheilmoitus; muunna kuva silloin JPEG-muotoon. Jos palvelin ei osaa lukea kuvaa, tulee virhe *Kuvaa ei voitu lukea* eikä mitään tallenneta. Alle 500 pikselin korkuinen kuva suurennetaan ja näyttää siksi sumealta, joten käytä mieluummin isompaa kuvaa. Jos samanniminen kuva on jo palvelimella (puhelimet antavat usein kaikille kuville saman nimen), uuden kuvan nimeen lisätään numero, eikä vanha kuva korvaudu.

Olemassa olevan kuvan toiminnot saa auki napsauttamalla kuvaa hiiren oikealla painikkeella:

* **Lisää kuva** lisää painokselle toisen kuvan, esim. takakannen. Kuvien välillä liikutaan kuvan reunojen nuolilla. Toiminto näkyy vain, kun kaikki näytetyt kuvat kuuluvat samaan painokseen.
* **Poista kuva** poistaa näkyvissä olevan kuvan heti, ilman vahvistusta.
* **Kopioi osoite** kopioi kuvan osoitteen leikepöydälle.

![Kansikuvan valikko](images/yllapito/kansikuvan-valikko.png)

Kosketusnäytöllä (puhelin, tabletti) hiiren oikeaa painiketta ei ole, joten kuvan alla on ylläpitäjälle kaksi painiketta: **+** lisää kuvan ja roskakori poistaa näkyvissä olevan kuvan. Poisto kysyy vahvistuksen.

### Palkinnot

Toimintopainikkeen *Palkinnot* avaa teoksen palkintojen listan. Kullakin rivillä on vuosi, palkinto ja kategoria (sarakkeiden nimet näkyvät rivien yläpuolella). Palkinto valitaan kirjoittamalla, ja kategorialistassa ovat vain ne valitun palkinnon kategoriat, jotka koskevat teoksia. *Lisää palkinto* lisää uuden rivin ja roskakori poistaa rivin. Muutokset tallentuvat vasta *Tallenna*-painikkeesta.

![Teoksen palkinnot](images/yllapito/teoksen-palkinnot.png)

Palkinnon voittajat voi tuoda myös kerralla palkinnon sivulta, ks. [Voittajien tuonti](#voittajien-tuonti).

### Hinnat

Teoksille voi kerätä käytettyjen kirjojen hintoja antikvariaattien verkkokaupoista. Hinnat tallennetaan painoksille, ja painoksen €-kuvake näyttää ne kaikille kirjautuneille käyttäjille.

**Hintojen haku teokselle.** Toimintopainikkeen *Hinnat* avaa hakuikkunan:

1. Valitse ylhäältä lähde (Antikvaari, Antikka, Antikvariaatti, Lukuhetki tai Kampin kirjakauppa).
2. Etsi ikkunan alaosan haulla lähteen tuotteita, jotka vastaavat teosta, ja liitä ne teokseen *Lisää*-painikkeella. Liitetyt tuotteet näkyvät kohdassa *Linkitetyt tuotteet*. *Lisätty*-painikkeesta liitoksen voi poistaa.
3. Paina *Hae hinnat*. Järjestelmä hakee linkitettyjen tuotteiden myynti-ilmoitukset ja yrittää tunnistaa, mihin painokseen kukin kuuluu.
4. Tarkista rivit. Jokaisella rivillä on hinta, kunto (K1–K5), myyjä ja tunnistettu painos. Painoksen ja laitoksen voi korjata käsin, ja *Sisällytä*-valinnasta rivin voi jättää pois.
5. Paina *Tallenna*. Rivit, joille ei löytynyt painosta tai joiden tunnistus on liian epävarma, ohitetaan.

![Haetut hinnat ennen tallennusta](images/yllapito/hinnat-haettu.png)

*Hylätyt*-kohdassa ovat tuotteet, jotka on merkitty kuulumattomiksi teokseen. Niitä ei käytetä hintahaussa, mutta *Palauta*-painikkeella ne saa takaisin.

**Painoksen hinnat.** Painoksen €-kuvake avaa painoksen tallennetut hinnat. Värit kertovat, kuinka varmasti ilmoitus on tunnistettu juuri tähän painokseen. Ylläpitäjä voi muokata ja poistaa rivejä sekä lisätä hinnan käsin *Lisää hinta* -painikkeella. Käsin lisätessä voi liittää ilmoituksen osoitteen ja painaa *Hae*, jolloin tiedot täytetään sivulta. Muuten lähde, kunto ja hinta täytetään itse.

![Painoksen hinnat](images/yllapito/painoksen-hinnat.png)

## Henkilöt

Henkilöitä ovat kaikki tekijät: kirjoittajat, kääntäjät, toimittajat, kansikuvien tekijät, kuvittajat jne. Henkilösivun toimintopainikkeessa ovat alhaalta ylöspäin *Uusi henkilö*, *Muokkaa*, *Poista*, *Palkinnot* ja *Kuva*.

![Henkilösivun yläosa: kuva ja salanimet](images/yllapito/henkilosivu.png)

### Uudet sivut ja vanhat sivut

Sivuston uudet sivut ovat kaikkien käytössä 8.12.2026 alkaen. Vanhat sivut ovat yhä tallella: ylläpitäjä vaihtaa sivun vanhaan versioon ja takaisin pikanäppäimellä **Vaihto+U** (ei silloin, kun kirjoitat tekstikenttään). Valinta koskee yhtä sivutyyppiä kerrallaan (esimerkiksi vanha teossivu ei vaihda henkilösivua) ja säilyy selaimessa, kunnes vaihdat takaisin. Sivuilla ei ole vaihtopainiketta, ja muut kuin ylläpitäjät näkevät aina uudet sivut. Alla kuvataan uudet sivut; vanhoja sivuja koskevat maininnat (”vanhalla sivulla”) ovat niitä varten.

### Uusi henkilösivu

Uudella sivulla on samat tiedot ja ylläpitotoiminnot (toimintopainike, kynäpainike teosten perässä) kuin vanhalla, mutta eri ulkoasu: yläosassa nimi, tiedot ja *Tuotanto*-rivi (kirjat, painokset, novellit ja artikkelit sekä palkinnot), kuvaus suljettuna (*Näytä kuvaus* avaa sen), välilehdet määrineen ja välilehden sisällä rajaimet. Rivi *Tekijä* rajaa kirjat ja novellit tekijän mukaan: henkilön oma nimi, kukin salanimi ja kukin yhteistyö (monet yhteistyöt yhtenä valintana *Yhdessä muiden kanssa*). Sivupalkin *Genret*-palkit rajaavat kirjalistat (teokset, tietokirjat ja muut kirjat) genren mukaan, kun genrejä on useampi: napsautus näyttää vain sen genren kirjat ja avaa tarvittaessa välilehden, jolla niitä on; uusi napsautus, genren poisto tulosrivillä tai *Tyhjennä* poistaa rajauksen. Nimen mukaan järjestetty lista on ryhmitelty samoin, ja yhdessä kirjoitetun teoksen rivillä lukee *yhdessä* ja kanssakirjoittajat. Omistamasi kirjan nimen edessä on tähti, muistilistalla olevan kirjanmerkki. Välilehti *Henkilöstä* kokoaa kirjat ja artikkelit, joissa henkilö esiintyy tai joiden aiheena hän on. Valinnat (välilehti, rooli, rajaimet, järjestys, näkymä) ovat osoitteessa, joten linkki avaa saman näkymän.

### Uusi teossivu

Myös painoslinkit (*/editions/…*) avautuvat teossivulla, sillä versiolla, joka teossivulle on valittu.

Uudella sivulla on samat tiedot ja ylläpitotoiminnot kuin vanhalla. Yläosassa ovat kansi, nimi, alkuteos ja tiedot (alkuteoksen kieli ja vuosi, tyyppi, genre, alalaji, palkinnot, sarja edellisine ja seuraavine teoksineen, lisätiedot), sivupalkissa lukumerkintä, linkit, Kirjasampo-asiasanojen tuonti ja muutoshistoria. Muut asiasanat ja kuvaus ovat suljettuina: painike *Asiasanat ja kuvaus* avaa ne. Kokoelman tai antologian novellit ovat *Sisältö*-otsikon alla suljettuina: painike *Näytä sisältö* (suluissa novellien määrä) avaa listan. Jos teoksen painoksilla on useampi kansikuva, kannen napsautus avaa gallerian, jossa ovat kaikki kannet painoksineen. Kansikuvan hiiren oikean painikkeen valikossa ovat kuten vanhalla sivulla *Lisää kuva*, *Poista kuva* ja *Kopioi osoite* (pääkansi, painosrivien pikkukuvat ja galleria); yhdistetyn rivin kuvassa ei ole *Lisää kuva* -toimintoa. Kosketusnäytöllä ja painokselle, jolla ei ole kantta, painosrivin ylläpitotoiminnoissa on *Kansikuvat*: ikkuna, jossa painoksen kannet ovat poisto- ja kopiointipainikkeineen ja *Lisää kuva* yhdelle tai useammalle tiedostolle. Linkistä *Vaihda pääkuva* kannen alla voi valita, minkä kannen teossivu näyttää kaikille (*Oletus* on ensimmäisen painoksen kansi); valinta näkyy teoksen muutoshistoriassa. Painostaulukon kansikuvan napsautus avaa samoin rivin kaikki kannet, jos niitä on useampi (kuvan kulmassa on niiden määrä). *Painokset*-taulukossa painokset ovat oletuksena laitoksittain; nuolesta rivi avautuu painoksiksi, joilla kullakin on oma kansikuvansa sekä omat omistus- ja ylläpitopainikkeet (kapealla näytöllä ⋯-valikossa). Suomentajien, kansitaiteilijoiden ja kuvittajien nimet ovat linkkejä henkilösivuille. Painoksen rivillä on ensin poikkeava nimi lihavoituna, sitten kustantaja ja sarja, suomentajat, muut tekijät ja lopuksi lisätiedot. Kansipaperi ja ylivetokannet näkyvät sidonnan yhteydessä. Yhdistetyllä rivillä on vain painosten yhteiset tiedot: poikkeava nimi lihavoituna, kustantaja kerran ja sen sarjat omilla riveillään, suomentajat sekä sidonta, kansipaperi ja ylivetokannet; painopaikat, lisätiedot, sivumäärät ja muut tekijät näkyvät avattujen painosten riveillä. Ryhmittely ja valittu painos ovat osoitteessa.


### Uusi etusivu

Myös etusivusta on uusi versio, jonka kaikki näkevät. Uudella etusivulla on haku (sama *Vain nimet* -asetus kuin valikon haussa), bibliografian laajuus yhtenä lauseena linkkeineen, *Bibliografiasta löytyy* -kortti, jossa pikkukansista valitaan näytettävä kirja ja *Arvo uudet* hakee uudet, viimeisimmät lisäykset hyllyssä nimineen ja tekijöineen sekä *Selaa*-hakemisto kaikkiin osiin. Hyllyn kannen päälle jäävä hiiri avaa saman teoskortin kuin Kirjaehdotuksissa; kortti kertoo, mikä painos lisättiin.

### Uusi novellisivu

Myös novellisivusta on uusi versio, jonka kaikki näkevät. Uudella sivulla on samat ylläpitotoiminnot (toimintopainike: *Muokkaa*, *Palkinnot*, *Poista*) kuin vanhalla. Yläosassa ovat kirjoittaja, nimi, alkuteos ja tiedot (tyyppi, genre, suomentaja, palkinnot, asiasanat). *Julkaistu*-osa luettelee kirjat ja lehdet vanhimmasta alkaen, yksi rivi kirjaa kohden: painosten vuodet ovat linkkejä painoksiin, ja omistamasi painoksen vuoden edessä on tähti. *Suomennokset*-taulukko näyttää kaikki saman novellin suomennokset rinnakkain (suomentaja, ensimmäinen julkaisuvuosi ja julkaisut). Jos suomennoksilla on eri alkuteoksen vuosi, taulukon yläpuolella on ylläpitäjille huomautus tarkistettavaksi.

### Uusi kustantajasivu

Kustantajaluettelosta (`/publishers`) on uusi versio, jonka kaikki näkevät. Sivun alussa on kustantajien määrä ja viisi suurinta. Taulukossa on kustantajan nimi (ja virallinen nimi, jos se poikkeaa), painosten määrä, toimintavuodet ja aikajana, jossa kaikki kustantajat ovat samalla akselilla. Kustantaja, jolla ei ole kirjoja, kertoo mitä lehteä se julkaisee. Nimihaku rajaa listaa kirjoitettaessa (nimen tai virallisen nimen minkä tahansa sanan alusta), *Toiminut*-vuosilla näkyvät tuolloin toimineet kustantajat (*Rajaa* tai Enter), ja *Piilota ilman painoksia* piilottaa kirjattomat. Sarakkeiden otsikoista lista järjestyy; puhelimella järjestys valitaan *Järjestys*-valikosta. Kaikki valinnat ovat osoitteessa.

### Uusi kustantajan sivu

Myös yksittäisen kustantajan sivusta (`/publishers/…`) on uusi versio, jonka kaikki näkevät. Alussa ovat nimi, virallinen nimi, painosten ja teosten määrä vuosineen, sarjojen ja lehtien määrä, kuvaus ja linkit. Vieressä on genrejakauma teoksina (ei painoksina; teoksella voi olla useampi genre): kuusi suurinta ja loput painikkeesta. Genren napsautus näyttää vain sen genren teosten painokset; uusi napsautus poistaa rajauksen. *Painokset*-välilehdellä on kustantajan jokainen painos omana rivinään vanhimmasta alkaen vuosiotsikoiden alla, esimerkiksi ”Ursula K. Le Guin: Pimeyden vasen käsi (The Left Hand of Darkness, 1969). Hain-sarja. Suom. Kalevi Nyytäjä. Sci-fi -sarja.” (teoksen kirjasarja ennen suomentajaa, kustantajan sarja lopussa) Uusintapainos tai uusi laitos kertoo sen (”2. painos”, ”2. laitos”), ja omistamasi painoksen edessä on tähti. Hakukentällä rajataan tekijän tai nimen mukaan, *Vuodet*-kentillä painovuosien mukaan, ja *Vain ensipainokset* näyttää vain teosten ensimmäiset suomenkieliset painokset (1. laitos, 1. painos); järjestyksen voi vaihtaa (uusin ensin, nimi, tekijä), ja *Kannet*-painike näyttää samat painokset kansikuvina, kunkin kansikuvan kerran: useamman painoksen yhteisen kannen alla on painosten määrä ja vuodet (esimerkiksi ”28 painosta, 1985–2012”), ja kansi vie niistä ensimmäiseen. Painoksia näytetään 100 kerrallaan (50 tai 200 valittavissa). Kirjautunut käyttäjä näkee listan yläpuolella, montako rajauksen painoksista hän omistaa ja montako on hänen muistilistallaan. *Sarjat*-välilehdellä on kustantajan sarjat painosmäärineen ja vuosineen, ja *Lehdet*-välilehdellä sen lehdet. Ylläpitäjän muokkaus- ja poistotoiminnot ovat oikeassa alakulmassa kuten ennenkin. Kaikki valinnat ovat osoitteessa.

### Uusi kirjasivu

Myös kirjahakemistosta (*Kirjat*, `/bookindex`) on uusi versio, jonka kaikki näkevät. Uusi sivu näyttää heti kaikki teokset tekijöittäin ryhmiteltyinä, 200 kerrallaan (50 tai 100 valittavissa). Lista on pelkkää tekstiä ilman kansikuvia: nimi ja suluissa alkuteos ja sen vuosi, sitten ensimmäinen painos (sarja, suomentaja, kustantaja, vuosi, kustantajan sarja) ja jokainen muu painos omalla rivillään laitoksittain, esimerkiksi ”2. laitos: Suom. Jarkko Laine. Otava 1977.” Painoksen nimi näkyy, jos se poikkeaa teoksen nimestä, ja suomentajat, jos ne poikkeavat edellisen rivin suomentajista. Painos, joka eroaa jostain saman laitoksen jo näytetystä rivistä vain painosnumeron ja vuoden osalta, jätetään pois, ellei se ole omistamasi tai muistilistallasi. Suomentajien järjestyksellä ei ole väliä, ja painos, jolle ei ole merkitty suomentajaa, lasketaan laitoksensa suomennokseksi; omistamasi painoksen vuoden edessä on tähti, muistilistallasi olevan kirjanmerkki. Rajaukset ovat aina näkyvissä: tekijä, nimi, alkuperäinen nimi, alkuteoksen julkaisuvuodet, painovuodet (mikä tahansa painos), kansallisuus, tyypit, genret ja tekijän sukunimen alkukirjain. Tekstikentät haetaan Enterillä tai *Hae*-painikkeella; tyypit, genret, kansallisuus ja kirjaimet päivittävät tulokset heti. Tulokset voi järjestää ja näyttää ilman tekijäryhmittelyä, jolloin rivi alkaa tekijällä. Kaikki valinnat ovat osoitteessa, joten linkki avaa saman haun. *Tilastot tästä hausta* avaa listan yläpuolelle koko haun tilastot (ei vain näkyvän sivun): kuinka monta haun teosta kuuluu kuhunkin genreen ja 50 yleisintä asiasanaa teosmäärineen. Tilastot päivittyvät rajausten mukana, ja *Piilota tilastot* sulkee ne.

### Uusi tietokirjasivu

Tietokirjasivusta (`/nonfiction`) on uusi versio, jonka kaikki näkevät. Se on sama sivu kuin uusi kirjasivu, mutta näyttää vain tietokirjat eikä siinä ole tyyppirajausta. Muut rajaukset, järjestys, ryhmittely, sivutus ja *Tilastot tästä hausta* toimivat samoin.

### Uusi asiasanasivu ja asiasanan sivu

Asiasanaluettelosta (`/tags`) ja asiasanan sivusta (`/tags/:id`) on uudet versiot, jotka kaikki näkevät. Luettelossa on välilehti kullekin ryhmälle (Alalajit, Tyylit, Aiheet, Hahmot ja olennot, Paikat, Aika, Listat ja sovitukset) määrineen; se avautuu Alalajeista. Isot ryhmät (Aiheet, Hahmot ja olennot, Paikat) näytetään kirjain kerrallaan, A:sta alkaen; *Kaikki* näyttää koko ryhmän ja *0–9* nimet, jotka alkavat numerolla. Haku nimellä (Enter) etsii koko ryhmästä ja päivittää välilehtien määrät. Järjestys on nimen mukaan tai *Yleisimmät ensin*; määrä on teokset, novellit ja artikkelit yhteensä, kuten vanhassa luettelossa. Ylläpitäjä näkee myös käyttämättömät asiasanat harmaina, määränä 0, siivousta varten. Kaikki valinnat ovat osoitteessa.

Asiasanan sivulla ovat nimi, ryhmä, teosten, novellien ja artikkelien määrät ja kuvaus; pitkä kuvaus avautuu kokonaan painikkeesta *Näytä koko kuvaus*. Samankaltaiset asiasanat ovat sivun reunassa. Välilehdet ovat Teokset, Novellit ja Artikkelit. Teokset näytetään samana listana kuin uudella kirjasivulla (järjestys, ryhmittely tekijöittäin, sivutus, *Tilastot tästä hausta*). Valinta *Myös samankaltaisten asiasanojen teokset* lisää listaan samankaltaisten asiasanojen teokset, ja teoksessa, jossa on vain samankaltainen asiasana, lukee mikä (”Samankaltainen asiasana: solarpunk”). Muokkaus, yhdistäminen ja poisto ovat oikean alakulman valikossa kuten vanhalla sivulla.

### Uudet lehtisivut

Lehtiluettelosta (`/magazines`), lehden sivusta (`/magazines/:id`) ja numerosivusta (`/issues/:id`) on uudet versiot, jotka kaikki näkevät. Luettelossa ovat lehden nimi, tyyppi, vuodet ja numeroiden määrä taulukkona; jokaisen sarakkeen otsikko järjestää. Lehtiä voi hakea nimellä ja rajata tyypin ja *Vain luetteloidut* -valinnan mukaan. Lehti, jonka numeroita ei ole luetteloitu, sanoo sen.

Lehden sivulla ovat julkaisija (linkkinä), numeroiden määrä ja vuodet, ISSN sekä päätoimittaja viimeisimmästä numerosta, jossa päätoimittaja on merkitty. Numerot näytetään vuosittain pelkkinä numeroina (*Lista*) tai kansikuvina (*Kannet*). Numerosivulla ovat kansikuva, lehti, päätoimittaja, kansikuvan tekijä, sivumäärä ja koko, edellinen ja seuraava numero nimeltä sekä sisältö tyypeittäin taulukkoina (nimi, kirjoittaja, suomentaja). *Lehden järjestys* näyttää sisällön yhtenä taulukkona siinä järjestyksessä, jossa se on lehdessä (ja *Artikkelit ja novellit* -ikkunan listassa), tyyppi kunkin nimen alla; valinta on osoitteessa. Ylläpitäjän valikot ja kansikuvan lisäys ja poisto toimivat kuten nykyisillä sivuilla.

### Uudet palkintosivut

Palkintoluettelosta (`/awards`) ja palkintosivusta (`/awards/:id`) on uudet versiot, jotka kaikki näkevät. Luettelossa kotimaiset ja ulkomaiset palkinnot ovat omina taulukkoinaan: nimi ja kuvauksen alku, vuodet, voittajien ja luokkien määrä; jokainen sarake järjestää. Palkintoja voi hakea nimellä ja rajata kotimaisiin tai ulkomaisiin. *Lisää palkinto* on luettelon yläosassa.

Palkintosivulla ovat voittajien määrä ja vuodet, kuvaus (pitkä avautuu painikkeesta *Näytä koko kuvaus*), linkit ja ulkomaisilla palkinnoilla huomautus siitä, että vain suomennetut teokset luetellaan. Luokkapalkista voi valita yhden luokan; voittajat ovat taulukossa vanhimmasta uusimpaan (*Vuosi*-otsikosta toisin päin), nimet etunimi ensin. Muokkaus ja voittajien tuonti ovat oikean alakulman valikossa kuten vanhalla sivulla.

### Uusi henkilöluettelo

Henkilöluettelosta (`/people`) on uusi versio, jonka kaikki näkevät. Rajaukset ovat taulukon yläpuolella: nimi (sanan alusta, Enter tai *Hae*), kansallisuus, syntymävuodet, rooli (Kirjoittajat, Kääntäjät, Toimittajat, Kansitaiteilijat, Kuvittajat) ja nimen alkukirjain. Taulukossa ovat nimi, elinvuodet, kansallisuus, määrät ja roolit; määräsarakkeet seuraavat roolia (esim. Kääntäjät: *Käännöksiä*, Kansitaiteilijat: *Kansia*). Jokainen sarake järjestää kumpaankin suuntaan, tyhjät arvot viimeisinä. Kaikki valinnat ovat osoitteessa. Nimetön henkilötietue näkyy vain ylläpitäjille merkinnällä ”nimetön henkilö (id …)”, jotta sen voi korjata. Määrät ovat henkilön omia tekijyyksiä; ”Esiintyy” ei ole rooli eikä määrä.

### Uudet kustantajien sarjojen sivut

Kustantajien sarjojen luettelosta (`/pubseries`) ja sarjan sivusta (`/pubseries/:id`) on uudet versiot, jotka kaikki näkevät. Luettelossa ovat sarjan nimi, kustantaja, kirjojen määrä ja vuodet; sarjoja voi hakea nimellä ja kustantajalla, ja jokainen sarake järjestää. Sarjan sivulla ovat kustantaja, kirjojen määrä ja vuodet sekä tieto siitä, onko sarja numeroitu, genret ja sarjan yleisimmät kirjoittajat. Genren napsautus näyttää vain sen genren kirjat, kun genrejä on useampi; uusi napsautus tai genren poisto määrärivillä poistaa rajauksen. Kirjat ovat sarjan järjestyksessä: numeroidussa sarjassa numeron mukaan (numero rivin alussa), muuten ilmestymisjärjestyksessä vuosikymmenittäin. Järjestyksen voi vaihtaa kirjoittajan tai nimen mukaan, ja *Kannet* näyttää kansikuvat. Muokkaus ja poisto ovat oikean alakulman valikossa; poisto on käytössä vain, kun sarjassa ei ole kirjoja.

### Uudet kirjasarjojen sivut

Kirjasarjojen luettelosta (`/bookseries`) ja kirjasarjan sivusta (`/bookseries/:id`) on uudet versiot, jotka kaikki näkevät. Luettelossa ovat nimi (alasarjalla myös pääsarja), alkuperäinen nimi, kirjoittajat, kirjojen määrä ja vuodet; sarjoja voi hakea nimellä tai kirjoittajalla ja rajata pääsarjoihin. Sarjan sivulla ovat kirjoittaja, kirjojen määrä, ensimmäisen suomennoksen vuosi ja kustantajat, alasarjat kortteina sekä kirjat lukujärjestyksessä numero rivin alussa. Kirja, joka on ilmestynyt suomeksi ennen aiempia osia, on merkitty ”ennen aiempia osia”. Sivun *Genret*-palkit rajaavat kirjat genren mukaan, kun genrejä on useampi; uusi napsautus tai genren poisto määrärivillä poistaa rajauksen. Järjestyksen voi vaihtaa suomennosjärjestykseen tai nimen mukaan, ja *Kannet* näyttää kansikuvat numeroineen. Uusi sarja, muokkaus ja poisto ovat oikean alakulman valikossa; poisto on käytössä vain, kun sarjassa ei ole kirjoja.

Kirjasarjalla voi olla asiasanoja. Sarjalomakkeen *Asiasanat*-kenttä toimii kuten teoslomakkeella: asiasanat valitaan kirjoittamalla ja ehdotuksista, ja uuden saa valitsemalla *Lisää uusi: …*. Sarja näkyy asiasanan sivulla *Kirjasarjat*-luettelossa, ja asiasanan käyttömäärään lasketaan mukaan myös sarjat. Asiasanaa, jota jokin kirjasarja käyttää, ei voi poistaa; yhdistäminen siirtää myös sarjojen asiasanat.

### Uusi novellihakemisto

Novellihakemistosta (`/shortstoryindex`) on uusi versio, jonka kaikki näkevät. Se näyttää heti kaikki novellit ja artikkelit sivuittain (25 tai 50), ja rajaukset ovat aina näkyvissä: henkilö (kaikki roolit tai valittu rooli: kirjoittaja, suomentaja, esiintyy), nimi, alkuperäinen nimi, vuodet, lehti, tyypit ja *Vain palkitut*. Tekstikentät haetaan Enterillä tai *Hae*-painikkeella; tyypit ja valinnat päivittävät tulokset heti. Haettu henkilö on lihavoitu, ja jos hän ei ole tekstin kirjoittaja, rivillä lukee miksi teksti on mukana (esim. ”Sinisalo: esiintyy”). Palkitussa tekstissä on pokaalimerkki. Kaikki valinnat ovat osoitteessa. Uudella lehden sivulla linkki *Kaikki lehden novellit ja artikkelit* avaa hakemiston lehdellä rajattuna.

### Uudet käyttäjäsivut ja ylläpitosivu

Käyttäjän sivusta (`/users/:id`), käyttäjäluettelosta (`/users`) ja ylläpitosivusta (`/admin`) on uudet versiot; käyttäjäsivut näkevät kaikki, ylläpitosivun vain ylläpitäjät. Käyttäjän sivulla on välilehdet Kokoelma, Muistilista, Luetut ja Tilastot määrineen; listat ovat sivuittain (25 tai 50), ja niitä voi hakea, järjestää ja rajata kunnon tai mielipiteen mukaan. Hinnan perässä lukee, kuinka hyvin hinta vastaa painosta. Oman sivun omistaja voi ladata listan CSV-tiedostona, ja sivu kertoo, että listat näkyvät kaikille. Tilastoissa ovat määrät, kokoelman arvo erittelyineen sekä genret, kustantajat ja painovuodet palkkeina. Ylläpitosivulla työkalujen valintapainikkeet ovat rivissä sivun yläosassa, ja kerrallaan näkyy yksi työkalu; valinta on osoitteessa (esim. `/admin?tyokalu=asiasanaparit`). Yläreunassa ovat pikatoiminnot Uusi teos, Uusi henkilö, Muutokset ja Käyttäjät.

### Palaute

Uuden ylläpitosivun ensimmäinen työkalu on **Palaute**: käyttäjien ja vierailijoiden viestit ylläpidolle (päävalikon *Palaute*). Työkalun painikkeessa ja *Ylläpito*-valikon perässä näkyy lukemattomien viestien määrä. Vasemmalla on viestilista (oletuksena avoimet eli *Lukematta*, *Luettu* ja *Vastattu*; rajaus tilan ja aiheen mukaan), oikealla valittu viesti. Kaikki valinnat ovat osoitteessa, esim. `/admin?tyokalu=palaute&tila=lukematta&viesti=12`.

* Viestin avaaminen merkitsee sen luetuksi. Viestissä näkyvät aihe, sivu, jota se koskee (linkkinä), lähettäjä ja viestit kuvineen. Viestien teksti näytetään aina tekstinä.
* **Kirjautuneelle käyttäjälle** vastataan sivulla: *Vastaa käyttäjälle* (teksti ja enintään kolme kuvaa), jolloin tila on *Vastattu* ja vastaus näkyy käyttäjän *Omissa viesteissä*. Käyttäjän uusi vastaus palauttaa viestin tilaan *Lukematta*.
* **Vierailijalle** vastataan omasta sähköpostista: osoite on linkki, joka avaa oman sähköpostiohjelmasi. Merkitse viesti sitten *Merkitse vastatuksi*. Ilman sähköpostia vierailijalle ei voi vastata.
* *Valmis* päättää käsittelyn; *Avaa uudelleen* palauttaa viestin luetuksi.
* **Ylläpidon keskustelu** on vain ylläpitäjille näkyvä muotoiltu teksti (*Tallenna keskustelu*); sen alla näkyy, kuka tallensi viimeksi ja milloin.
* *Poista henkilötiedot* poistaa viestin sähköpostiosoitteen ja kuvat, mutta teksti, sivu ja keskustelu jäävät. *Poista viesti* poistaa kaiken. Molemmat kysyvät varmistuksen.

Uudesta viestistä ja käyttäjän vastauksesta lähtee ilmoitus ylläpidon Discord-kanavalle, jos se on otettu käyttöön; ilmoituksessa ei ole sähköpostiosoitetta eikä kuvia.

### Uudet uusimpien lisäysten ja muutosten sivut

Uusimmista lisäyksistä (`/latest`) ja muutoksista (`/changes`) on uudet versiot, jotka kaikki näkevät. Sivut linkittävät toisiinsa yläreunassa. Uusimmissa lisäyksissä ovat välilehdet Teokset, Painokset, Novellit, Henkilöt ja Kannet, uusin ensin; *Näytä seuraavat 20* lisää listaan. Muutossivulla on palkki jokaiselle 30 päivästä (palkista pääsee sen päivän muutoksiin), rajaukset nimellä, tyypillä ja toiminnolla sekä ylläpitäjille käyttäjällä. Muutokset näytetään päivittäin: kohde, muutetut kentät, käyttäjä (vain ylläpitäjille) ja toiminto; *Historia* avaa teoksen muutoshistorian. *Vanhemmat muutokset* hakee aiemmat päivät. Muut kuin ylläpitäjät eivät näe uudessa syötteessä käyttäjien nimiä eivätkä vanhoja arvoja.

### Uusi tilastosivu

Tilastosivusta (`/stats`) on uusi versio, jonka kaikki näkevät. Sisältö on sama kuin vanhalla sivulla (samat välilehdet ja kaaviot, avoin välilehti osoitteessa), uudessa ulkoasussa.

### Uusi hakutulossivu

Päävalikon hakukenttä on sama molemmilla sivuversioilla. Sivulla on oma hakukenttä, *Parhaat osumat* (kunkin tyypin paras tulos kansikuvineen) ja välilehdet: *Kaikki* näyttää viisi parasta kustakin tyypistä, ja tyypin välilehdellä tulokset voi järjestää osuvuuden, nimen tai vuoden mukaan. Hakusana on korostettu, ja useassa tuloksessa toistuva kuvaus näytetään vain kerran. Jos tuloksia ei ole, sivu ehdottaa, mitä kokeilla.

### Uusi Tietoja sivustosta -sivu

Tietoja sivustosta -sivusta (`/faq`) on uusi versio, jonka kaikki näkevät. Kysymykset ovat luettelona vastausten vieressä (puhelimella niiden yläpuolella), ja jokaisella vastauksella on oma osoitteensa, esim. `/faq#laitos`. Uudet kirjautumis-, rekisteröitymis- ja salasanasivut ovat käytössä kaikilla.

### Uusi kirjaehdotussivu

Kirjaehdotuksista (`/suggestions`) on uusi versio, jonka kaikki näkevät. Kaikki rajaukset ovat näkyvissä ehdotusten vieressä (puhelimella *Rajaukset*-painikkeen takana), ja ehdotukset päivittyvät heti. Sivu kertoo, montako teosta sopii valintoihin; valinnat näkyvät poistettavina siruina ja tallentuvat osoitteeseen, joten rajatun haun voi jakaa linkkinä. Kymmenen satunnaista ehdotusta näkyy heti, ja *Sekoita* hakee kymmenen muuta. Kun hiiri on hetken kannen päällä (tai nimi on valittuna näppäimistöllä), kannen viereen aukeaa kortti, jossa ovat teoksen tekijä, alkuteos, genre, sarja, palkinnot, kuvauksen alku, painokset ja *Avaa teossivu*; kosketusnäytöllä kortti aukeaa ensimmäisestä napautuksesta. Nimi vie suoraan teossivulle.

### Teosten muokkaaminen henkilösivulta

Henkilösivun teoslistoissa (*Kirjoittanut* ja *Esiintyy* välilehdillä *Teokset*, *Tietokirjat* ja *Muu tuotanto*) on jokaisen teoksen nimen perässä kynäpainike *Muokkaa teosta*. Se avaa teoslomakkeen ikkunaan henkilösivun päälle, joten esimerkiksi kirjailijan kaikkien teosten tietoja voi täydentää peräkkäin siirtymättä teossivuille. Tallennuksen jälkeen ikkuna sulkeutuu ja lista päivittyy. Lomake on sama kuin teossivulla, ks. [Teoksen muokkaaminen](#teoksen-muokkaaminen).

![Teos henkilösivun teoslistassa, nimen perässä kynäpainike](images/yllapito/henkilon-teoksen-muokkaus.png)

### Henkilön lisääminen ja muokkaaminen

Uuden henkilön voi lisätä [Ylläpito-valikosta](#ylläpitovalikko) tai henkilösivun toimintopainikkeen *Uusi henkilö* -toiminnolla. Henkilö syntyy myös automaattisesti, kun teoksen, painoksen tai novellin lomakkeelle kirjoitetaan tekijä, jota ei löydy tietokannasta. Tällöin henkilöllä on pelkkä nimi, ja muut tiedot täydennetään henkilösivulta *Muokkaa*-toiminnolla.

Lomake on jaettu osiin *Nimet*, *Elämä*, *Linkit* ja *Esittely*, ja ikkunan otsikossa näkyy henkilön nimi.

![Henkilön muokkauslomake](images/yllapito/henkilon-muokkaus.png)

| Kenttä | Sisältö |
|---|---|
| Nimi | Pakollinen, muodossa *Sukunimi, Etunimi*. Nimi, jolla henkilö järjestetään listoissa, esim. *Leinonen, Anne*. |
| Vaihtoehtoinen nimi | Pakollinen, muodossa *Etunimi Sukunimi*. Nimi luonnollisessa järjestyksessä, esim. *Anne Leinonen*. Tämä näytetään henkilösivun otsikkona. |
| Koko nimi | Henkilön täydellinen nimi muodossa *Etunimet Sukunimet*, jos se poikkeaa edellisestä. |
| Muita käytettyjä nimen muotoja | Muut kirjoitusasut vapaana tekstinä, esim. eri translitteroinnit. |
| Aliakset | Henkilön salanimet. Kukin salanimi on oma henkilönsä tietokannassa, ja se valitaan tähän kirjoittamalla (vähintään kolme merkkiä). Rivi lisätään *Lisää alias* -painikkeella ja poistetaan rivin roskakorista. |
| Syntymävuosi, Kuolinvuosi | Vuosiluvut. |
| Kansallisuus | Valitaan listasta kirjoittamalla. |
| Linkit | Linkit henkilöä käsitteleville sivuille: *Osoite* ja *Sivusto*. Sivusto on linkin nimi henkilösivulla. |
| Kuvaus | Henkilön esittely muotoiltuna tekstinä. |
| Lähde | Kuvauksen lähde. |
| Wikidata QID | Henkilön Wikidata-tunniste, esim. *Q11851673*. Sitä käytetään kuvan hakemiseen (ks. [Kuva](#kuva)). |

**Salanimet.** Salanimellä julkaistut teokset merkitään salanimelle, ei oikealle henkilölle. Salanimi lisätään ensin omaksi henkilökseen ja liitetään sitten oikean henkilön lomakkeella kohtaan *Aliakset*. Oikean henkilön sivulla salanimet näkyvät rivillä *Myös*, ja salanimen sivulla on vastaavasti *Oikea henkilö*.

**Toinen oikea henkilö salanimelle.** Salanimeä, jolla on vain yksi oikea henkilö, ei saa auki omana sivunaan: sen osoite näyttää suoraan oikean henkilön sivun. Siksi voi näyttää siltä, ettei salanimeen voi lisätä muita käyttäjiä. Voi, mutta toinen oikea henkilö liitetään hänen omalta sivultaan:

1. Avaa sen henkilön sivu, joka on myös käyttänyt salanimeä (lisää hänet ensin, jos häntä ei vielä ole tietokannassa), ja valitse toimintopainikkeesta *Muokkaa*.
2. Lisää kohtaan *Aliakset* rivi **+**-painikkeella, kirjoita salanimestä vähintään kolme merkkiä ja valitse se listasta.
3. Tallenna.

Nyt salanimellä on kaksi oikeaa henkilöä, ja sen sivu aukeaa omana sivunaan: siinä näkyvät oikeat henkilöt ja kaikki salanimellä julkaistut teokset. Lisää muut käyttäjät samalla tavalla.

4. Merkitse lopuksi jokaiseen salanimellä julkaistuun teokseen, kuka sen oikeasti kirjoitti: teoksen *Muokkaa*-lomakkeella kirjoittajarivin salanimen viereen tulee valikko *Oikea henkilö*, kun salanimellä on oikeita henkilöitä. Teos, jonka kirjoittajariviltä oikea henkilö puuttuu, lasketaan kaikille salanimen käyttäjille ja näkyy siksi jokaisen heidän sivullaan. Kun salanimellä oli vain yksi oikea henkilö, lomake täytti kentän itse vasta teosta tallennettaessa, joten vanhoista teoksista se voi puuttua.

### Kuva

Henkilön kuvat haetaan Wikimedia Commonsista ja Wikipediasta. Käytössä on vain kuvia, joiden lisenssi sallii uudelleenkäytön, ja kuvan alla näytetään linkki kuvan tietoihin.

**Automaattinen haku.** Kun ylläpitäjä avaa sellaisen henkilön sivun, jolla ei ole kuvaa eikä Wikidata-tunnistetta, järjestelmä etsii kuvaa nimen perusteella ja **tallentaa parhaan osuman heti**, ilman vahvistusta. Kuvan mukana henkilölle lisätään linkki *Wikimedia Commons*. Haun päätyttyä näkyy ilmoitus *Kuva lisätty* tai *Kuvia ei löytynyt*. Jos kuva on väärä, vaihda se tai valitse *Ei kuvaa* alla kuvatulla tavalla.

**Kuvan valinta käsin.** Toimintopainikkeen *Kuva* avaa ikkunan, jossa on:

* **Ei kuvaa:** tallentaa tiedon, ettei henkilölle haluta kuvaa. Automaattinen haku ei tämän jälkeen enää yritä etsiä kuvaa.
* **Tallennetut kuvat:** henkilön nykyinen kuva.
* **Wikimedia-kuvat:** haun löytämät kuvat. Liukusäätimellä valitaan, montako kuvaa haetaan (1–100). Kuvat on järjestetty pisteiden mukaan. Pisteitä saa siitä, että kuvassa on tunnistettu kasvot (*face*), tiedostonimessä on henkilön nimi (*name*) ja kuva sopii henkilön elinaikaan (*year*).
* **Kuvan URL, Tekijätiedot ja Lisenssi:** täyttyvät, kun kuvaa napsautetaan. Kuvan voi antaa myös käsin muualta, mutta silloin tekijä- ja lisenssitiedot pitää täyttää itse.

Valinta tallentuu *Tallenna*-painikkeesta.

![Henkilön kuvan valinta](images/yllapito/henkilon-kuva.png)

### Palkinnot

Henkilön palkinnot lisätään toimintopainikkeen *Palkinnot*-toiminnolla samaan tapaan kuin [teoksen palkinnot](#palkinnot). Kategorialistassa ovat vain henkilöille myönnettävät kategoriat (esim. elämäntyöpalkinnot). Teokselle myönnetty palkinto merkitään teokselle, ei sen kirjoittajalle.

### Henkilön poistaminen

Henkilön voi poistaa vain, jos häneen ei viittaa mikään: ei teoksia, käännöksiä, toimitustöitä, novelleja, artikkeleita, painoksia, lehtien numeroita, palkintoja, salanimiä tai oikeaa henkilöä. Muuten toimintopainikkeen *Poista* on harmaana. Poisto kysyy vahvistuksen, eikä sitä voi perua.

Tavallisin syy poistaa henkilö on vahingossa syntynyt kaksoiskappale. Siirrä silloin ensin kaksoiskappaleen teokset ja muut tiedot oikealle henkilölle (muokkaamalla teoksia ja painoksia) ja poista sitten tyhjäksi jäänyt henkilö.

## Novellit

Novelleiksi tallennetaan kaikki lyhyet tekstit, jotka julkaistaan kokoelmissa, antologioissa tai lehdissä: novellit, pienoisromaanit, runot, raapaleet, artikkelit, esipuheet jne. Sama novelli voi kuulua useaan kirjaan ja lehteen, ja sen tiedot ovat yhteiset kaikille.

Uusia novelleja ei lisätä novellisivulta, vaan sen kautta, mihin novelli kuuluu: kokoelman *Muokkaa novelleja* -toiminnolla (ks. [Kokoomateoksen ja novellien muokkaaminen](#kokoomateoksen-ja-novellien-muokkaaminen)) tai lehden numeron sisällön kautta (ks. [Artikkelit ja novellit](#artikkelit-ja-novellit)). Kummassakin on *Uusi*-painike, joka avaa novellilomakkeen.

Novellisivun toimintopainikkeessa ovat *Muokkaa*, *Palkinnot* ja *Poista* sekä *Lisää sovitus* (uudella sivulla vain, kun sovituksia ei vielä ole) ja vanhalla sivulla *Muokkaa sovituksia* (kun novellilla on sovituksia). Sovituksista ks. [Sovitukset](#sovitukset).

### Novellin muokkaaminen

*Muokkaa* avaa novellilomakkeen. Lomake on jaettu osiin *Perustiedot*, *Tekijät*, *Luokittelu*, *Linkit* ja *Muistiinpanot*, ja ikkunan otsikossa näkyy novellin nimi.

![Novellin muokkauslomake](images/yllapito/novellin-muokkaus.png)

| Kenttä | Sisältö |
|---|---|
| Nimi | Novellin suomenkielinen nimi. |
| Alkuperäinen nimi | Alkuperäinen nimi käännetyillä novelleilla. |
| Muistiinpanot | Vapaamuotoiset lisätiedot. |
| Alkuperäinen julkaisuvuosi | Vuosi, jona novelli julkaistiin ensimmäisen kerran millä tahansa kielellä. |
| Tyyppi | Valinta: novelli, pitkä novelli, pienoisromaani, runo, raapale, filk-laulu, artikkeli, esipuhe tai jälkisanat. |
| Kieli | Alkukieli. |
| Genret, Asiasanat | Kuten teoksilla. |
| Linkit | Kuten teoksilla. Elokuvan tai sarjan linkit (TMDb, IMDb ym.) näkyvät novellin sivulla *Sovitukset*-osiossa, kun novellilla on asiasana *elokuva* tai *tv-sarja*; muut linkit näkyvät linkkeinä. |
| Tekijät | Kirjoittaja, kääntäjä tai esiintyy (kun henkilö esiintyy tekstissä). Kääntäjä merkitään novellille, koska käännös kulkee novellin mukana kirjasta toiseen. |

Novelli poistetaan novellisivun toimintopainikkeen *Poista*-toiminnolla; lomakkeessa ei ole poistopainiketta.

**Poistaminen.** Novellin poisto poistaa sen myös kaikista kirjoista ja lehtien numeroista, joihin se kuuluu. Palkittua novellia ei voi poistaa ennen kuin palkinnot on poistettu. Poisto kysyy vahvistuksen, eikä sitä voi perua. Jos haluat vain irrottaa novellin yhdestä kirjasta, tee se kirjan *Muokkaa novelleja* -toiminnolla.

### Palkinnot

Novellin palkinnot lisätään toimintopainikkeen *Palkinnot*-toiminnolla samaan tapaan kuin [teoksen palkinnot](#palkinnot). Kategorialistassa ovat vain novelleille myönnettävät kategoriat, kuten *Paras novelli* tai *Paras pienoisromaani*.

## Lehdet

Lehdet (fanzinet, SF-lehdet ym.) koostuvat numeroista, ja kunkin numeron sisältönä on novelleja ja artikkeleita. Lehden sivun toimintopainikkeessa ovat *Uusi lehti*, *Uusi numero*, *Muokkaa* ja *Poista*. Numeron sivulla ovat *Muokkaa*, *Artikkelit ja novellit* ja *Poista numero*.

### Lehden lisääminen ja muokkaaminen

Uusi lehti lisätään minkä tahansa lehden sivun toiminnolla *Uusi lehti*, ja *Muokkaa* avaa saman lomakkeen lehden tiedoilla.

![Lehden muokkauslomake](images/yllapito/lehden-muokkaus.png)

| Kenttä | Sisältö |
|---|---|
| Nimi | Pakollinen. Lehden nimi. |
| Kustantaja | Lehden julkaisija, esim. yhdistys. Valitaan kustantajista kirjoittamalla. |
| Tyyppi | Pakollinen valinta: fanzine, SF-lehti, kauhulehti tai muu lehti. |
| Linkki | Lehden kotisivu. |
| ISSN | Lehden ISSN. |
| (tekstikenttä) | Lehden kuvaus. |
| Asiasanat | Lehteä kuvaavat asiasanat. |

### Numeron lisääminen ja muokkaaminen

Uusi numero lisätään lehden sivun toiminnolla *Uusi numero*. Olemassa olevaa numeroa muokataan numeron sivulla toiminnolla *Muokkaa*.

![Lehden numeron sivu](images/yllapito/numerosivu.png)

![Numeron muokkauslomake](images/yllapito/numeron-muokkaus.png)

| Kenttä | Sisältö |
|---|---|
| Otsikko | Numeron oma otsikko, jos sillä on sellainen. |
| Numero | Numero vuoden sisällä, esim. *2*. |
| Numeron tarkenne | Lisämerkintä numeroon. |
| Numero kannessa | Numero sellaisena kuin se on painettu kanteen, esim. *2/2025*. Tämä näytetään numeron nimenä. |
| Juokseva numero | Lehden kaikkien numeroiden juokseva numerointi. |
| Vuosi | Ilmestymisvuosi. |
| Tekijät | Päätoimittaja ja kansikuvan tekijä. Muut tekijät merkitään numeron novelleille ja artikkeleille. |
| Sivuja, Koko | Sivumäärä ja koko (esim. A4, B5). |
| Linkki | Linkki numeroon verkossa. |
| Kommentit | Vapaamuotoiset lisätiedot. |

### Artikkelit ja novellit

Numeron sisältöä muokataan numeron sivun toiminnolla *Artikkelit ja novellit*. Ikkuna toimii samoin kuin kokoelman novellien muokkaus (ks. [Kokoomateoksen ja novellien muokkaaminen](#kokoomateoksen-ja-novellien-muokkaaminen)): valitse henkilö ja hänen novellinsa ja paina *Lisää*, tai luo uusi novelli tai artikkeli *Uusi*-painikkeella. Järjestystä muutetaan vasemman reunan nuolilla, ja **×** irrottaa tekstin numerosta. Lopuksi paina *Tallenna*.

![Numeron sisällön muokkaus](images/yllapito/numeron-sisalto.png)

Artikkelit tallennetaan novelleina, joiden tyyppi on *Artikkeli* (ks. [Novellin muokkaaminen](#novellin-muokkaaminen)). Ne näkyvät numeron sisällysluettelossa merkinnällä *(Artikkeli)*.

### Kansikuvat

Numeron kansikuva lisätään numeron sivulta *Lisää kuva* -painikkeella, joka näkyy ylläpitäjälle, kun numerolla ei ole kuvaa. Olemassa olevan kuvan toiminnot (*Lisää kuva*, *Poista kuva*, *Kopioi osoite*) saa auki napsauttamalla kuvaa hiiren oikealla painikkeella, ja kosketusnäytöllä kuvan alla on **+**- ja roskakoripainike. Kuva muutetaan 500 pikselin korkuiseksi JPEG-kuvaksi kuten painosten [kansikuvissa](#kansikuvat).

### Lehden ja numeron poistaminen

**Numero** poistetaan numeron sivun toiminnolla *Poista numero*. Numeron sisältämät novellit ja artikkelit irrotetaan numerosta, mutta ne jäävät tietokantaan. Poista ne tarvittaessa erikseen novellisivulta.

**Lehden** voi poistaa toiminnolla *Poista* vasta, kun sen kaikki numerot on poistettu. Jos lehdellä on vielä numeroita, poisto epäonnistuu.

Molemmat poistot kysyvät vahvistuksen, eikä niitä voi perua.

## Kustantajat ja sarjat

Sarjoja on kahdenlaisia:

* **Kirjasarja** kokoaa yhteen teokset, jotka kuuluvat samaan tarinaan tai maailmaan riippumatta kustantajasta, esim. *Jules Vernen romaanit* tai *5. aalto*. Kirjasarja merkitään teokselle.
* **Kustantajan sarja** on kustantajan julkaisusarja, esim. *Kariston nuorisonkirjoja*. Se merkitään painokselle, koska saman teoksen eri painokset voivat kuulua eri sarjoihin.

Kustantajia ja sarjoja ei yleensä tarvitse lisätä erikseen. Ne syntyvät, kun lomakkeelle kirjoitetaan nimi, jota ei vielä löydy:

* uusi **kustantaja** painoksen tai lehden lomakkeen *Kustantaja*-kentästä
* uusi **kustantajan sarja** painoksen lomakkeen *Kustantajan sarja* -kentästä. Sarja liitetään painoksen kustantajaan.
* uusi **kirjasarja** teoksen lomakkeen *Kirjasarja*-kentästä tai kirjasarjan sivun toiminnolla *Uusi kirjasarja*.

Tarkista siis ennen tallennusta, ettei nimeä ole jo eri kirjoitusasulla, koska muuten syntyy kaksoiskappale.

### Kustantajat

Kustantajan sivun toimintopainikkeessa ovat *Muokkaa* ja *Poista*. Lomakkeella ovat kentät **Nimi** (lyhyt nimi, joka näytetään painosten tiedoissa, esim. *Karisto*), **Koko nimi** (esim. *Karisto Oy*), **Linkit** ja **Kuvaus**.

Kustantajan voi poistaa vain, jos sillä ei ole painoksia, lehtiä eikä sarjoja. Muuten *Poista* on harmaana. Kaksoiskappale poistetaan siirtämällä ensin sen painokset oikealle kustantajalle painosten lomakkeilla.

### Kirjasarjat

Kirjasarjan sivun toimintopainikkeessa ovat *Uusi kirjasarja*, *Muokkaa* ja *Poista*.

![Kirjasarjan muokkauslomake](images/yllapito/kirjasarjan-muokkaus.png)

| Kenttä | Sisältö |
|---|---|
| Nimi | Sarjan suomenkielinen nimi. |
| Alkukielinen nimi | Sarjan nimi alkukielellä. |
| Kuuluu sarjaan | Yläsarja, jos sarja on osa laajempaa sarjaa. Yläsarjan sivulla alasarjat näkyvät omana listanaan. |
| Linkit | Linkit sarjaa käsitteleville sivuille. |
| Kuvaus | Sarjan kuvaus. |
| Tärkeä | Merkitsee sarjan merkittäväksi. Sarjan sivulla näkyy silloin tähti ja teksti *Merkittävä sarja*. |

Teokset liitetään kirjasarjaan teoksen lomakkeella (*Kirjasarja*, *Kirjasarjan numero* ja *Kirjasarjan järjestys*, ks. [Teoksen muokkaaminen](#teoksen-muokkaaminen)).

Kirjasarjan voi poistaa vain, jos siinä ei ole teoksia. Muuten *Poista* on harmaana. Poisto kysyy vahvistuksen, eikä sitä voi perua.

### Kustantajan sarjat

Kustantajan sarjan sivun toimintopainikkeessa ovat *Muokkaa* ja *Poista*. Lomakkeella ovat kentät **Nimi**, **Kustantaja**, **Linkit** ja **Kuvaus**. Painokset liitetään sarjaan painoksen lomakkeella (*Kustantajan sarja* ja *Numero*, ks. [Painoksen muokkaaminen ja kopioiminen](#painoksen-muokkaaminen-ja-kopioiminen)).

Sarjan voi poistaa vain, jos siinä ei ole painoksia. Muuten *Poista* on harmaana. Poisto kysyy vahvistuksen, eikä sitä voi perua.

## Asiasanat

Asiasanojen periaatteet (ryhmät, yksikkö ja monikko, tapahtuma-aika jne.) on kuvattu sivulla [Asiasanat](Asiasanat). Tässä osiossa kuvataan ylläpidon toiminnot.

Asiasanoja lisätään teoksille, novelleille ja lehdille niiden lomakkeilla. Uusi asiasana syntyy, kun lomakkeelle kirjoitetaan nimi, jota ei vielä ole. Asiasanan sivun toimintopainikkeessa ovat *Muokkaa*, *Yhdistä* ja *Poista*.

### Asiasanan muokkaaminen

*Muokkaa* avaa lomakkeen, jossa ovat asiasanan **nimi**, **tyyppi** (aihe, alagenre, tyyli, toimija, paikka, aika tai lista) ja **kuvaus**. Tyyppi valitaan napsauttamalla. Muutokset tallentuvat *Tallenna*-painikkeesta.

Lomakkeen alaosassa on asiasanan **samankaltaiset asiasanat**: kunkin kohdalla näkyy, onko kyse kaksoiskappaleesta vai liittyvästä asiasanasta ja millä perusteella se on löytynyt. Nämä muutokset tallentuvat heti:

* **×** poistaa samankaltaisen asiasanan. Vertailun ehdottamaa paria ei ehdoteta enää uudelleen, ja käsin lisätty linkki poistetaan.
* **Lisää asiasana** liittää minkä tahansa asiasanan tähän liittyväksi. Käsin lisätyn parin perusteena näkyy *Lisätty käsin*.

Samankaltaiset asiasanat näkyvät myös asiasanan sivulla kuvauksen alla.

![Asiasanan muokkaus ja samankaltaiset asiasanat](images/yllapito/asiasanan-muokkaus.png)

### Asiasanojen yhdistäminen

*Yhdistä* yhdistää toisen asiasanan siihen asiasanaan, jonka sivulla ollaan. Kirjoita yhdistettävän asiasanan nimi, valitse se listasta ja paina *Yhdistä*. Yhdistettävän asiasanan teokset, novellit ja artikkelit siirtyvät tälle asiasanalle, ja yhdistettävä asiasana poistetaan.

![Yhdistettävän asiasanan valinta](images/yllapito/asiasanojen-yhdistaminen.png)

Yhdistämisen suunta on tärkeä: **säilytettävän asiasanan sivulta yhdistetään poistettava**. Yhdistämistä ei voi perua.

Poistuneen asiasanan nimi tallentuu säilytettävän asiasanan Kirjasampo-nimeksi. Jos Kirjasammosta myöhemmin tuodaan poistuneen nimistä asiasanaa, tuonti ehdottaa sen tilalle säilytettyä asiasanaa.

Kaksoiskappaleita voi yhdistää myös [Samankaltaiset asiasanat](#samankaltaiset-asiasanat-1) -kortilta, jossa suunnan voi valita.

### Asiasanan poistaminen

*Poista* poistaa asiasanan. Jos asiasana on liitetty teoksiin, novelleihin tai artikkeleihin, avautuu vahvistus, joka kertoo kohteiden määrän, ja poisto irrottaa asiasanan niistä kaikista. Jos asiasanaa ei ole käytetty missään, se poistetaan heti ilman vahvistusta. Poistoa ei voi perua.

Väärin kirjoitettua asiasanaa ei kannata poistaa, vaan yhdistää oikeaan, jolloin sen teokset säilyttävät asiasanan.

### Samankaltaiset asiasanat

[Ylläpitotyökalut-sivun](#ylläpitotyökalut-sivu) kortti *Samankaltaiset asiasanat* listaa asiasanapareja, jotka ovat todennäköisesti kaksoiskappaleita tai liittyvät toisiinsa. Ehdotukset tuottaa erillinen vertailuajo, joka ajetaan ylläpitäjän koneelta. Kortti kertoo, milloin ehdotukset on viimeksi päivitetty.

Ylärivin näkymät:

* **Kaksoiskappaleet:** parit, jotka ovat luultavasti sama asiasana (esim. *tv-sarja* ja *tv-sarjat*).
* **Liittyvät:** parit, jotka eivät ole sama asiasana mutta liittyvät toisiinsa (esim. maanosa ja sen maat).
* **Hylätyt:** parit, jotka ylläpitäjä on merkinnyt eri asiasanoiksi.

*Piilota tarkistetut* piilottaa tarkistetuiksi merkityt parit, ja hakukentällä listaa voi rajata asiasanan nimellä.

**Peruste** kertoo, miten pari löytyi: *Sama perusmuoto* (sanat taipuvat samaan perusmuotoon), *Kirjoitusasu* (lähes sama kirjoitusasu), *Samankaltainen nimi*, *Käytetään yhdessä* (esiintyvät usein samoissa teoksissa), *Paikka* (paikkojen sijainti toistensa sisällä), *Sama käsite* tai *Liittyvä käsite* (Finton KOKO-ontologian mukaan) tai *Lisätty käsin*. **Pisteet** kertovat ehdotuksen varmuuden: mitä lähempänä yhtä, sitä varmempi.

Rivin lopun painikkeet:

| Painike | Toiminto |
|---|---|
| ✓ | Merkitsee parin tarkistetuksi, eli ehdotus on oikea. Uusi napsautus poistaa merkinnän. |
| Linkki | Yhdistää asiasanat. Ikkunassa näkyy, kumpi poistetaan ja kumpi säilytetään, ja suunnan voi vaihtaa nuolipainikkeella. Poistettavan teokset, novellit ja artikkelit siirtyvät säilytettävälle. |
| → | (Kaksoiskappaleet) Ei kaksoiskappale vaan liittyvä: pari siirtyy Liittyvät-näkymään. |
| ← | (Liittyvät) Merkitsee parin kaksoiskappaleeksi. |
| × | Eri asiasanat / eivät liity toisiinsa: pari siirtyy Hylätyt-näkymään, eikä vertailu ehdota sitä uudelleen. |
| ↶ | (Hylätyt) Palauttaa parin ehdotuksiin. |

### Kirjasampo-asiasanojen tuonti

Teossivulla on ylläpitäjälle *Tuo Kirjasampo-asiasanat* -painike. Se avaa ikkunan, jossa *Hae asiasanat* hakee teoksen asiasanat Kirjasammosta Kirjasammon ryhmiin jaoteltuina.

Haku tehdään teoksen Kirjasampo-linkin osoitteesta. Jos teokselta puuttuu Kirjasampo-linkki, ikkunassa on *Kirjasampo-linkki*-kenttä: etsi teos Kirjasammosta, kopioi sen sivun osoite (alkaa `https://www.kirjasampo.fi/`) kenttään ja paina *Hae asiasanat*. Osoite lisätään teoksen linkkeihin lähteellä *Kirjasampo*, ja asiasanat haetaan sen jälkeen tavalliseen tapaan. Muunlainen osoite hylätään virheilmoituksella, eikä mitään tallenneta.

![Kirjasampo-linkin lisääminen tuonnissa](images/yllapito/kirjasampo-linkki.png)

![Kirjasampo-asiasanojen tuonti](images/yllapito/kirjasampo-tuonti.png)

| Sarake | Sisältö |
|---|---|
| Kirjasampo-asiasana | Asiasana sellaisena kuin se on Kirjasammossa. |
| Teoksessa | ✓, jos teoksella on jo tämä asiasana. |
| Asiasana tietokannassa | Asiasana, jona Kirjasammon asiasana tuodaan. Kenttään voi hakea olemassa olevan asiasanan tai kirjoittaa uuden nimen, esim. Kirjasammon yhdistelmäasiasanan *etsintä : käsikirjoitukset* tilalle *käsikirjoituksen etsintä*. Järjestelmä muistaa valinnan seuraavia tuonteja varten. |
| Tyyppi | Asiasanan tyyppi. Uudelle asiasanalle (merkintä *Uusi*) tyypin voi valita. |
| Ohita tästä | Asiasanaa ei tuoda tähän teokseen. |
| Ohita aina | Asiasanaa ei tuoda mihinkään teokseen, nyt eikä myöhemmin. Hyödyllinen termeille, jotka eivät sovi asiasanoiksi, kuten genreinä jo olevat *kauhukirjallisuus*. |

*Lisää asiasana* lisää tuontiin minkä tahansa olemassa olevan tai uuden asiasanan. Jos Kirjasammossa on teoksesta tehtyjä elokuvia, niiden osio tuodaan yhtenä asiasanana *elokuva*. Kirjasammon tekijä-, päähenkilö-, alkukieli- ja palkintotietoja ei tuoda asiasanoina.

*Tallenna* lisää asiasanat teokselle ja kirjaa tuontipäivän. Jos tuotavaa ei ole, painikkeessa lukee *Merkitse tuoduksi*, joka pelkästään kirjaa päivän. Teoksen olemassa olevia asiasanoja ei koskaan poisteta tuonnissa. Teokset, joille tuontia ei ole vielä tehty, löytää [Kirjasampo-asiasanat tuomatta](#kirjasampo-asiasanat-tuomatta) -kortilta.

## Palkinnot

Palkinto (esim. *Hugo*, *Atorox*) jakautuu kategorioihin (esim. *Paras romaani*, *Paras novelli*). Kullakin kategorialla on tyyppi: teoksille, novelleille tai henkilöille myönnettävä. Yksittäiset palkinnot merkitään teoksen, novellin tai henkilön sivulla (ks. teosten [Palkinnot](#palkinnot)), tai tuodaan kerralla palkinnon sivulta.

### Palkinnon lisääminen ja muokkaaminen

Uusi palkinto lisätään palkintolistan (`/awards`) *Lisää palkinto* -painikkeella. Olemassa olevaa muokataan palkinnon sivun toimintopainikkeen *Muokkaa*-toiminnolla. Lomakkeella ovat **nimi**, **kuvaus** ja valinta **Kotimainen**, joka erottaa suomalaiset palkinnot ulkomaisista palkintolistalla.

Palkinnon kategorioita ei voi lisätä tai muokata käyttöliittymästä. Uudet kategoriat lisätään tietokantaan.

### Voittajien tuonti

Joidenkin palkintojen voittajat voi tuoda ulkoisesta lähteestä: ulkomaisten palkintojen osalta [sfadb.com](https://www.sfadb.com/)-sivustolta ja osan muista Wikipediasta. Jos palkinnolle on lähde, sen sivun toimintopainikkeessa on *Tuo voittajat*.

Toiminto hakee lähteestä kaikki voittajat ja yrittää löytää kullekin vastaavan teoksen tai novellin tietokannasta alkuperäisen nimen ja tekijän perusteella. Kokonaan henkilöille myönnettävissä palkinnoissa (esim. SFWA:n Grand Master) haetaan vastaava henkilö. Suomenkielisestä Wikipediasta tuotavissa käännöskirjojen palkinnoissa (Tähtivaeltaja, Tähtifantasia, Blogistanian kirjallisuuspalkinnot) teos haetaan myös suomenkielisellä nimellä. Blogistanian kirjallisuuspalkinnoista tuodaan kolme listaa omiin kategorioihinsa: Finlandia (*Paras romaani*), Globalia (*Paras ulkomainen romaani*) ja Kuopus (*Paras lasten- tai nuortenkirja*). Tieto-listaa ei tuoda. Mitään ei tallenneta ennen kuin valitset rivit ja painat *Tallenna valitut*.

![Voittajien tuonnin esikatselu](images/yllapito/voittajien-tuonti.png)

| Tila | Merkitys |
|---|---|
| Uusi | Vastaava teos tai novelli löytyi, eikä sillä vielä ole tätä palkintoa. Vain nämä rivit voi valita. |
| Jo tietokannassa | Palkinto on jo merkitty. Riviä ei muuteta. |
| Ei löydy | Voittajaa ei ole tietokannassa (tai sitä ei ole suomennettu). |
| Monta osumaa | Nimi ja tekijä sopivat useaan teokseen tai novelliin. Merkitse palkinto käsin oikealle. |

*Vastaavuus*-sarakkeessa näkyy löydetty suomenkielinen nimi ja *Kategoria*-sarakkeessa kategoria, jolle palkinto tallennetaan. Ikkunan alareunassa on yhteenveto tilojen määristä.

Tuonti vain lisää uusia rivejä. Olemassa olevia palkintomerkintöjä ei koskaan muuteta eikä poisteta. Sekapalkintojen (esim. World Fantasy) henkilöpalkintoja ei tuoda, vaan ne merkitään käsin. Tarkista silti *Uusi*-rivit ennen tallennusta: jos sama nimi on usealla tekijällä tai teoksella, osuma voi olla väärä.

## Kuvat

Sivustolla on kolmenlaisia kuvia, ja kukin hallitaan sen kohteen sivulla, johon kuva kuuluu:

| Kuva | Missä hallitaan | Lähde |
|---|---|---|
| Painoksen kansikuva | Teossivun painoksen kohdalla, ks. [Kansikuvat](#kansikuvat) | Ladataan omalta koneelta palvelimelle. |
| Lehden numeron kansikuva | Numeron sivulla, ks. [Lehtien kansikuvat](#kansikuvat-1) | Ladataan omalta koneelta palvelimelle. |
| Henkilön kuva | Henkilösivun toiminto *Kuva*, ks. [Kuva](#kuva) | Linkki Wikimedia Commonsin tai Wikipedian kuvaan. Kuvaa ei kopioida palvelimelle. |

Yhteistä kansikuville:

* Kun kohteella ei ole kuvaa, ylläpitäjälle näkyy *Lisää kuva* -painike. Kuva tallentuu heti, kun tiedosto on valittu.
* Kuvan oikean painikkeen valikossa ovat *Lisää kuva* (esim. takakansi), *Poista kuva* ja *Kopioi osoite*. Jos kuvia on useita, niiden välillä liikutaan kuvan reunojen nuolilla.
* **Poista kuva** poistaa näkyvissä olevan kuvan heti, ilman vahvistusta. Kosketusnäytöllä kuvan alla ovat **+**- ja roskakoripainikkeet, ja poisto kysyy vahvistuksen.
* Palvelin muuttaa kuvan tallennettaessa tasan 500 pikselin korkuiseksi JPEG-kuvaksi. Samanniminen vanha kuva ei korvaudu, vaan uuden nimeen lisätään numero.
* Kun painos kopioidaan, kopio viittaa samaan kuvatiedostoon kuin alkuperäinen.

Kuvien alkuperästä: kansikuvat on koottu useilta sivustoilta, ja osa on itse skannattuja. Henkilökuviksi valitaan vain kuvia, joiden lisenssi sallii uudelleenkäytön, ja kuvan tekijä ja lisenssi tallennetaan kuvan mukana.

## Muutoshistoria

Järjestelmä kirjaa lisäykset, muutokset ja poistot muutoshistoriaan: mitä muutettiin, milloin, kuka muutti ja mikä oli vanha arvo.

**Teoksen muutoshistoria.** Teossivun välilehdellä *Muutoshistoria* näkyvät teoksen muutokset päivän, kohteen (teos, painos ym.), toiminnon ja muokkaajan mukaan ryhmiteltyinä. Päivitysrivin nuolesta aukeavat muuttuneet kentät ja niiden vanhat arvot.

![Teoksen muutoshistoria](images/yllapito/muutoshistoria.png)

Ylläpitäjälle näkyy lisäksi *Poista*-sarake. Se poistaa yksittäisen rivin muutoshistoriasta, esim. turhan tai virheellisen merkinnän. Poisto tapahtuu heti ilman vahvistusta, eikä sitä voi perua.

**Poisto ei peru muutosta.** Muutoshistoriasta ei voi palauttaa vanhaa arvoa. Jos muutos pitää perua, kirjoita vanha arvo takaisin lomakkeelle.

**Kaikki muutokset.** Sivulla `/changes` (etusivun alalaidan linkki *Muutokset*) ovat kaikkien kohteiden viimeisimmät muutokset. Listaa voi rajata kohteen nimen ja taulun (esim. teos, henkilö) mukaan.

## Tilastot

Tilastot-sivulla (`/stats`, päävalikko *Muut → Tilastot*) on kaikille näkyvien sisältötilastojen lisäksi kaksi vain ylläpitäjille näkyvää välilehteä: **Kävijät** ja **Käynnit**.

Ne perustuvat sivuston omaan kävijäseurantaan. Jokaisesta sivun avauksesta tallennetaan aika, sivu, IP-osoite ja selaimen tiedot. Sijainti (kaupunki, maa) ja operaattori haetaan IP-osoitteen perusteella [ip-api.com](https://ip-api.com/)-palvelusta. Tunnetut hakukoneet ja muut botit jätetään pois. Myös ylläpitäjien omat käynnit lasketaan mukaan.

### Kävijät

Koonti kävijöistä valitulta ajanjaksolta (30, 60 tai 90 päivää):

* kävijöiden (eri IP-osoitteiden) ja sivulatausten määrä
* *Kävijät päivittäin*: kävijät ja sivulataukset päiväkohtaisesti
* *Sijainnit*, *Selaimet* ja *Operaattorit* viimeisen 90 päivän ajalta
* *Laitetyyppi* ja *Käyttöjärjestelmä*

### Käynnit

Yksittäisten sivulatausten loki uusimmasta alkaen: aika, IP-osoite, sivu, kaupunki, maa, selain, käyttöjärjestelmä, laitetyyppi ja operaattori. Kunkin sarakkeen otsikon alla on suodatinkenttä, ja sivulla näytettävien rivien määrän voi valita (25, 50 tai 100).

Lokissa on henkilötietoja (IP-osoitteet), joten siitä ei pidä jakaa kuvakaappauksia tai otteita julkisesti.
