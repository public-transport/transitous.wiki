## Introduction by Jonah

## Q&A

* Current developments
  * improving/expanding data coverage
  * NeTEx support in MOTIS, bringing e.g. vehicle attributes
  * elevator realtime status for routing
  * elevation data

* Are there Transitous users in attendance?
  * Fallback for the Slovenian system, as MOTIS is more robust than OTP when reading broken data
  * Intorduction to Transitous using apps
  * Öffi backend in development by Jendrik / Öffi-NG fork, integrated in PTE to also benefit Transportr

* Wishlist
  * vehicle data, vehicle layouts
  * elevator data, for use in routing, realtime and scheduled maintenance
  * https://github.com/motis-project/motis/issues/635
  * parking API: ParkAPI vs. DATEX II
    * ParkAPI fork that can ingest DATEX II
    * ParkAPI can't model all payment details
    * Sebastian's WMS/GIS OSM realtime layer proposal
  * contributability to data (location names, route colors, etc)
    * nobody happy with the Lua tables, mapping to e.g. OSM/Wikidata would help, people could edit this without Transitous PRs/reviews

* MOTIS <-> Transitous relation
  * overlapping contributors in both direction

* Geo coding
  * website is mostly engineering UI, doesn't do things like biased geocoding yet despite MOTIS supporting this

* Data quality from the sources
  * how to improve the process to reporting this?
  * https://github.com/mfdz/GTFS-Issues for Germany
  * need better flow from issue to feed source and point of contact
  * involves lobbying for improvements at upstream, or the Slovenian solution of entirely redoing this
  * need for better tooling for managing quality issues
  * for elevators, there's now a system where multiple companies can work on the same database without getting into compliance issues - ideally this would be possible for other data types as well
  * regulatory pressure/empowerment like in CH or NO helps, which is very different to the situation in DE
