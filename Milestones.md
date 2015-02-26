Period 1 (1st Jan 2015 – 31st Aug 2015)
*ALPHA*

- Development process design
- Initial requirement analysis
- Route data
  - Reittidatan sisäänluku useasta lähteestä (Kaupungit, HSL, Liikennevirasto, ym.)
  - Reittidatan hallinta- ja koostamiskäyttöliittymä 
  - Reittidatan validointi, palautteenanto lähdejärjestelmälle
- Geocoding
** Suomenlaajuinen Geokoodaus
** Suomenlaajuinen POI-haku
* Map
** Karttadatan sisäänluku (Open Street Map aineisto)
** Maanlaajuinen karttapohja
** Karttatyylit
* Reaaliaikadata
** Reaaliaikadatan sisäänluku (Tampereen joukkoliikenne, Helmi-, HSL live- ja junat-kartalla -palvelusta)
** Reaaliaika-rajapinta
* Routing
** Reititys-rajapinta
** Reititys reittidatan pohjalta
** Reititys reaaliaikadatan pohjalta
** Multimodaalisuus (Bussit, junat, raitiovaunut, metrot, lentoliikenne, lauttaliikenne, pyöräily, kävely, autot)
* Reittiopas käyttöliittymä
** Käyttöliittymän prototyypit (HSL-now, Navigator-proto)
** Käyttöliittymän konsepti 
** Käyttöliittymän arkkitehtuurisuunnittelu
** Käyttöliittymän komponentit
** Käyttöliittymän ensimmäinen versio (HSL visun pohjalta)
* Kommunikointi
* Ympäristöt
** Testiympäristö
** Julkaisuautomaatio
** Testauksen työkalut

Period 2 (1st Sep 2015 – 28th Feb 2016)
BETA
• Reittidata
o Reittidatan hallinnan parannus
• Reaaliaikadata
o Reaaliaika-rajapintojen korvaaminen LIJ-rajapinnalla
• Reititys
o Reaaliaikareitityksen parannus
o Reititysalgoritmien parannus
o Reititykseen vaikuttavien painokertoimien täsmennys
o Tarkemmat kävelyohjeet (mm. terminaaleissa)
• Reittiopas käyttöliittymä
o Käyttäjän profiili
o Tarkennetun haun parannus käyttäjän valintojen perusteella
o Tarkennettu reititys käyttäjän profiilin perusteella
o Terminaalikarttojen integrointi
o Poikkeusinfo (push notifikaatiot)
o Kävelynavigointi
o Kertakirjautumisvalmius
o Käyttöliittymäleijukkeet kolmansille osapuolille
• Liityntäpysäköinnin tarpeet 
• Kommunikointi
o Nykyisen reittioppaan rajapinnan muutoksista informointi kehittäjäyhteisölle
• Ympäristöt
o Testiympäristön avaus kolmansille osapuolille
o Tuotantoympäristö

Period 3 (1st Mar 2016 – 31st Aug .2016)
RELEASE 1 
• Reittidata
o Reittidatan hallinnan parannus
• Reititys
o Reaaliaikareitityksen parannus
• Reittiopas käyttöliittymä
o Uudelleenreititys kesken matkaa
o Käyttäjän sijainnin kiinnittäminen ajoneuvoon
o Staattisen aikataulusivut
o Muuttuvien olosuhteiden huomiointi navigoinnissa
o Linkitys hintatietoihin ja maksamiseen
• API hallinta
• Vanhojen rajapintojen tulkkaus (Ei hajoteta nykyisiä sovelluksia)
