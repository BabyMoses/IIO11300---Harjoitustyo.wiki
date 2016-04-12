# 1. Asennus

## Järjestelmävaatimukset
* Windows käyttöjärjestelmä (testattu 7,8 ja 10)
* Internet-yhteys

## Oletushakemistojen asettaminen
App.conf tiedostoon täytyy määrittää:
* Haluttu Twitch-käyttäjä kohtaan "Username"
* Chattihuoneen nimi kohtaan "Channel"
* Oauth avaimen tiedostopolku tekstitiedostona esim. c:\txt\password.txt kohtaan "Path"

# 2. Tietoa ohjelmasta

## Toteutetut toiminnalliset vaatimukset
* Botti joka liittyy haluttuun twitch chattiin
* Chatin tulostaminen ohjelmaan
* Botti vastaa käyttäjille käskystä
* Nappi jolla botin saa päälle/pois
* Auki olevasta streamista JSON tiedot: viewers, followers, ja views päivitettynä reaaliajassa

## Toteuttamatta jääneet toiminnalliset vaatimukset
* **Mahdollinen** tietovaraston käyttö botin toiminnoissa jäi toteuttamatta

## Toteutetut Ei-toiminnalliset vaatimukset
* Chattiin yhdistys toimii, vaikka stream olisi "offline"
* Botti ei puuroudu, vaikka komentoja tulisi jatkuvana spämminä
* Chatti kulkee, vaikkei botti olisi päällä

# 3. Kuvankaappaukset

## Ohjelman GUI toiminnassa
![](http://i.imgur.com/ek93Nzk.png)

## Esimerkki app.conf-tiedoston arvoista
![](http://i.imgur.com/C1BX02e.png)

# 4. Tiedossa olevat ongelmat ja bugit sekä jatkokehitysideat

Ohjelma toimii suunnitellusti, mutta pari ongelmaa jäi vielä vaivaamaan:

*  Kun ohjelma/botti on päällä ja liittyneenä chathuoneeseen, niin streamin mennessä offline-tilaan **kesken** ohjelman toiminnan, tulee JSONin latauksesta virheilmoitus ja botti lopettaa toiminnan. Tämä kuitenkin korjaantuu käyttämällä on/off näppäintä alhaalla. Ongelma on chathuoneen saatavuuden tarkastuksessa. Vaikka se toimii botin mennessä päälle, niin jotain on pielessä, kun timeri rullaa.
*  On/off napin ulkoasu: Windowsin default-taustan (harmaa/valkoinen) hävittäminen oman kuvakkeen takaa osoittautui todella ongelmmalliseksi. Näyttäisi myös toimivan eri lailla eri Windows-versioilla.

## Jatkokehitys

Edellä mainittujen ongelmien korjaamisen lisäksi tällaiseen ohjelmaan voi rakennella lähes loputtomiin ominaisuuksia.
Esimerkiksi botin voisi laittaa käsittelemään jonkinlaista vedonlyöntiä yms. johon voitaisiin käyttää jotain tietovarastoa. Botin ominaisuuksien lisääminen on käytännössä vain omasta mielikuvituksesta kiinni, kun itse ohjelma toimii moitteetta.

# 5. Toteuttamiseen kulunut aika

Toteutukseen meni 35-40 tuntia 

# 6. Analyysi

Tämän projektin toteuttaminen oli jopa yllättävän mukavaa. Näin viimeisen harjoitustyön kunniaksi sain kaivettua yllättävänkin paljon motivaatiota koodaamiseen ja paljon tuli opittuakin. 

Päälimmäisenä asiana projektista mieleen jäi timerin kanssa kikkailu. Se oli itselleni käytännössä täysin uusi asia ja suurin osa ongelmista ja hidasteista johtuikin timerin ympärillä pelailusta. Timereista ja niiden haasteista tuli tätä työtä tehdessä opittua paljon ja opittavaa jäi varmasti sitäkin enemmän.

Toinen asia, mikä aiheutti harmaita hiuksia, oli WPF:n graafinen puoli. Hermot meni useaan otteeseen yrittäessä tehdä ohjelmasta nättiä ja aivan haluttuun lopputulokseen en koskaan edes päässyt.

Lopulta kuitenkin olen tyytyväinen lopputulokseen ja sain vaikutelman, että tuo Timereiden (threadejen) ihmeellinen maailma on varsin mielenkiintoinen, ja sitä voi tutkia kyllä paljon lisää vastaisuudessakin.

# 7. Tekijät ja pisteet

Koulunsa viimeisen harjoitustyön taiteili (toivottavasti): Topi Rytkönen

Ehdotus pisteistä: 22p. Ei laajuudeltaan/aiheena mikään valtava (ei tietovarastoja), mutta toteutus meni nappiin. Koodi on mielestäni helposti luettava ja looginen virheiden tarkistuksineen.
