# Projektin nimi

**Tekijä(t):** Nita Lallimo

## Projektisuunnitelma

### Projektin idea

Sovellus on interaktiivinen musiikkitietopalvelu, jonka avulla käyttäjät voivat hakea artistien perustietoja, kuuntelijamääriä, suosituimpia albumeita sekä yksittäisten albumien kappalelistoja reaaliaikaisesti Last.fm API:n kautta. Sovellus on tarkoitettu musiikin kuunteleiville. Projekti on jatkokehitetty kurssin aiemmasta Projektista 2 korvaamalla perinteinen JavaScript ulkoisilla kirjastoilla (jQuery, Chart.js ja SweetAlert2).

### Suunnitellut toiminnot

- **Artistihaku valikosta ja tekstikentästä:** Käyttäjä voi valita esivalitun artistin alasvetovalikosta tai hakea vapaasti mitä tahansa artistia hakukentän kautta.
- **Datan visualisointi pylväskaaviolla:** Sovellus piirtää Chart.js-kirjaston avulla interaktiivisen kaavion artistin suosituimpien albumien kuuntelukerroista.
- **Kappalelistojen tarkastelu animaatioilla:** Käyttäjä voi avata ja sulkea yksittäisten albumien kappalelistat pehmeällä jQuery-liukuanimaatiolla.
- **Visuaaliset virhe- ja huomioilmoitukset:** Käyttäjälle näytetään tummaan teemaan sopivat ponnahdusikkunat SweetAlert2-kirjaston avulla, jos hakukenttä on tyhjä tai artistia ei löydy.

### Rautalankamalli / luonnos

Lisää tähän kuva käsin piirtämästäsi tai digitaalisesti tehdystä sovelluksen luonnoksesta. Luonnoksessa tulee näkyä sovelluksen pääasiallinen näkymä ja tärkeimmät elementit.

Esimerkki kuvan lisäämisestä:

![Rautalankamalli](img/Rautalanka.jpeg)

## Verkkolinkit

- **Julkaistu sovellus:** [GitHub Pages -osoite](https://nipsu12.github.io/Project_3/)
- **GitHub-repositorio:** [Repositorion osoite](https://github.com/nipsu12/Project_3)
- **Projektin videoesittely:** [Videon osoite](https://youtu.be/wZXb4vvjI10)

## Tietoja sovelluksesta

**Musiikin tietäjät** on verkkosovellus, joka hyödyntää ulkoista Last.fm-rajapintaa sekä moderneja JavaScript-kirjastoja tarjotakseen sujuvan ja visuaalisen käyttökokemuksen. Sovellus hakee artistin biografian ja suosituimmat albumit rinnakkaisilla AJAX-kutsuilla, esittää datan sekä visuaalisena pylväskaaviona että animoituina albumikortteina ja mahdollistaa kappalekohtaisten tietojen lataamisen tarpeen mukaan.

## Teknologiat

- **HTML** – sovelluksen rakenne ja semanttiset elementit
- **CSS** – tumma teema, responsiivinen Grid- ja Flexbox-asettelu sekä tyylittely
- **jQuery** – DOM-käsittely, tapahtumankuuntelijat (myös dynaamisille elementeille), AJAX-haut (`$.getJSON`, `$.when`)
- **Chart.js** – dynaamisen ja responsiivisen pylväskaavion piirtäminen albumien kuuntelukerroista
- **SweetAlert2** – tyylikkäät ja animoidut virhe- ja huomioilmoitukset
- **Last.fm API** – ulkoinen rajapinta artistien, albumien ja kappaleiden tietojen hakemiseen

## Sovelluksen käyttö

1. Avaa julkaistu sovellus yllä olevasta GitHub Pages -linkistä.
2. Valitse haluamasi artisti alasvetovalikosta **tai** kirjoita artistin nimi tekstikenttään ja paina **Hae** (tai Enter-näppäintä).
3. Tutustu artistin perustietoihin ja vertaile suosituimpien albumien kuuntelukertoja pylväskaaviosta.
4. Klikkaa minkä tahansa albumikortin **Näytä kappaleet** -painiketta nähdäksesi albumin kappalelistan. Klikkaa uudelleen piilottaaksesi listan.

## Sovelluksen käynnistäminen paikallisesti

1. Kloonaa tai lataa tämä repositorio omalle koneellesi.
2. Hanki maksuton API-avain [Last.fm API -sivulta](https://www.last.fm/api/account/create) ja lisää se `script.js`-tiedoston `API_KEY`-muuttujaan.
3. Avaa projektikansio ja avaa `index.html` selaimessa (esim. VS Coden Live Server).

## Kuvakaappaukset

![Kuvakaappaus sovelluksesta](img/Sovellus.jpeg)

## Tunnetut virheet / puutteet

- Sovellus vaatii toimivan Last.fm API -avaimen `script.js`-tiedostossa hakeakseen tietoja rajapinnasta.
- Joillakin harvinaisemmilla artisteilla tai albumeilla ei ole Last.fm-tietokannassa kansikuvaa, jolloin sovellus näyttää korvaavan placeholder-kuvan.

## Oma arvio ja oppimisen reflektointi

- **Missä onnistuin?** Onnistuin muuntamaan aiemman JavaScriptillä tehdyn projektin jQuerylle ja yhdistämään siihen kaksi muuta kirjastoa (Chart.js ja SweetAlert2) niin, että ulkoasu pysyi yhtenäisenä.
- **Mikä oli haastavaa?** Rinnakkaisten AJAX-kutsujen hallinta jQueryn ja aiemman Chart.js-kaavion poistaminen ennen uuden piirtämistä vaativat tarkkuutta.
- **Mitä parantaisin, jos aikaa olisi enemmän?** Lisäisin hakuhistorian tallentamisen `localStorageen`, jotta käyttäjä voisi palata aiemmin hakemiinsa artisteihin yhdellä klikkauksella.
- **Mitä opin?** Opin hyödyntämään paremmin ulkoisia JavaScript-kirjastoja, käyttämään jQueryn valitsimia ja visualisoimaan API-dataa kaavioiden avulla.
- **Oma arvio projektista:** **9/10 pistettä**

## Lähteet ja kiitokset

- [Last.fm API Documentation](https://www.last.fm/api)
- [MDN Web Docs - Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API)
- [MDN Web Docs - Introduction to events](https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Building_blocks/Events)
- Käytetty tekoälytyökalu: Google Gemini
    - Miten työkalua käytettiin: Tekoälyä käytettiin koodin tarkastamiseen ja mahdollisten virheiden korjausehdotuksia varten.


  ## Lisenssi

Tämä projekti on lisensoitu MIT-lisenssillä.