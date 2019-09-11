[Alkuperäinen käyttäjätarina](https://github.com/hamk-ohjelmointi-intip19x6/hamk-development-team-00/issues/7)

# Tavoite

Saapuneiden tilauksien käsittelijänä minun tulisi pystyä näkemään lista uusista tilauksista.

# Esiehdot

Yritysasiakas on tehnyt vähintään yhden onnistuneen tilauksen järjestelmään.

# Onnistunut lopputulos

Tilauksen käsittelijä näkee listan yritysasiakkaiden tekemistä vahvistetuista tilauksista.

# Virheellinen lopputulos

Tilauksen käsittelijä ei näe vahvistettuja tilauksia.

# Kuvaus käyttötapauksesta

1. Tilauksen käsittelijä valitsee "uudet tilaukset"
1. (järjestelmä hakee vahvistetut tilaukset ja näyttää listan tilauksen käsittelijälle)

# Kuvaus virheellisestä käyttötapauksesta

Kohdassa 2 jos jostain syystä tilauksia ei saada luettua, tulisi ohjelman ilmoittaa siitä tilauksen käsittelijälle sopivalla viestillä.

# Lisätietoja 

Saapuneiden tilauksien listassa tulisi näkyä seuraavat tiedot.

* Tilauspäivämäärä
* Asiakkaan nimi
* Asiakkaan puhelinnumero
* Tilauksessa olevien tuotteiden kokonaismäärä
* Tilauksen kokonaissumma. (alv24 ja alv0)