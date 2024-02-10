# MOTIS Notes

## Reading/Watching Material

* https://motis-project.de/docs/api/
* https://archive.fosdem.org/2023/schedule/event/rot_motis/
* https://pretalx.com/fossgis2022/talk/SZQT9E/ (in German)

## API Observations

* Be aware of https://github.com/motis-project/motis/issues/433 when testing against the public demo server.
* There are detail controls for access/egress modes for journeys but not for the transport modes themselves it seems. Think e.g. of D-Ticket users wanting to exclude long distance trains and operators/providers not covered.
* Times are all specified in UNIX timestamps, how do we translate that back to the corresponding local timezone everywhere?
* Backward search (ie. searching journey by arrival time) is really backward, ie. `start` and `destination` change their meaning. That's fine, but very different from how other APIs deal with this.

## Operational Considerations

* Many bundled dependencies, some haven't been updated in a while and potentially interact with hostile data (e.g. Flatbuffers). Is there a security problem?
* Should we expose MOTIS directly or put it behind a Apache/nginx/etc reverse proxy for SSL termination and handling the static content/UI? Would remove the HTTP and SSL parts in MOTIS from direct exposure to hostile input, and potentially give us support for more protocol details (HTTP2, compression, etc) should that be lacking in MOTIS' internal HTTP server.
* Is there support for incremental OSM data updates? The full import process for this is very expensive.