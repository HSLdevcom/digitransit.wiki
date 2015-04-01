## Legend
:point_left: = Work in progress

:white_check_mark: = Done

## ALPHA (1st Jan 2015 – 31st Aug 2015)

***

- Development process design :white_check_mark:
- Initial requirement analysis :white_check_mark:
- Journey planner UI :point_left:
  - [UI prototypes](https://github.com/HSLdevcom/hsl-now/milestones/Improved%20UI) (HSL-now, Navigator-proto) :point_left:
  - [UI concept](https://github.com/HSLdevcom/openjourneyplanner/milestones/UI%20concept) :point_left:
  - [UI first version](https://github.com/HSLdevcom/openjourneyplanner-ui/milestones/v1) (Based on HSL theme)  :point_left:
  - [UI architecture design](https://github.com/HSLdevcom/openjourneyplanner-ui/issues/3) :point_left:
  - UI components
- [Test environment](https://github.com/HSLdevcom/openjourneyplanner-deploy/milestones/Test%20environment) :point_left:
  - Test enviroment :white_check_mark:
  - Other environments?
  - Configuration management :white_check_mark:
  - Testing tools
- [Geocoding](https://github.com/HSLdevcom/geocoder/milestones/Geocoding) :point_left:
  - [Geocoding Requirements](https://github.com/HSLdevcom/geocoder/issues/1) :white_check_mark:
  - Geocoding architecture design :white_check_mark:
  - Nationwide Geocoding API :point_left:
  - Nationwide POI-search API :point_left:
- [Map](https://github.com/HSLdevcom/openjourneyplanner-map/milestones/Map) :point_left:
  - Map data inbound (Open Street Map data) :point_left:
  - Nationwide base map layer :point_left:
  - Map styles :white_check_mark:
- [Route data](https://github.com/HSLdevcom/openjourneyplanner-data/milestones/Route%20data%20processing) :point_left:
  - Route data inbound from multiple sources (Cities, HSL, Liikennevirasto, etc.) :point_left:
  - Route data management and administration UI
  - Route data validation, and feedback for source systems
  - Bicycling height data
- [Real-time data](https://github.com/HSLdevcom/navigator-server/milestones/Realtime%20improvements)
  - Real-time data inbound (Tampereen joukkoliikenne, Helmi-, HSL live- ja junat-kartalla -services)
  - Real-time API
- Routing
  - [Routing specification](https://github.com/HSLdevcom/OpenTripPlanner/milestones/Default%20routing%20specification)
  - [General OTP improvements](https://github.com/HSLdevcom/OpenTripPlanner/milestones/OTP%20improvements)
  - Routing API
  - Routing based on route data
  - Routing based on real-time data
  - Multimodality (Busses, trains, trams, metros, flights, ferries, biking, walking, cars)
  - Routing should be affected by height data for bicycling and walking
- Communication
- User feedback process

## BETA (1st Sep 2015 – 28th Feb 2016)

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
  - Walking navigation
  - SSO 
  - UI widgets for 3rd parties
- Park and ride needs
- Communication
  - Informing about API changes to community developers
- Environments
  - Test enviroment for 3rd parties
  - Production environment

## Release (1st Mar 2016 – 31st Aug 2016)

***

- Route data
  - Route data management improvements
- Routing
  - Real-time routing improvements
- Journey planner UI
  - Re-routing during the trip
  - Pinning user's location to vehicle
  - Static time table pages
  - Consider changing conditions during navigation
  - Links to pricing and payments
- API management
- Interpreting old API calls to new API (so that we won't break existing apps)