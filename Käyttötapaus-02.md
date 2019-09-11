[Alkuperäinen käyttäjätarina](https://github.com/hamk-ohjelmointi-intip19x6/hamk-development-team-00/issues/1)

# Tavoite

Verkkokauppaohjelmistoa käyttävä asiakas saa vahvistettua tilauksen.

# Esiehdot

Ohjelmassa on oltava saatavilla olevia tuotteita, joita asiakas voi valita. Asiakkaan on täytynyt lisätä tilaukseen vähintään yksi tuote.

# Onnistunut lopputulos

Asiakas näkee ohjelmassa ilmoituksen onnistuneesta tilauksen luomisesta.

# Virheellinen lopputulos

Järjestelmä ilmoittaa, ettei tilausta saada luotua. Tilaus ei jää talteen.

# Kuvaus käyttötapauksesta

* Asiakas valitsee vahvistettavan tilauksen.
* Asiakas täyttää yhteystietonsa.
* Asiakas näkee tilauksesta yhteenvedon.
* Katso välilehti (tilauksen yhteenveto)
* Asiakas vahvistaa tilauksen.
* (järjestelmä käsittelee tilauksen)
* (järjestelmä ilmoittaa asiakkaalle onnistuneen tilauksen luomisesta)

# Kuvaus virheellisestä käyttötapauksesta

Kohdassa 5 tilauksen vahvistaminen ei onnistu jostakin seuraavista syistä ja ilmoittaa siitä asiakkaalle:
Tilauksessa ei ole tuotteita.
Asiakas ei ole antanut yhteystietoja, kaikki kentät pakollisia.