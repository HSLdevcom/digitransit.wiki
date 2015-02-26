## Legend
:black_nib: = Work in progress

:white_check_mark: = Done

## Period 1 (1st Jan 2015 – 31st Aug 2015)

**Alpha**
***

- Development process design :white_check_mark:
- Initial requirement analysis :black_nib:
- Route data
  - Reittidatan sisäänluku useasta lähteestä (Kaupungit, HSL, Liikennevirasto, ym.) :black_nib:
  - Reittidatan hallinta- ja koostamiskäyttöliittymä 
  - Reittidatan validointi, palautteenanto lähdejärjestelmälle
- Geocoding
  - Geocoding architecture design
  - Nationwide Geocoding API
  - Nationwide POI-search API
- Map
  - Map data Karttadatan sisäänluku (Open Street Map aineisto)
  - Maanlaajuinen karttapohja
  - Karttatyylit
- Reaaliaikadata
  - Reaaliaikadatan sisäänluku (Tampereen joukkoliikenne, Helmi-, HSL live- ja junat-kartalla -palvelusta)
  - Reaaliaika-rajapinta
- Routing
  - Routing API
  - Reititys reittidatan pohjalta
  - Reititys reaaliaikadatan pohjalta
  - Multimodaalisuus (Bussit, junat, raitiovaunut, metrot, lentoliikenne, lauttaliikenne, pyöräily, kävely, autot)
- Journey planner UI
  - UI prototypes (HSL-now, Navigator-proto) :black_nib:
  - UI concept :black_nib:
  - UI architecture design
  - UI components
  - UI first version (Based on HSL theme)
- Communication
- Environments
  - Test enviroment :black_nib:
  - Konfiguration management :black_nib:
  - Testing tools

## Period 2 (1st Sep 2015 – 28th Feb 2016)

**Beta**
***

- Reittidata
  - Reittidatan hallinnan parannus
- Reaaliaikadata
  - Reaaliaika-rajapintojen korvaaminen LIJ-rajapinnalla
- Reititys
  - Reaaliaikareitityksen parannus
  - Reititysalgoritmien parannus
  - Reititykseen vaikuttavien painokertoimien täsmennys
  - Tarkemmat kävelyohjeet (mm. terminaaleissa)
- Reittiopas käyttöliittymä
  - Käyttäjän profiili
  - Tarkennetun haun parannus käyttäjän valintojen perusteella
  - Tarkennettu reititys käyttäjän profiilin perusteella
  - Terminaalikarttojen integrointi
  - Poikkeusinfo (push notifikaatiot)
  - Kävelynavigointi
  - Kertakirjautumisvalmius
  - Käyttöliittymäleijukkeet kolmansille osapuolille
- Liityntäpysäköinnin tarpeet 
- Kommunikointi
  - Nykyisen reittioppaan rajapinnan muutoksista informointi kehittäjäyhteisölle
- Ympäristöt
  - Testiympäristön avaus kolmansille osapuolille
  - Tuotantoympäristö

## Period 3 (1st Mar 2016 – 31st Aug .2016)

**Release 1**
***

- Reittidata
  - Reittidatan hallinnan parannus
- Reititys
  - Reaaliaikareitityksen parannus
- Reittiopas käyttöliittymä
  - Uudelleenreititys kesken matkaa
  - Käyttäjän sijainnin kiinnittäminen ajoneuvoon
  - Staattisen aikataulusivut
  - Muuttuvien olosuhteiden huomiointi navigoinnissa
  - Linkitys hintatietoihin ja maksamiseen
- API hallinta
- Vanhojen rajapintojen tulkkaus (Ei hajoteta nykyisiä sovelluksia)