# Writing Your First App

This is a hands-on walkthrough: by the end you'll have a working app on your badge that draws to both screens, responds to buttons, and returns cleanly to the launcher.

It assumes your badge already boots and shows the launcher. If not, start with [Getting Started](Getting-Started).

> **Want the reference instead of the tutorial?** Every API, signature, and edge case is in [APP_DEVELOPMENT.md](https://github.com/Cisco-Offensive-Summit/badge-2026/blob/main/docs/APP_DEVELOPMENT.md). This page is the friendly on-ramp.

## The 60-second version

An app is a folder in `src/apps/` with four files. Copy it to the badge, reboot, and the launcher finds it. There is no registry to update and nothing to compile.

```
src/apps/greeter/
├── code.py           what runs (required)
├── metadata.json     name, author, description (required)
├── icon.bmp          128×76 launcher icon
└── boot.json         only if your app writes files
```

## Step 1 — Make the folder

```bash
mkdir -p src/apps/greeter
```

Name it something short and lowercase. The folder name is what you'll see in logs; the pretty name comes from `metadata.json`.

## Step 2 — Describe your app

`src/apps/greeter/metadata.json`:

```json
{
  "app_name": "Greeter",
  "author": "your_handle",
  "info": "Says hello and counts your button presses."
}
```

That's the whole file. `app_name` shows up in the launcher, `info` in the App Store detail view.

## Step 3 — Write the code

Here's a complete, working app. Read the comments — they point out the parts that trip people up.

`src/apps/greeter/code.py`:

```python
import asyncio
import microcontroller
import supervisor

import badge.events as evt          # a module alias, NOT `from ... import evt`
from badge.buttons import any_button_downup, start_downup_tasks, start_tasks
from badge.constants import BLACK
from badge.events import BTN_A_DOWNUP, BTN_D_DOWNUP
from badge.neopixels import neopixels_off, set_neopixel
from badge.screens import (EPD, LCD, center_text_x_plane, clear_screen,
                           epd_print_exception, set_background)

# Stop the badge restarting your app every time a file is saved.
supervisor.runtime.autoreload = False


def draw_title():
    # set_background() REPLACES everything on the screen, so call it first.
    set_background(EPD, BLACK)
    EPD.root_group.append(center_text_x_plane(EPD, "Hello, Summit!", y=20))
    EPD.root_group.append(center_text_x_plane(EPD, "S4 = count   S7 = quit", y=150))
    EPD.refresh()          # e-ink needs an explicit refresh; this one is slow


def draw_count(n):
    clear_screen(LCD)      # also replaces the screen contents
    LCD.root_group.append(center_text_x_plane(LCD, "Presses:", y=50))
    LCD.root_group.append(center_text_x_plane(LCD, str(n), y=75, scale=2))


async def main():
    draw_title()

    # Start the button machinery: poll the pins, turn press+release into a
    # single event, then run any @on(...) handlers. All three, in this order.
    start_tasks(interval=0.05)
    start_downup_tasks()
    evt.start_tasks()

    count = 0
    draw_count(count)

    while True:
        btn = await any_button_downup()

        if btn == BTN_D_DOWNUP:            # S7 — see the naming note below
            break

        if btn == BTN_A_DOWNUP:            # S4
            count += 1
            set_neopixel("a", 0x00FF00)
            draw_count(count)

    # Always tidy up: the LEDs stay lit otherwise.
    neopixels_off()
    microcontroller.reset()                # returns to the launcher


# If anything goes wrong, put the traceback on the e-ink screen so you can
# actually read it without a serial cable.
try:
    asyncio.run(main())
except Exception as e:
    epd_print_exception(e)
```

### Two imports everybody gets wrong

Copy the import block above exactly. Two lines in it are counter-intuitive:

| Don't write | Write | Why |
|---|---|---|
| `from badge.events import evt` | `import badge.events as evt` | There is no object called `evt` — it's just the conventional nickname for the *module*. |
| `from badge.events import any_button_downup` | `from badge.buttons import any_button_downup` | It waits on an event, but it lives in `buttons`. |

Both mistakes fail instantly on the first line of your app, so they're easy to
spot — but they're also easy to copy from older code snippets floating around.

The three start-up calls are also easy to get wrong. There's a shortcut called
`all_tasks()` that bundles the first two, but **it quietly ignores the `interval`
you pass it**, so it always polls as fast as possible. Calling `start_tasks()`
and `start_downup_tasks()` yourself, as above, is the way to actually control the
polling rate.

## Step 4 — Add an icon

The launcher needs a **128×76 pixel BMP** named `icon.bmp`. This size is not a suggestion — the launcher swaps icon bitmaps in place as you scroll, so a wrong-sized icon visibly breaks the list.

If you skip it, the badge quietly uses a default icon, which is fine while you're developing.

```bash
# Any image editor works; from the command line with ImageMagick:
magick myart.png -resize 128x76! -colors 16 BMP3:src/apps/greeter/icon.bmp
```

## Step 5 — Put it on the badge

Copy the folder to the `CIRCUITPY` drive and reboot:

```bash
cp -r src/apps/greeter /Volumes/CIRCUITPY/apps/     # macOS
```

**If you're on Linux and mounted CIRCUITPY yourself, run `sync` and unmount *before* resetting the badge.** Resetting while the drive is still mounted means your computer and the badge are both writing the same filesystem, which corrupts it. This is the single easiest way to ruin a badge's day.

Reboot, press **S4** until you see Greeter, then **S7** to launch it.

## Understanding the two screens

The badge has two displays and they want to be used differently.

| | LCD (color, 128×128) | E-Ink (264×176) |
|---|---|---|
| Updates | Instantly, by itself | Only when you call `EPD.refresh()` |
| Speed | Fast | ~2.5 s first refresh, ~0.9 s after |
| Keeps image without power | No | Yes |
| Good for | Scores, menus, animation, anything that changes | Titles, instructions, button labels, final results |

Rule of thumb: **anything that changes goes on the LCD; anything that stays goes on the e-ink.** Refreshing e-ink in a loop makes your app feel broken, because each refresh freezes everything else — including button handling.

### The screen-clearing gotcha

`clear_screen()` and `set_background()` don't empty the screen — they hand you a **brand new** one. If you saved a reference to the old screen contents, it's now disconnected and nothing you add to it will appear:

```python
group = LCD.root_group
clear_screen(LCD)
group.append(label)        # nothing happens, group is orphaned
```

Always build your display *after* clearing:

```python
clear_screen(LCD)
LCD.root_group.append(label)   # correct
```

This one costs everybody an afternoon at least once.

## Buttons: S4 is "A", and the order flips

The badge is silkscreened **S4, S5, S6, S7**. The code calls them **A, B, C, D**. They run in *opposite* directions:

| Button on badge | Use this in code | LED next to it |
|---|---|---|
| **S4** | `BTN_A_DOWNUP` | `set_neopixel("a", …)` |
| **S5** | `BTN_B_DOWNUP` | `set_neopixel("b", …)` |
| **S6** | `BTN_C_DOWNUP` | `set_neopixel("c", …)` |
| **S7** | `BTN_D_DOWNUP` | `set_neopixel("d", …)` |

So `board.BTN1` is the button labelled S7. If your controls come out backwards, this is why. Stick to the `BTN_A`…`BTN_D` event names and you'll be fine.

`await any_button_downup()` waits for the next press-and-release and tells you which button it was. That's usually all you need. If you'd rather react to presses as they happen, use the decorator style:

```python
import badge.events as evt
from badge.events import on, BTN_A_PRESSED
from badge.neopixels import set_neopixel

@on(BTN_A_PRESSED)
def pressed(event):
    set_neopixel("a", 0xFF0000)
```

Decorators must sit at the top level of your file, before you call `evt.start_tasks()` — that call is what actually starts them running.

### Presses can be missed

Button presses are not queued. If your app is busy — refreshing e-ink, sleeping, waiting on the network — a press that happens during that time is simply gone. Nothing is buffered for you.

So: keep the main loop responsive, use `await asyncio.sleep()` rather than `time.sleep()`, and don't be surprised when you need to prompt the user again after a slow e-ink refresh.

## Lighting up the LEDs

```python
from badge.neopixels import set_neopixel, set_neopixels, neopixels_off

set_neopixel("a", 0xFF0000)                 # one LED, red
set_neopixels(0xFF0000, 0x00FF00, 0, 0)     # all four at once
neopixels_off()
```

Brightness is deliberately set low (5%). Please leave it there — four LEDs at full blast draw enough current to brown out a badge running on battery. Bright flashes are fine; bright *forever* is not.

Always call `neopixels_off()` before you exit, or your app leaves the LEDs glowing under the launcher.

## Leaving your app

Exit with **`microcontroller.reset()`**. It looks drastic, but it's the normal, correct way home — the badge reboots straight into the launcher and clears out your app's settings on the way.

Avoid `sys.exit()`: it gets you back to the launcher but leaves your app's boot configuration applied.

## If your app writes files

The badge filesystem is read-only by default. To save anything, add `boot.json`:

```json
{ "mount_root_rw": true, "disable_usb_drive": true }
```

Both keys are needed together — the badge can't hand the filesystem to your computer as a USB drive *and* write to it from firmware at the same time. With this set, the `CIRCUITPY` drive stops appearing on your computer, so copy files over before you enable it.

For small values — a high score, a setting — use NVM instead and skip all of this:

```python
from badge_nvm import nvm_save, nvm_open

nvm_save("greeter_count", "12")
try:
    value = nvm_open("greeter_count")
except ValueError:
    value = None            # nothing saved yet
```

NVM is only a few kilobytes and shared with every other app, so prefix your keys with your app name and store small things only.

## Talking to the server

If your app needs WiFi, the short version:

```python
from badge.wifi import WIFI

wifi = WIFI()
if wifi.connect_wifi():
    rsp = wifi.requests(method='GET', url=wifi.host + 'badge/schedule',
                        headers={'Accept': 'application/json'})
    if rsp.status_code == 200:
        data = rsp.json()
    rsp.close()             # always close, every time
```

Three things matter a lot here:

- **Close every response.** The badge has only 8 network connections available in total, device-wide. Leak them and networking stays broken until reset — which looks exactly like a server outage.
- **Create one connection pool and reuse it.** Making a new one each time leaks resources.
- **Treat failures as normal.** Conference WiFi is conference WiFi. Show the error on the LCD, leave the e-ink alone, and let the user press a button to retry rather than crashing.

Endpoint details are in [Server API](Server-API); the exact socket-hygiene rules are in [APP_DEVELOPMENT.md](https://github.com/Cisco-Offensive-Summit/badge-2026/blob/main/docs/APP_DEVELOPMENT.md#6-networking).

## Debugging

Plug in USB and open the serial console to see your `print()` output:

```bash
screen /dev/tty.usbmodem* 115200      # macOS
screen /dev/ttyACM0 115200            # Linux
```

Or use the badge's logger, which prefixes things nicely:

```python
from badge.log import log
log("greeter", "started")     # -> [*] [greeter][started]
```

And keep that `try/except epd_print_exception(e)` wrapper around your main function. When an app crashes without it, the badge just sits there blank — with it, the traceback is printed on the e-ink screen and *stays there* even after the badge loses power.

### Hiding an app while you work

Rename its folder to start with an underscore and the launcher skips it:

```
src/apps/greeter  →  src/apps/_greeter
```

Handy for parking a half-finished app without deleting it. Reboot after renaming.

## Learn from the bundled apps

The best documentation is the working code already on your badge:

| Look at | To learn |
|---|---|
| [`apps/blink`](https://github.com/Cisco-Offensive-Summit/badge-2026/tree/main/src/apps/blink) | Button events, LED patterns, drawing labelled buttons on e-ink |
| [`apps/simon`](https://github.com/Cisco-Offensive-Summit/badge-2026/tree/main/src/apps/simon) | A complete game loop with score submission |
| [`apps/hello`](https://github.com/Cisco-Offensive-Summit/badge-2026/tree/main/src/apps/hello) | WiFi, custom fonts, low-power sleep, graceful error handling |
| [`apps/appStore`](https://github.com/Cisco-Offensive-Summit/badge-2026/tree/main/src/apps/appStore) | Multi-page menus and downloading files |

## Before you ship

- [ ] `metadata.json` has a real name, your handle, and a useful description
- [ ] `icon.bmp` is exactly 128×76
- [ ] LEDs are turned off on exit
- [ ] App exits with `microcontroller.reset()`
- [ ] Crashes are wrapped with `epd_print_exception`
- [ ] `boot.json` present *only* if you actually write files
- [ ] Comments explain the tricky hardware bits, and nothing else — every byte lives on the badge's filesystem

## Where to next

- **[APP_DEVELOPMENT.md](https://github.com/Cisco-Offensive-Summit/badge-2026/blob/main/docs/APP_DEVELOPMENT.md)** — the full technical reference, including a pitfalls section worth reading before you debug anything
- **[BADGE_MODULES.md](https://github.com/Cisco-Offensive-Summit/badge-2026/blob/main/docs/BADGE_MODULES.md)** — every function in `screens`, `buttons`, `events`, `neopixels`, `wifi`
- **[Apps](Apps)** — what's already on the badge
- **[Hardware Troubleshooting](Hardware-Troubleshooting)** — when the problem isn't your code
