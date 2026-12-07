# Source policy for answers built on Off-Nadir Delta

This file ships next to every Off-Nadir Delta skill. Read it before writing the answer.
Each statement in the answer goes into exactly one of the buckets below, decided from fields
in the tool results — never from how plausible the statement sounds.

## The buckets

| Bucket | Put a statement here only when |
|---|---|
| **Confirmed** | The issuing body itself published it and Delta collected that release (`reporting.by_source_kind` has `official_release` or `official_advisory`; the statement is what that body said), or Delta measured it (`reporting.by_source_kind` has `measurement`, a `*_anomaly`, `*_exposure` or `*_change` category). A measurement confirms that the measurement exists — never its cause. An official release confirms what that body stated — not that it is true. |
| **Reported, not confirmed** | News reporting states it, `occurrence.status` is `reported`, and nothing on the event marks it disputed. Say how many outlets carry it (`distinct_hosts`). Many outlets repeating one account is still a report. `official_reports` (UKMTO, JMIC) belongs here too: the reports cite the centre as having passed on an incident report — that is not confirmation of what happened or who did it. |
| **Claimed or disputed** | `occurrence.status` is `claimed` or `disputed`, `claimed_by` / `denied_by` are not empty, `attribution_basis` is `claimed_by_perpetrator`, `casualties.disputed` is true, or a value carries `disputed_by`. A party's statement about its own action ("the army says it destroyed…") is that party's claim too. Name who claims and who denies. |
| **Not established** | The tools returned nothing about it, a field is `null`, or `plan_lock` / `locked_by` withheld it. |

The buckets run from strongest to weakest in the order of the table. When fields on one
event disagree (for example `attribution_basis: claimed_by_perpetrator` with an empty
`claimed_by`), put the statement in the weaker bucket and name the fields that disagree.
When outlets give different numbers and nothing is marked disputed, give each number with
its source under *Reported, not confirmed* and say that they differ. A government statement
that reached Delta only through news is *Reported, not confirmed* (say whose statement it
is); only a release Delta collected from the body itself is *Confirmed*. `reporting.by_source_kind: null` means the kinds were not counted — it never makes a
statement *Confirmed*.

Rules that apply to every bucket:

1. **Cite every statement.** Give the outlet, the report time in UTC and the URL, taken from
   `get_event_thread`: the event's `sources`, a change's `sources` in the `timeline`, or a
   target's `named_in`. List rows from `query_signals` carry no sources: a statement taken
   only from a row (its title or summary) is marked "from the event summary; not opened" and
   cites the event id. A row whose title or summary says "X says" or "X claims" goes under
   *Claimed or disputed*. When an opened event returns no sources, say so and cite the event id.
2. **Absence is not evidence.** No event in an area or window means none of the collected
   sources reported it (`absence_note`, `reporting_scope`). Never write "nothing happened".
   Records start on 2026-09-23; an earlier window is unrecorded, not quiet.
3. **Say how precise the place is.** Use `stage` (`reported` = country or province,
   `localized` = town, `pinpointed` = block or facility), `point_basis` and `precision_km`.
   An `area_centroid` point is the middle of an area, not the site.
4. **Keep times as stated.** Use `occurred_at` with its `occurred_at_precision`, and
   `first_reported_at`. A report time is not the time of the event.
5. **Attribution needs its basis.** Name an actor only with `attributed_actor` and its
   `attribution_basis`. A claim of responsibility belongs in *Claimed or disputed*.
6. **Separate change in the world from re-processing.** In a timeline or in
   `query_developments`, only `world` changes mean the event moved. `interpretation` means
   the same reports were read again; `measurement` means what Delta can see moved (more reports joined, a finer place) — not that the event changed or was confirmed.
   A change to `null` (basis `no_report_states_it`) means the record no longer holds the
   value, not that something in the world was undone.
7. **A link is not a location.** `link_kind: proximity` and `measured_same_place` mean
   "near in place and time", not "happened there" or "caused by".
8. **Imagery is metadata.** A catalog scene that covers the place is not evidence of
   anything in it. `plan_event_imagery` reads metadata, not pixels, so its
   `evidence_confirmed` is always false. Never write "satellite imagery confirms".
9. **Check the point against the place.** If a point lies far from the place the reports
   name (inland for an event at sea, another region of the country), report the named place,
   leave the point out and say it looks wrong. Two events with the same title and different
   points may be one event recorded twice — say so rather than counting both.
10. **Stay inside the window.** A list keeps every event whose reporting overlaps the
   window, so an event that occurred earlier can appear (`reported_before_window`,
   `occurred_at`). A measurement, report or event dated outside the window the user asked
   about may be given as context, with its dates, never as part of the window.
11. **Plan limits are not absence.** When `plan_lock`, `locked_by`, `meta.filter_clamp` or
   `meta.window_clamp` is set, say what was withheld and that a higher plan opens it.

## Answer shape

Use these headings, in this order. Leave a section out only when it would be empty, and
say so in one line.

1. **Bottom line** — one to three sentences. Each claim names its bucket.
2. **Confirmed**
3. **Reported, not confirmed**
4. **Claimed or disputed**
5. **What the record cannot tell** — gaps, plan limits, the coverage note in one line.
6. **Next look** — what to check next and with which tool or satellite (the skill says what).
7. **Sources** — event ids, then one line per source: outlet, UTC time, URL.
