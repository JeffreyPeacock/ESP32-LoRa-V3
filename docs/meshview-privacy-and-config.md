# meshview: what is configurable, and what it sends out

Read on 2026-12-06 from upstream `pablorevilla-meshtastic/meshview` at commit
`4249980`, which is the version pi4 runs, and from the Arizona community fork
`ArizonaMeshtasticCommunity/meshview` at its `master`. Every statement below was
checked against the source, not taken from the README.

This exists because the Arizona group forked meshview on the belief that it
uploads data to `meshview.world`. It does not. The rest of this file records what
the software actually offers and what the fork actually changed.

## The configuration surface

There is one INI file. `meshview/config.py` reads it into a dictionary at import
time. The path comes from `--config`, and the default is `config.ini`. There are
no environment variables.

These are the keys the code reads. Anything else in a sample file is ignored.

```ini
[server]   bind, port, tls_cert, acme_challenge
[site]     domain, language, title, message, starting,
           nodes, chat, everything, graphs, stats, net, map, top,
           map_top_left_lat, map_top_left_lon,
           map_bottom_right_lat, map_bottom_right_lon,
           map_interval, firehose_interval,
           weekly_net_message, net_tag
[mqtt]     server, port, username, password, topics,
           skip_node_ids, secondary_keys
[database] connection_string
[cleanup]  enabled, days_to_keep, hour, minute, vacuum,
           backup_enabled, backup_dir, backup_hour, backup_minute
[snapshot] hour, minute
[logging]  access_log, db_cleanup_logfile
```

Configuration is read once, at import. A process that was running before the
file changed keeps the old values and reports no error. The web process and the
ingest process are separate, so restarting one and not the other leaves them
disagreeing. The symptom is `/api/config` reporting a topic list that the file on
disk no longer matches.

## Two documented keys do nothing

`sample.config.ini` ships both of these, and neither reaches any code.

`conversations` has zero references in the codebase. The key the code reads is
`chat`, which is absent from the sample file and defaults to true. Setting
`conversations = False` does not hide the chat page.

`firehose_interal` is missing a letter. The code reads `firehose_interval`, so
the value in the sample file is ignored and the default of three seconds applies.

Our `config.ini` on pi4 inherited both.

## The site toggles do not protect anything

`nodes`, `chat`, `everything`, `graphs`, `stats`, `net`, `map` and `top` are
delivered to the browser by `/api/config` and consumed only by the menu builder
in `base.html`. No route in `web.py` checks them. Setting `map = False` removes
the menu link, and `/map` still serves to anyone who types it. These toggles hide
links, not data.

## Three levers that do work

`[mqtt] skip_node_ids` is the strongest. It is enforced in `mqtt_reader.py`,
where a matching packet reaches `continue` before it is counted or written. The
data never enters the database.

`[cleanup] enabled` with `days_to_keep` bounds how much history exists. The
default is 14 days.

`[mqtt] topics` with `secondary_keys` decides what is ingested at all and what
can be decrypted.

## meshview sends nothing outward

Five checks, each one proved able to fire before its silence was trusted.

There are no MQTT publish calls. The client is `aiomqtt.Client`, opened in
`mqtt_reader.get_topic_envelopes`, which subscribes to the configured topics and
iterates `client.messages`. A grep for `subscribe` returns hits, and the same
pattern set for `publish` and `will_set` returns nothing.

There is no HTTP client anywhere. Every aiohttp import is `from aiohttp import
web`, which is the server side. There is no `ClientSession`, no `requests`, no
`urllib.request`, no `httpx` and no `urlopen`. The Python has no means to post
anything to anyone.

Every `fetch` in every template and static file is a relative path to the
instance's own API. There is no fetch to an absolute external origin, no
`XMLHttpRequest`, no WebSocket to an external host, no `navigator.sendBeacon`,
and no analytics call.

`requirements.txt` contains no telemetry or analytics package.

The only reference to `meshview.world` in the entire tree is one anchor tag in
`base.html`. It is a link with a bare href, no query string and no token.

## How meshview.world builds its instance list

By polling, from outside. Every meshview serves `/version`, which returns semver
plus the git revision, `/api/nodes`, which gives the node count, and `/health`,
which returns status, version, git revision, database connectivity, database size
and seconds since the last message. All three answer without authentication. The
version column in the upstream README has the exact `3.0.5 (bdf70da)` shape that
`/version` produces.

Nothing in the code registers or announces an instance. A site appears on that
list because it is publicly reachable, not because the software told anyone.

