## Legend
:black_nib: = Work in progress

:white_check_mark: = Done

## Period 1 (1st Jan 2015 – 31st Aug 2015)

**Alpha**
***

- Development process design :white_check_mark:
- Initial requirement analysis :black_nib:
- Route data
  - Route data inbound from multiple sources (Cities, HSL, Liikennevirasto, etc.) :black_nib:
  - Route data management and administration UI
  - Route data validation, and feedback for source systems
- Geocoding
  - Geocoding architecture design
  - Nationwide Geocoding API
  - Nationwide POI-search API
- Map
  - Map data inbound (Open Street Map data)
  - Nationwide base map layer
  - Map styles
- Real-time data
  - Real-time data inbound (Tampereen joukkoliikenne, Helmi-, HSL live- ja junat-kartalla -services)
  - Real-time API
- Routing
  - Routing API
  - Routing based on route data
  - Routing based on real-time data
  - Multimodality (Busses, trains, trams, metros, flights, ferries, biking, walking, cars)
- Journey planner UI
  - UI prototypes (HSL-now, Navigator-proto) :black_nib:
  - UI concept :black_nib:
  - UI architecture design
  - UI components
  - UI first version (Based on HSL theme)
- Communication
- User feedback process
- Environments
  - Test enviroment :black_nib:
  - Configuration management :black_nib:
  - Testing tools

## Period 2 (1st Sep 2015 – 28th Feb 2016)

**Beta**
***

- Route data
  - Route data management improvements
- Real-time data
  - Real-time API replaced by LIJ-API
- Routing
  - Real-time routing improvements
  - Routing algorithm improvements
  - Setting Routing attribute weighs
  - Betterwalking directions (e.g. inside terminals)
- Journey planner UI
  - User profile
  - Refined routing based on user's selections 
  - Refined routing based on user's profile
  - Integration of terminal maps
  - Disruption info (push notifications)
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