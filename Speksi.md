# SPEKSI

## Käyttötarkoitus

Ohjelma on chatbotti, jolla on tarkoitus pystyä halllinnoimaan twitch.tv palvelun chattia ja tehdä chatin käyttäjille viihdyttäviä ominaisuuksia. Ohjelma siis on käytännössä kokonaan taustalla toimiva botti, joka tekee asioita sen mukaan, mitä chatissa tapahtuu. Itse ohjelman pitäisi olla varsin yksinkertainen, mutta botin toimintoja voi lisätä käytännössä loputtomiin mielikuvituksen ollessa rajana.

Ohjelma tulee oikeaan käyttöön, sillä parikin kaveria streamaa kyseisessä palvelussa omalla kanavallaan ja ilmaisivat kiinnostuksensa tällaiseen bottiin.

## Toiminnot

![](http://i.imgur.com/ffp60cM.png)

## Alustava suunnitelma

3-kerros arkkitehtuuri (tietovarastoon kirjoittaminen ei välttämättä tarpeen)

![](http://i.imgur.com/gjThkdP.png)

### Twitch API
Twitch.tv:n chatti on IRC-pohjainen ja se myös vaatii aina käyttäjän, että chattiin voi jotain kirjoittaa. Twitch API:in tarvitaan oma authentication key, sille käyttäjälle, jolla API:a halutaan käyttää.

## User Interface

GUI tulee olemaan todella karsittu, sillä botin pääasiallinen tehtävä on vain tehdä taustalla hommia. GUI:n pääsääntöinen tarkoitus on vain näyttää chatti ja se, että botti on ylipäätään toiminnassa. 

Hyvin karkea GUI mockup:

![](http://i.imgur.com/OiBAf8a.png)