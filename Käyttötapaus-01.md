[Alkuperäinen tarina](https://github.com/hamk-ohjelmointi-intip19x6/hamk-development-team-00/issues/1)

# Tavoite

Verkkokauppaohjelmistoa käyttävä asiakas saa lisättyä vahvistamattomaan tilaukseena tuotteita.

# Esiehdot

Ohjelmassa on oltava saatavilla olevia tuotteita, joita asiakas voi valita.

# Onnistunut lopputulos

Asiakas näkee tilauksessaan tuotteen, jonka hän on toiminnon aikana valinnut.

# Virheellinen lopputulos

Asiakkaan valitsema tuote ei näytä tilauksessa. Ohjelma ei kaadu mikäli virhe sattuu vaan ilmoittaa virheellisestä toimenpiteestä.

# Kuvaus käyttötapauksesta

1. Asiakas saa listan valittavista tuotteista.
1. Asiakas valitsee tuotteen listalta ja hyväksyy sen tilaukseen.
1. (järjestelmä lisää tässä kohdin tuotteen tilaukseen)
1. (järjestelmä ilmoittaa asiakkaalle, että tuote on lisätty tilaukseen)

# Kuvaus virheellisestä käyttötapauksesta

Kohdassa 3 tuotteen lisäys tilaukseen ei onnistu. Kohdan 4 sijaan ohjelman tulisi ilmoittaa asiakkaalle, että tuotetta ei voitu lisätä tilaukseen.