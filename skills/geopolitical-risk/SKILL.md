---
name: geopolitical-risk
description: Builds a sourced picture of conflict and security events in a country or area over a time window with the Off-Nadir Delta MCP tools — what happened, what changed, who is said to be responsible, and how sure the record is. Use when the user asks about armed conflict, strikes, military activity, unrest or security risk in a place, or what changed there since a given time.
---

# Geopolitical risk with Off-Nadir Delta

Needs the Off-Nadir Delta MCP server connected (https://offnadir-delta.com/docs/mcp).
Before writing the answer, read `source-policy.md` in this folder and follow it.

## Tool order

Call the tools in this order. Skip a step only when the question does not need it, and say
which steps you skipped.

1. **List the events in the area and window.**
   `query_signals(countries: ["<country>"], categories: ["armed_conflict", "kinetic", "military_activity", "weapons_test", "protest"], startDate: "<YYYY-MM-DD>", endDate: "<YYYY-MM-DD>")`.
   For an area smaller than a country, pass `bbox` instead of `countries`. Without dates, the
   default is the last 24 hours — set the window the user asked about.
2. **What changed, not what is new in the news.**
   `query_developments(bbox: [minLon, minLat, maxLon, maxLat], start_date: "<YYYY-MM-DD>", end_date: "<YYYY-MM-DD>")`,
   or `since: "<ISO time>"` for "since my last check". This tool takes an area, not a country:
   use a box around the country and keep only the events that step 1 also returned (same
   event id), or that name a place in the country. Report `world` changes as changes, except
   a change to `null`, which means the record dropped the value; `interpretation` changes are
   the same reports read again.
3. **Open the events that matter** (at most three):
   `get_event_thread(event_id: "<id>")`. Read `occurrence` (`claimed_by`, `denied_by`),
   `attributed_actor` with `attribution_basis`, `casualties` with `basis` and `disputed`,
   `part_of`, `sequence` and the `sources`. Pick the events with the most outlets
   (`distinct_hosts`) and the highest `geoint_level`, and say which you opened. When the
   rows are incidents of one larger event (the thread's `sequence` names a parent), open the
   parent first: it lists the incidents.
4. **Connections, when the user asks whether events are linked.**
   `get_related_events(event_id: "<id>")`. Only stored relations come back; nearby events are
   not relations.

Do not call `ask_analyst` in this skill: it is a separate, larger agent run. Metered tools spend
tokens; call `get_usage` only when the balance decides what to do next.

## Cautions specific to conflict reporting

- A claim of responsibility is a claim. Put it under *Claimed or disputed* with who made it.
- Do not add the casualties of an event listed in `part_of.parts` to its broader event, and do
  not add counts across events unless each count's `basis` says it is the event's own.
- `geoint_level` and `impact_level` are Delta's rule-based grades. Name them as such; they are
  not a probability.
- The record starts on 2026-09-23. A trend before that date cannot be read from it.

## Answer

Use the answer shape in `source-policy.md`. Under **Next look**, give the time to pass as
`since` on the next check, and the events worth watching (`create_watch` with
`target_type: "event"` or `"area"`) — suggest it; do not create a watch unless the user asks.
