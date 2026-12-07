---
name: maritime-intelligence
description: Answers questions about incidents at sea, ports, straits and warships with the Off-Nadir Delta MCP tools — what happened, where, which ships, what changed, and what is confirmed versus only reported. Use when the user asks about a maritime incident, shipping through a strait or chokepoint, activity at a port, or where a named warship was reported.
---

# Maritime intelligence with Off-Nadir Delta

Needs the Off-Nadir Delta MCP server connected (https://offnadir-delta.com/docs/mcp).
Before writing the answer, read `source-policy.md` in this folder and follow it.

## Tool order

Call the tools in this order. Skip a step only when the question does not need it, and say
which steps you skipped.

1. **Resolve the place, when the user names one.**
   `search_entities(query: "<name>", subtypes: ["port_facility", "chokepoint", "water_body"])`,
   then `get_entity(entity_id: "<id>")` for the place's recent linked events and whether it lies
   in a Joint War Committee listed area (`jwc_listed_areas`).
2. **List the events.**
   `query_signals(linkedTo: "facility:<entity_id>", categories: ["maritime", "kinetic", "military_activity", "transit_anomaly"], startDate: "<YYYY-MM-DD>", endDate: "<YYYY-MM-DD>")`.
   Keep `kinetic`: strikes on ships are recorded under it, not under `maritime`.
   Without a registry place, pass `bbox` instead of `linkedTo`. Without dates, the default is the
   last 24 hours — set the window the user asked about.
3. **Open the events that matter** (at most three):
   `get_event_thread(event_id: "<id>")`. Read `occurrence`, `casualties`, `targets`,
   `official_reports`, `reporting.by_source_kind`, `stage`, `point_basis`, `precision_km`,
   `sequence` (an event made of several incidents lists them) and the `sources`.
   Pick the events with the most outlets (`distinct_hosts`) and the highest `geoint_level`,
   and say which you opened. When the rows are incidents of one larger event (the thread's
   `sequence` names a parent), open the parent first: it lists the incidents.
4. **Warships, when the user names one or an event names one by hull number.**
   `get_vessel(vessel_key: "<navy:hull>")` or `get_vessel(event_id: "<id>")`; for every ship of
   one navy, `get_vessel(navy: "<code>")`. Only warships with a hull number are tracked:
   merchant ships (tankers, container ships) are not, so do not look them up here.
5. **What changed since a time, when the user asks.**
   `query_developments(bbox: [minLon, minLat, maxLon, maxLat], since: "<ISO time>")`.

Do not call `ask_analyst` in this skill: it is a separate, larger agent run. Metered tools spend
tokens; call `get_usage` only when the balance decides what to do next.

## Cautions specific to the sea

- `transit_anomaly` is a measured change in vessel transits through a strait or canal. It says
  that traffic moved, not why.
- `get_vessel` positions are where a ship was reported, not where it is now. Its `line` joins
  reported points in date order — it is not the route sailed.
- `official_reports` (UKMTO, JMIC) means the reports cite the centre as having passed on an
  incident report. Put it under *Reported, not confirmed*.
- `jwc_listed_areas` reads a point against the current circular. It says nothing about rates,
  cover or contract terms; a point near a line is `check_line`.
- An event with `stage: reported` has a country or province, not a position at sea. Do not
  draw a position from it.

## Answer

Use the answer shape in `source-policy.md`. Under **Next look**, list the ships to follow with
`get_vessel`, and whether the place can be watched (`create_watch` with `target_type: "site"`
or `"vessel"`) — suggest it; do not create a watch unless the user asks.
