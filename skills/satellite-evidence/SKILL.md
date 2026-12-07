---
name: satellite-evidence
description: Works out whether a satellite could check a reported event, what imagery the free catalog already holds before and after it, and when the place can next be imaged, with the Off-Nadir Delta MCP tools. Use when the user asks whether an event can be verified from orbit, which scenes exist, or when the next Sentinel or commercial pass is.
---

# Satellite evidence with Off-Nadir Delta

Needs the Off-Nadir Delta MCP server connected (https://offnadir-delta.com/docs/mcp).
Before writing the answer, read `source-policy.md` in this folder and follow it.

## Tool order

Call the tools in this order. Skip a step only when the question does not need it, and say
which steps you skipped.

1. **Find the event.**
   `query_signals(q: "<words from the user's question>", startDate: "<YYYY-MM-DD>", endDate: "<YYYY-MM-DD>")`
   or with `bbox`. Note `collection.observable`, `collection.level`, `stage` and `point_basis`
   of the event you pick. If the user already gave an event id, start at step 2.
2. **Read the event.**
   `get_event_thread(event_id: "<id>")` for the sources, `occurrence`, `occurred_at` and
   `precision_km` — the answer needs them to say what is reported about the event itself.
3. **Get the imagery plan for that event.**
   `plan_event_imagery(event_id: "<id>", analysis_goal: "<goal>")`, with the goal from this table:

   | The event | `analysis_goal` |
   |---|---|
   | Strike, explosion, collapse, fire at a building or site | `damage_assessment` |
   | Flood | `flood_mapping` |
   | Wildfire | `wildfire_assessment` |
   | Ships at a port or anchorage, a blockade, a gathering of vessels | `vessel_presence` |
   | A ship or aircraft missing or sunk at sea — the question is about the vessel | `maritime_search` |
   | A spill, or a slick or debris after a sinking or grounding | `oil_spill` |

   Read `comparison`, `availability` and `usable_count`, at the top and for each step.
4. **List scenes, when the user wants them.**
   `search_imagery(bbox: [minLon, minLat, maxLon, maxLat], collection: "sentinel-1-grd", eventDate: "<YYYY-MM-DD>", eventPoint: [lon, lat], startDate: "<YYYY-MM-DD>", endDate: "<YYYY-MM-DD>")`,
   then the same with `collection: "sentinel-2-l2a"` and `cloudCoverMax`. Use the plan's
   window; `search_imagery` searches at most the latest 30 days of it, so compare the two by
   scene date, not by count.
5. **When the place can next be imaged** (at most 7 days ahead). Ask for the free and the
   commercial satellites separately, so the result stays small:
   `predict_satellite_passes(lat: <lat>, lon: <lon>, end_date: "<YYYY-MM-DD>", satellites: ["sentinel-1", "sentinel-2"], max_passes: 10)`,
   then `predict_satellite_passes(lat: <lat>, lon: <lon>, end_date: "<YYYY-MM-DD>", satellites: ["iceye", "capella", "umbra", "worldview", "skysat"], max_passes: 10)`.

Do not call `ask_analyst` in this skill: it is a separate, larger agent run. Metered tools spend
tokens; call `get_usage` only when the balance decides what to do next.

## Cautions specific to imagery

- Every result here is catalog metadata. A scene that covers the place shows that a look
  exists — not what it shows. Write "a post-event Sentinel-1 scene exists", never "imagery
  confirms".
- A same-day scene is `same_day_unknown`, not post-event, unless the event time is known.
- Sentinel-1 radar works through cloud and at night; Sentinel-2 needs a clear sky.
- A pass is a geometric opportunity. No operator's plan was consulted, so a commercial pass is
  not a scheduled image. `retrieval_ok: false` means timing is unavailable, not "no passes".
- When `stage` is `reported` or `point_basis` is `area_centroid`, the place is an area, not a
  site: say the imagery covers the area, and that the site inside it is unknown.
- When `collection.observable` is false, Delta's record does not expect the event to be
  visible from orbit. Say so, with `collection.level`, before suggesting any imagery.

## Answer

Use the answer shape in `source-policy.md`. Under **Next look**, give the first free pass
(Sentinel-1, Sentinel-2) and the first commercial opportunity separately — the earliest pass
of a taskable satellite, and the earliest one the result says can still be ordered — and whether a
before/after pair already exists (`comparison`).
