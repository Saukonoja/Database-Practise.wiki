
##Kuvaus
Harjoitustyöaiheemme tälle kurssille on Ohjelmistosuunnittelu-kurssilla suunnitellun websovelluksen toteuttaminen.
Toteutamme tietokannat kurssille tehdylle tietokannalle php-pohjaisen käyttöliittymän, jonka avulla musiikkitietokannan tietoja voi mm. selata, lisätä, hakea ja poistaa.
 
Työ on suunnattu kaikille musiikista kiinnostuineille. Sovellukseen voidaan kirjautua järjestelmänvalvojana, joka pystyy lisäämään uusia käyttäjiä, jotka pystyvät myös kirjautumaan käyttöliittymään. Käyttäjien salasanat salataan käyttäen BCrypt -salausmekanismia. Kappaletta klikattaessa selaimeen integroidaan Youtube -video kyseisestä kappaleesta. 

##Toteutus
Työ kirjoitetaan PHP -kielellä käyttäen HTML sekä CSS tekniikoita. Editorina toimii normaalitekstieditori, tässä tapauksessa Sublime Text 2. Tietokantana toimii koulun omalla MySQL -palvelimella toimiva CD-tietokanta. Mahdollisesti tietoa voidaan tallentaa sovelluksesta XML-formaatissa. Esimerkiksi omia soittolistoja.
##Use case diagram
[Käyttötapauskaavio](http://student.labranet.jamk.fi/~H3694/cdData/cdDatabase.ucase.violet.html)

![Use Case](http://i.imgur.com/oyVN2f4.png?1)


##MockUp
[MockUp](https://www.fluidui.com/editor/live/preview/p_byJml8ApLSyWx45nxdl4q6C0g8egqWu6.1458117542536) MockUpissa voi liikkua painamalla Login jne.
![Mock](http://i.imgur.com/cUykfsk.png)

##Tietokanta
![Tietokanta](http://i.imgur.com/TfSv2uW.png)
Data varastoidaan MySQL -tietokantaan, josta se käynnistyksen yhteydessä ladataan sovelluksen käyttöön joko osissa tai kaikki kerrallaan. Käyttäjien salasanat salataan käyttäen BCrypt -salausmekanismia.