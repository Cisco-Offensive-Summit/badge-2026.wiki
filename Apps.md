# Apps

Apps live in [`src/apps/`](https://github.com/Cisco-Offensive-Summit/badge-2026/tree/main/src/apps) and are **auto-discovered** by the launcher — no registry to update.

Names below are the `app_name` values from each `metadata.json`, i.e. what actually appears on the badge.

## Bundled apps

| Name on badge | Directory | Author | Description |
|---|---|---|---|
| Name Badge | `hello` | phimckni | Put your name on this. Or something else. |
| Badge Registration | `register` | phimckni | QR code to link the badge to an account |
| App Store | `appStore` | phimckni | Download more apps from the server |
| Summit Schedule | `schedule` | samaclea | Conference talk schedule |
| Not Simon! | `simon` | aarhodes | Memory pattern game |
| Masher | `masher` | aarhodes | Reaction / button-mashing game |
| Legally Distinct Totris | `totris` | samaclea | Falling-block game. Not Tetris. Promise. |
| 1-16 Step Sequencer | `sequencer` | suddesai | 16-step LED sequencer |
| BLINK | `blink` | padewitt | Simple LED demo |
| Leet Badge | `leetbadge` | pgiblock | Flashy display effects |
| Messenger | `messenger` | alininge | Badge-to-badge messaging |
| Display Bitmaps | `printbmp` | samaclea | Show BMP images |
| Badge AI assistant | `baidge` | dstarnow | Ask a question, get an answer |
| CorpoBreach | `corpo_breach` | Offensive Summit | PvP RPG badge client for Project CorpoBreach |

## Anatomy of an app

```
src/apps/<app_name>/
├── code.py           Main app code (required)
├── metadata.json     Name, author, info (required)
├── icon.bmp          128×76 BMP launcher icon (required)
└── boot.json         Optional boot configuration overrides
```

`metadata.json`:

```json
{
  "app_name": "My App",
  "author": "you",
  "info": "What it does."
}
```

### Launcher sort order

Some apps set an optional `"sort"` key (`"+"` or `"-"`) to bias their position in the launcher list. Games commonly use `"-"`. Omit it for default ordering.

## Writing an app

Create the directory, drop in the four files, copy to `CIRCUITPY`, reboot. The launcher picks it up.

New to this? Follow the step-by-step walkthrough: **[Writing Your First App](Writing-Your-First-App)**.

Full technical reference, including the app lifecycle, screen handling, button/event APIs, and a pitfalls section: **[APP_DEVELOPMENT.md](https://github.com/Cisco-Offensive-Summit/badge-2026/blob/main/docs/APP_DEVELOPMENT.md)**.

Useful references while building:

- [BADGE_MODULES.md](https://github.com/Cisco-Offensive-Summit/badge-2026/blob/main/docs/BADGE_MODULES.md) — `screens`, `buttons`, `events`, `neopixels`, `wifi`, …
- [LIB_MODULES.md](https://github.com/Cisco-Offensive-Summit/badge-2026/blob/main/docs/LIB_MODULES.md) — NVM, QR bitmaps, scrollable lists, leaderboard
- [Server API](Server-API) — for apps that talk to the server

## Downloadable apps

The **App Store** app fetches apps at runtime via `/badge/list_apps` and `/badge/get_app`, writing them into `/apps/` on the badge filesystem. Downloaded apps are structurally identical to bundled ones.
