# Transitous Hack Weekend Berlin, January 9-11 2026

## When

Start: Friday, 2026-01-09, 15:00

End: Sunday, 2026-01-11, ca. 14:30. We have a hard limit there as there's another event in the same venue starting at 15:00.

## Where

[WikiBär](https://de.wikipedia.org/wiki/Wikipedia:WikiB%C3%A4r)

Köpenicker Straße 45

Berlin



[OSM](https://www.openstreetmap.org/node/6488130826)

## Participating

Anyone interested in or contributing to Transitous and related/adjacent topics is welcome to join. There's room for about 15 people.

Please indicate whether you want to participate in the [Transitous Matrix channel](https://matrix.to/#/#opentransport:matrix.org), so we can contact you e.g. in case of changes.

## Attendees
* Felix
* Jannis
* ~~Jonah~~
* Robin
* Volker
* Sebastian (Friday only)
* networkException (Saturday/Sunday)
* ...

## Topics
* SIRI FM elevator data
* NeTEx use on Transitous
* Code of Conduct
* ...

## Notes


#### Grafana Dashboard
* provide to the community to build custom dashboards for helping with maintaining feeds and working on improving data quality
* probably should be under a transitous domain and linked from the transitous website
* stats.transitous.org exists now

#### Website
* Clarify Matrix channels on the website, to avoid people ending up reporting Transitous issues in the general open-transport channel.
    * Put that also in the nav bar on the website (but we failed to actually do that)
* transitious.org typo domain, transitous.com domain?

#### Wikidata
* How can we use that as the canonical source for augmented data (colors, logos, translated names, extended route types, etc)?
* Main challenge is reliable matching to GTFS elements
    * A combination of name, (basic) route\_type, fuzzy-matched agency and sequence of stop locations might be reliable, needs evaluation
    * Matching table for (Agency Name, Route Type, Route Short Name) with empty fields matching anything (wildcards) -> Action Columns (updated display\_name, updated route\_type, etc.) with empty fields meaning "no update" => More declarative way to describe most commonly used update logic

#### Elevator Data
* SIRI-FM example (basic Fasta conversion) : [https://mobilithek.info/offers/930558234532405248](https://mobilithek.info/offers/930558234532405248)
    * this lacks a way to map DIID to geo coordinates, that's neither possible with the current FaSta data, nor the OpenStation data
* SIRI-SX with elevator failures available in CH: [https://opentransportdata.swiss/de/cookbook/event-cookbook/siri-sx/](https://opentransportdata.swiss/de/cookbook/event-cookbook/siri-sx/) (use the "unplanned" variant)
* neither has coordinates, we need to map this to OSM based on the identifiers
    * CH actually uses OSM ids
    * DE uses DIID that first needs to be added to OSM
* How should identifiers like the DIID be added to OSM? We have no mapping to geographic coordinates for them.

#### Routing for blind users
* criteria:
    * tactile paving/high contrast stairs
    * prefer elevators, penalty for stairs/steps
    * handrails (might need left/right distinction at stairs)
    * sign posted at (as directional property)
    * walking usually at edges, when there's no tactile markers
    * prefer traffic lights/elevators/etc with acoustic markers or voice output
* route verbalization
    * prepare texts for TTS, spoken text can be different from displayed text (e.g. arrows, abbreviations, symbols, etc)
    * refer to POIs
    * tactile paving attention markers can be used as orientation point, similar for steps/crossings/kerbs, kerb types and heights
    * announce available of audio information, especially when on-demand (traffic lights or platform information, for example)
    * announce road or cycle way crossings
    * announce doors and their properties
    * fair gates (automatic vs. a manual one e.g. also for wheelchair users)

#### GTFS Pathways 
* vs OSM routing: better accessibility properties, where available (labels on paths, OSM has more attributes)
* in some cases (e.g. VBB, MTBA) has very detailed data, with useful labels/descriptions for each edge
* there is a GTFS Pathways Update Extensions for elevator live data, but lost Google buy-in
* might be useful as an OSM QA tool

#### On Trip Queries
* could be implemented as an "exact match" flag for the departure location, which is then the id of the platform of the next stop on the current trip
* with that, the current train is immediately accessible, while any other transfer or intermodal connections (requires useStopCoordinates) are correctly calculated

#### NeTEx deployment on Transitous
* current implementation is very specific to individual feeds/profiles, so any feed that is added needs to be manually tested beforehand
* DELFI NeTEx misses precise bus stop location references that do exist in DELFI GTFS, so that's a step back, no short term fix expected
    * we could probably make that work with a bunch of Lua regex to fix the platform names that DELFI has fixed in GTFS
    * we would gain proper train names on long distance (ie. RJX, ECE, EC etc), and vehicle attributes
* see also [https://github.com/mfdz/NeTEx-feeds-issues](https://github.com/mfdz/NeTEx-feeds-issues)
* Swiss NeTEx
    * matching issues with SIRI-ET (75%), needs augmentation with their stop registry, like it's done in DE
    * would give us train numbers on international trains, and vehicle attributes
* French NeTEx
    * would give us proper names and route types for TGV, IC, TER and RER
    * downsides: no realtime matching, GTFS seems to contain more data
    * approach to explore:
        * load NeTEx, GTFS and GTFS-RT (in that order)
        * should give us NeTEx data where available, fill the gaps from GTFS and match realtime
        * tested, kinda works, but:
            * merge failures causing duplicated trips (same as already in production with other feeds)
            * realtime data when applied to NeTEx trips loses the actual delay information: identified as a more general, preexisting MOTIS issue, will get fixed
            * we lose line colors
    * NeTEx file contains a 3Mb Hafas conversion log file
* Felix has Lua scripts for the DE, CH and FR feeds that we can reuse
    * NeTEx will require more mapping in Lua, but that's static and specific for the used profile/producer software
* Norway hasn't been tried yet, would be interesting as there Flex services are NeTEx-only
* Transitous' pipeline is not yet prepared for downloading NeTEx feeds
    * PR created for basic support for fetch and config generation
    * replacement for the validity period check? seems non-trivial to determine the validity period of a NeTEx feed

#### Coach auto-detection in MOTIS
* currently MOTIS automatically changes busses to long-distance coach when their bounding box exceeds 100km, as there are corner cases where this is undesirable (e.g. Volanbus)
* this logic is being removed, exposing a bunch of coach services without the correct route types
    * needs Lua scripts to fix those

#### Map fonts
* Current state is not updatable as-is, the referenced tooling is no longer buildable
* MapLibre's demotiles have working font files though, so we switch to those instead
* PRs for the involved repos have been created/merged

#### comparison of GTFS-RT -> GTFS matching between MOTIS and Jannis' implementation
* done by Robin and Jannis
* [gtfs-rt-metrics-service]([https://github.com/OpenDataVBB/gtfs-rt-metrics-service)](https://github.com/OpenDataVBB/gtfs-rt-metrics-service)) vs MOTIS, with Flix(bus) GTFS/GTFS-RT data
* after dodging loads of edge cases (and [a bug in the GTFS-RT feed]([https://github.com/public-transport/transitous/pull/1511#issuecomment-3733431317))](https://github.com/public-transport/transitous/pull/1511#issuecomment-3733431317))) and understanding some historical design decisions in [MOTIS' railviz code]([https://github.com/motis-project/motis/blob/4f8913eb800b2598232a7e85f6b9383c477cdfd3/src/railviz.cc)](https://github.com/motis-project/motis/blob/4f8913eb800b2598232a7e85f6b9383c477cdfd3/src/railviz.cc)), we eventually discovered that the computed RT coverage metrics are equal 🎉

#### Code of Conduct
* copy one from elsewhere (e.g. MOTIS or KDE)
* add to Github repo and website
* set up contact forwarding email on the transitous.org domain
* [https://github.com/public-transport/transitous/pull/1840](https://github.com/public-transport/transitous/pull/1840)

#### GBFS
* we need a way to remove the overlap between multiple GBFS v3 manifests, e.g. between the Swiss and Mobidata BW aggregate feeds.
    * Mobidata BW says the systemId field in their aggregate feed is unique and stable, so a manual exclusion list on that might work
* for citybik.es integration, we are waiting for the GBFS v3 manifest containing a source feed URL for proxied rather than synthesized feeds, so we don't lose e.g. geo fencing area information.

#### Misc
* inverse document frequencies for geocoding
* Improving the deduplication algorithm and location matching
* AIS-based realtime feed
* reverse proxy setup
* SIRI SX support for service alerts added to MOTIS





Previous Hack Weekend: https://github.com/public-transport/transitous/wiki/Transitous-Hack-Weekend-Berlin,-July-2025