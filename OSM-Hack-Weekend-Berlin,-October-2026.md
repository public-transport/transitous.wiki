## Notes

### Schedule data augmentation

Basic idea: Replace things like the [8000 lines color augmentation Lua script](https://github.com/public-transport/transitous/blob/main/scripts/de-delfi-colors.lua) with something more generic, extensible and maintainable, by augmenting the schedule data not from our own separate data sources but from OSM and Wikidata.

See also https://github.com/public-transport/transitous/issues/2593.

#### Data types and properties

Examples:
* Agencies: URLs, localized names, logos
* Stops: Localized names, accessibility information, infrastructure/amenities
* Routes: Colors, logos, localized names, mandatory reservation
* Vehicle types, vehicle composition, vehicles

#### Data sources

* Both OSM and Wikidata have a relevant amount of valuable data already.
* Some data is obviously best places in one of them:
  * Stop-related data is geo-located and thus best placed in OSM
  * Vehicles are not stationary and thus cannot be in OSM
* For other types of data this is more blurry, routes/lines being the main one:
  * Route relations in OSM are contentious
  * Defining routes in a unique way needs the stop sequence, which is something less well suited for Wikidata.

#### Wikidata scope and scalability

* Wikidata is moving towards a more federated setup of multiple Wikibase instances holding domain-specific subsets.
* Federated querying and also federated account support are already available for this. Federated querying needs to be explicitly enabled per instance (
https://gerrit.wikimedia.org/r/plugins/gitiles/operations/puppet/%2B/refs/heads/production/modules/query_service/templates/allowlist.txt.epp).
* The public transport related data already existing in Wikidata isn't a problem, but Wikidata would like to avoid this increasing considerably (such as adding every bus stop, bus line and vehicle instance globally).
* There is an OSM Wikibase instance (https://wiki.openstreetmap.org/wiki/Data_items). We need to clarify the scope of that and whether that might be able to hold some of the data relevant for us that is out of scope for Wikidata.
* The move to multiple Wikibase instances means we need to move away from Wikidata ids (Qxxx) to using full URLs.

#### OSM "reduced" route relations

* Route relations not including ways but only the stop sequence would significantly simplify maintenance.
* For us those work just as fine as we currently don't use route relations for shape generation anyway.
* For other consumers (e.g. the public transport map style) this is harder to use though.
* Generating "full" route relations from reduced ones as an OSM changeset is non-trivial as this might require way splitting.

#### Access to Wikidata

* Full dump and differential updates is an Wikimedia Enterprise offering (https://enterprise.wikimedia.com/docs/snapshot/#wikidata-snapshots), but we might be able to get access to that anyway.
* The SPARQL query service is migrated to QLever, significantly improving performance.
* There is a smaller geospatial extract (https://enterprise.wikimedia.com/blog/geospatial-wikidata-dataset/), but we get most of the geospatial data from OSM, so that might not actually help us here.
* All other access APIs are not really useful for us as they tend to be limited to batches of 50 items, while we need sets of 10k to 100k items.
* The query service held up in experiments with listing lines and agencies, so we'd attempt to start with that.

#### Augmentation vs correction

* For now this is only about filling gaps in the input data within the already existing data model (e.g. route colors or localized names).
* Adding additional properties (e.g. the urgently needed logos) is subject to GTFS extensions, and we'd fill gaps there by the same mechanism as the data model evolves.
* Replacing upstream-provided properties with (better) values from OSM/Wikidata is also out of scope for now, as this needs a way to decide what's "better".
* The only exception to this is that we'd like to preserve and pass through Wikidata ids to clients (which effectively is an extension of the data model).

#### Implementation

* MOTIS loads all of OSM already anyway, and also wants to do matching to OSM stops/routes.
* This would already provide a basis for augmenting data from OSM, including Wikidata ids taken from OSM.
* For the Wikidata part, a possible idea would be to generate a pseudo-GTFS feed from it, which is then consumed by MOTIS in addtion. This keeps the translation from the quite different Wikidata data model to the GTFS-based one of MOTIS separate and might allow reusing existing loading and merging infrastructure in MOTIS.
This would start with agency, routes and translations.
* Post-event update: The same pseudo GTFS idea could actually be used for OSM as well: Write an external (osmium based?) script that transforms a planet pbf to a pseudo GTFS, incl. pseudo stop_times.txt with dummy times and with OSM ids as identifiers. This GTFS can then be imported with few tweaks into MOTIS, which does the matching based on coordinates etc as usual. Second benefit: The exact same process can be used for having MOTIS (and also pfaedle?) calculate shapes based on this pseudo GTFS, in order to help other consumers with the reduced wayless route relations (see above). Only some shape export (GTFS again, GeoJSON, GeoParquet, or OSM patch) would be needed in MOTIS.

### Event Planning

Upcoming conferences with a Transitous presence:
* 40C3
* FOSDEM 2027
* FOSGIS-Konferenz 2027

Discussed possible content proposals for those, and updated the events section on the Transitous website.

Upcoming events that might be interesting to attend:
* [NAPCORE Mobility Data Days 2026](https://napcore.eu/about-registration-2026/)
* [ERA Rail Data Forum](https://www.era.europa.eu/content/rail-data-forum-2027-call-abstracts)

### Usage policy

* Requests from generated single-use applications in the main Matrix channel for getting usage approval are getting out of hand.
* Applied some changes to the usage policy (https://github.com/public-transport/transitous/pull/2620) to try to limit this.
* Also excluded those applications from qualifying for the showroom list.

### Surcharges and mandatory reservation

* Service requiring a reservation
  * explicitly requested and bound to a specific trip and seat
  * examples: SNCF TGVs, DB ICEs in France or Belgium (ie. this can be limited to a partial trip)
* Services requiring a surcharge 
  * needing an additional for-pay ticket or ticket supplement compared to "regular" local flex/flat-rate public transport tickets
  * examples: airport shuttle services, heritage railways, aerial lifts or tourist services
* For MOTIS this information is currently already routing-relevant
* Modeling in GTFS:
  * Needs to be also possible per stoptime, not just per trip
  * Option 1: Additional enum in pickup/drop-off types: Should work for reservation, but not for surcharges, as those are quite possible to also occur for on-demand services.
  * Option 2: Extension of booking rules

### Misc

* There's supposedly an Italo NeTEx feed, we should try to integrate that.
* We now have https://mirror.transitous.org/mapterhorn/ and https://api.transitous.org is using our self hosted Mapterhorn tiles for hillshades.


Pad for the entire event: https://pad.lorenz.lu/hackweekend-2026-10-berlin (in German)