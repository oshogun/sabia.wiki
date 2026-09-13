# Features and Workflow

## Flight recording

The server records one track point per second while airborne and saves the
completed flight to `flights.db`. Duration is derived from those track samples,
so Active Pause, ordinary pause, menus, slew mode, a frozen simulator, and agent
dropouts are excluded.

The Home page shows live status, totals, and recent activity. **All Flights**
(`/flights`) is the complete browser and provides multi-select operations for
trips, combining, and KML export.

## Flight detail

A flight page provides:

- route map and altitude chart;
- statistics and editable notes;
- departure and arrival ICAO codes;
- a PDF flight-plan attachment;
- PDF and KML export;
- planned-leg linking and completion controls where applicable.

## Trips

Select flights in **All Flights** to create a trip or add them to an existing
one. A trip has two views:

- **Overview:** statistics, notes, combined route map, and editable leg table.
- **Atlas:** all legs on one colour-tinted map, airports, aircraft mix,
  countries, longest continuous chain, and planned-route progress.

Sections without useful data are hidden.

## Combining split flights

If a long interruption creates two flight records, select exactly two flights
with track points and choose **Combine Selected**. The records are ordered by
start time, their recorded durations are summed, and a short synthetic segment
joins the two tracks.

The two source records are deleted after a successful merge. This cannot be
undone, so take a backup first if the records matter.

## Little Navmap planned routes

From a trip page, import one or more `.lnmpln` files. Each file becomes a
planned leg with waypoints, cruise altitude, and available SID/STAR/approach
names. Multiple files are chained by matching arrival to the next departure;
ambiguous routes fall back to upload order with a warning.

Planned distance is labelled **approx.** because `.lnmpln` waypoint chains may
not contain the complete procedures actually flown.

### Active trip and automatic matching

Only one trip can be active. On takeoff within roughly 10 NM of an unflown
planned leg's departure, msfslogger can link the new flight to that leg. On
landing:

- a matching arrival marks the leg **flown**;
- a non-matching arrival marks it **diverted** and records the deviation;
- the recorded flight is retained in either case.

Marking a trip active is optional and does not change ordinary flight recording.

### Manual linking

A flight can be manually linked or unlinked from an unflown leg on any trip.
For an already completed flight, use its flight detail page to mark the linked
leg flown. Manual completion records arrival deviation but never labels the leg
diverted. Reversing it returns the leg to planned without unlinking the flight.

## Nearby simulator traffic

The live map can display nearby AI and multiplayer aircraft received from the
agent. Traffic is memory-only, expires after ten seconds, and is never included
in the log or exports. See [Windows Agent](Windows-Agent#nearby-traffic).