## Only one outbound link carries noreferrer

The `meshview.world` anchor is written `target="_blank" rel="noopener
noreferrer"`. The `noreferrer` token suppresses the `Referer` header and blanks
`document.referrer` in the opened page, and `noopener` severs `window.opener`. So
clicking it tells the destination that a visitor arrived, by IP address, and
nothing about which instance they came from.

Every Google Maps link has `target="_blank"` and no `rel` at all. One is
generated in `web.py` as the pretty payload for every POSITION packet:

```
https://www.google.com/maps/search/?api=1&query=<lat>,<lon>
```

Clicking one sends a `Referer` and puts a node's coordinates into a third party
URL as query parameters. How much of the referring URL goes depends on the
`Referrer-Policy` header the front door sets. Under
`strict-origin-when-cross-origin` the origin goes and the path does not.

## A public instance serves its whole database

This is a property of the software, not a misconfiguration. Every route in
`web.py` and `api.py` is a GET, so the exposure is disclosure only and nothing
can be modified or deleted through it. But there is no authentication of any
kind, and no option to add any.

`/api/nodes` returns every node with `last_lat` and `last_long`. `/api/packets`
renders each payload as protobuf text, so a POSITION packet carries `latitude_i`
and `longitude_i` in the `payload` field. Direct message text is the one thing
withheld: upstream replaces the payload of any non-broadcast text message with
`<redacted>` before it reaches the API. Broadcast channel text is served in full.

`/api/packets` orders newest first and accepts only `since`, a lower time bound,
so it cannot be paged backward through history. Partitioning a query by sender
keeps each response under the server's 1000 row clamp, and `/api/stats/count`
publishes the total, so completeness is checkable from outside.

If an instance must not be readable by the public, the control has to sit in
front of it. The Arizona community put single sign on, tied to their Discord, in
front of theirs. Nothing inside meshview can do this.

## The Arizona fork is four commits

Their `master` is upstream `4249980` plus four substantive commits, all merged.
The merge base equals upstream HEAD, so the fork carries no divergence to
reconcile.

| Change | Config driven | Upstreamable as written |
|---|---|---|
| Remove the MeshviewWorld link from `base.html` | no | no, it deletes a feature |
| Add `[site] private_history_node_ids` | yes | yes |
| Redirect traceroute graphs to `graphs.azmsh.net` | no | no, the host is hardcoded |
| Database performance and reliability, about 680 added lines | n/a | yes |

The database work is the part worth having: a WAL checkpoint every 300 seconds,
reader pragmas with `query_only` and explicit pool bounds, writer `busy_timeout`
reduced from fifteen minutes to thirty seconds, backups by `VACUUM INTO` with
gzip and a disk space precheck, an orphaned traceroute sweep, a new
`meshview/cache.py` with TTL caching for `/api/edges` and `/api/stats`, and a
migration adding hot path indexes.

The traceroute redirect is the part to leave behind. `MESH_GRAPH_BASE_URL` is a
module constant, and the original handler bodies are left unreachable below the
`raise`. Carrying that commit would send our traceroute links to their graph
server.

## Their position privacy feature is bypassable

`private_history_node_ids` takes a comma separated list of node IDs and clamps
`/api/packets` to a limit of 1, so the current position pin still renders and no
breadcrumb track is drawn. The clamp fires only when the port number is
`POSITION_APP` and `from_node_id` is on the list. Two requests return the full
history anyway:

- `/api/packets?node_id=<id>&portnum=3` uses the legacy `node_id` parameter,
  which matches either end of a packet. `from_node_id` stays `None`, so the
  clamp does not fire.
- `/api/packets?from_node_id=<id>&limit=1000` with no port number returns every
  packet type, positions included, unclamped.

The fix is small. Apply the clamp for the `node_id` parameter as well, and when
the port number is unset.

## The fork does not fix the gateway flag bug

`mqtt_store.py` in the fork is byte for byte the same as upstream here. It adds
the node to `MQTT_GATEWAY_CACHE` and then issues a bare `UPDATE` against the node
row. If the row does not exist yet, the update matches nothing, the cache entry
prevents any retry, and `is_mqtt_gateway` stays false permanently.

That is meshview issue #153, which was still unfixed on `develop` when we
checked. It explains why azmsh.net shows "MQTT Gateway: No" for FTG1. Running
their fork would not change it. Only restarting their ingest, or updating the row
directly, clears it.
