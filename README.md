# Off-Nadir Delta — examples

Runnable examples for [Off-Nadir Delta](https://offnadir-delta.com), an AI-ready OSINT and
satellite GEOINT platform: evidence for the next decision. They call its REST API and MCP server:
live, geolocated and source-linked world events, enriched with satellite observability and
collection recommendations.

These are the same example programs shipped with the official Python SDK, kept in sync with it.

## Setup

```bash
pip install offnadir-delta
export OFFNADIR_DELTA_API_KEY=ond_...
```

Create a key at [offnadir-delta.com/account/api](https://offnadir-delta.com/account/api).
The API and MCP server are available on every plan, including the free tier, and usage is
metered against your token balance. Your first call can be a free one:

```bash
curl -H "Authorization: Bearer $OFFNADIR_DELTA_API_KEY" https://offnadir-delta.com/api/v1/usage
```

## Examples

| File | What it does |
|---|---|
| [`python/async_and_imagery.py`](python/async_and_imagery.py) | Async client: concurrently search imagery and stream signals over an AOI. |
| [`python/collection_tasking.py`](python/collection_tasking.py) | A collection manager's loop: rank targets, plan the imagery, check the next pass. |
| [`python/intelligence.py`](python/intelligence.py) | AI assessment and the analyst agent (metered — these are the expensive calls). |
| [`python/mcp_tools.py`](python/mcp_tools.py) | Call the MCP endpoint directly with a static API key. |
| [`python/paginate_and_aggregate.py`](python/paginate_and_aggregate.py) | Iterate every signal across pages and count them by category on the client side. |
| [`python/quickstart.py`](python/quickstart.py) | Fetch the top signals in an area of interest. |
| [`python/webhook_receiver.py`](python/webhook_receiver.py) | Receive watch notifications on your own endpoint and verify each delivery. |

Run any of them with `python python/<file>`.

## Agent Skills

Skills for agents that use the Off-Nadir Delta MCP server and read Agent Skills (`SKILL.md`
folders), such as Claude Code. Each folder is one skill: a `SKILL.md` with the order to call the tools and the
shape of the answer, and `source-policy.md`, which keeps what is confirmed apart from what
is only reported.

| Skill | What it does |
|---|---|
| [`skills/geopolitical-risk`](skills/geopolitical-risk) | Builds a sourced picture of conflict and security events in a country or area over a time window with the Off-Nadir Delta MCP tools — what happened, what changed, who is said to be responsible, and how sure the record is. |
| [`skills/maritime-intelligence`](skills/maritime-intelligence) | Answers questions about incidents at sea, ports, straits and warships with the Off-Nadir Delta MCP tools — what happened, where, which ships, what changed, and what is confirmed versus only reported. |
| [`skills/satellite-evidence`](skills/satellite-evidence) | Works out whether a satellite could check a reported event, what imagery the free catalog already holds before and after it, and when the place can next be imaged, with the Off-Nadir Delta MCP tools. |

Copy a folder into your agent's skills folder (for Claude Code, `~/.claude/skills/`), with the
MCP server connected: https://offnadir-delta.com/docs/mcp

## The same workflows in other surfaces

Each of these jobs can also be run from the web app, over REST with `curl`, or from an
MCP-connected agent. The recipe pages show all four side by side:

- Recipes: https://offnadir-delta.com/docs/recipes
- API reference: https://offnadir-delta.com/docs/api
- MCP server: https://offnadir-delta.com/docs/mcp
- In-browser API playground: https://offnadir-delta.com/docs/playground

## License

Apache-2.0 — see [LICENSE](LICENSE).

---

Generated from the Off-Nadir Delta application repo. Edit the examples there, not here.
