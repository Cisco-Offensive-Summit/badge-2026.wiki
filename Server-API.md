# Server API

The badge talks to the Flask badge server over **HTTPS JSON**.

**Base URL:** `https://badger.becomingahacker.com/` — configurable via `HOST_ADDRESS` in `secrets.py`.

## Request conventions

Every request:

- uses `Content-Type: application/json` (and `Accept: application/json`)
- includes the badge's `uniqueID` in the JSON body

```json
{ "uniqueID": "<badge unique id>" }
```

`uniqueID` comes from `secrets.py`, populated during provisioning. In app code, go through the `WIFI` helper in [`badge/wifi.py`](https://github.com/Cisco-Offensive-Summit/badge-2026/blob/main/src/badge/wifi.py) rather than raw sockets — it manages connection state, session pooling, and status display.

## Badge endpoints

| Endpoint | Purpose |
|---|---|
| `/badge/gen_token` | Initial provisioning — exchange MAC for a `UNIQUE_ID`. **Locked until the conference starts.** |
| `/badge/request_code` | Get the 6-character account-registration code |
| `/badge/handle` | Badge handle / user identity |
| `/badge/hello` | Fetch name-tag data for the Name Badge app |
| `/badge/schedule` | Conference talk schedule |
| `/badge/schedule_time` | Schedule timestamp, for staleness checks |
| `/badge/list_apps` | List apps available to download |
| `/badge/get_app` | Fetch a specific app payload |
| `/badge/download` | Generic file download |
| `/badge/img/app` | App icon images |
| `/badge/submit_score` | Submit a game score to the leaderboard |
| `/badge/OTA` | OTA firmware manifest (used by the S7+S6 boot combo) |

## RPG endpoints

Used by the CorpoBreach combat client — see [PROJECT_CORPOBREACH.md](https://github.com/Cisco-Offensive-Summit/badge-2026/blob/main/docs/PROJECT_CORPOBREACH.md).

| Endpoint | Purpose |
|---|---|
| `/rpg/badge/player_state` | Current player stats and state |
| `/rpg/badge/find_match` | Enter matchmaking |
| `/rpg/badge/opponent_select` | Choose an opponent |
| `/rpg/badge/match_state` | Poll current match state |
| `/rpg/badge/check_intent` | Check opponent intent |
| `/rpg/badge/submit_move` | Submit a combat move |
| `/rpg/badge/exit_match` | Leave the current match |

Combat is turn-based and **server-authoritative**: the badge submits moves and polls state; it does not compute outcomes.

## Notes

- The badge is **2.4 GHz WiFi only**.
- Server-side request/response schemas live in the badge-website repo — that's the authority on exact field names.
- Badge-to-badge features (e.g. Messenger) may use **ESP-NOW** peer-to-peer instead of the server.
