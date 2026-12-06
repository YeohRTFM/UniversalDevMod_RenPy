# Universal Dev Mod for Ren'Py

A universal mod you can drop into any Ren'Py game. It does two things:

1. It enables developer mode and shows, **directly in the menu choices**, the effect of each option on the game's variables.
2. It **blocks external openings**: web pages that open on their own (Patreon on exit, etc.) and outgoing network connections (metrics, updates).

### Display in choices

- 🟢 **green**: the variable increases (or becomes `True`)
- 🔴 **red**: the variable decreases (or becomes `False`)
- 🟡 **yellow**: a text change or a non-numeric type change

Example of what a menu looks like:

```
Help the merchant   ( trust: +2 | money: -50 )
Steal from him      ( trust: -3 | suspicion: +1 )
```

## Installation

1. Copy `00_universal_dev_mod.rpy` into the game's `game/` folder.
2. Launch the game: a round dot appears at the bottom left of the screen.
3. To remove the mod, simply delete the file (and its associated `.rpyc`).

## Usage

A small, discreet **round dot** appears at the **bottom left** of the screen (semi-transparent when idle, fully visible on hover):

- 🟢 green dot: choice annotations enabled
- ⚪ gray dot: annotations disabled

Click it to open the **settings window**:

| Option | Purpose |
|--------|---------|
| **Choice annotations** | Turns the green/red display in menus on or off. |
| **External access** | Blocks or releases web pages and network connections. The number in parentheses is the number of attempts blocked since launch. |
| **Dot position** | Top left, top right, bottom left or bottom right, to avoid the game's HUD. The window always opens on the same side as the dot. |
| **Close** | Closes the window (clicking the dot does the same). |

Settings are stored in `persistent` (annotations, blocking and position). The window is always closed when the game starts. Blocking is **enabled by default**.

## Keyboard shortcuts

The mod adds **no custom shortcuts**: everything goes through the on-screen dot. However, it enables Ren'Py's developer mode (`config.developer`), which unlocks the following native shortcuts:

| Shortcut | Action |
|----------|--------|
| `Shift + D` | Developer menu (labels, variables, performance...) |
| `Shift + O` | Console (lets you read and modify variables live) |
| `Shift + R` | Reload the script without leaving the game |
| `Shift + E` | Open the current script in the editor |
| `Shift + I` | Style inspector |

Example in the console (`Shift + O`): `trust = 10` or `renpy.jump("chapter2")`.

### Adding a shortcut for the toggle (optional)

In the `dev_mod_toggle_button` screen of the file, add this line (right after `zorder 1000`) to open or close the settings window with `Alt + D`:

```renpy
key "alt_K_d" action Function(ucd_toggle_panel)
```

## Settings

At the top of the file, in the `SETTINGS` section:

| Variable | Purpose |
|----------|---------|
| `_UCD_FORCE_DEVELOPER` | `True` forces `config.developer` and `config.console`. Set to `False` for a public release. |
| `_UCD_INVERTED` | List of variables where **going up is bad** (e.g. `stress`, `corruption`): their increases are displayed in red. |
| `_UCD_UP` / `_UCD_DOWN` / `_UCD_NEUTRAL` | Colors (hexadecimal) for increases, decreases and neutral changes. |
| `_UCD_MAX_DEPTH` | Maximum depth for following `call` / `jump` (8 by default). |
| `_UCD_BLOCK_NETWORK` | `True` also cuts outgoing connections. `False` only blocks web pages. |
| `_UCD_ALLOWED_HOSTS` | Hosts allowed despite the blocking, e.g. `("api.my-game.com",)` for a game that needs a server. |
| `_UCD_DOT_SIZE` | Diameter of the dot in pixels (26 by default). |
| `_UCD_DOT_IDLE_ALPHA` | Opacity of the dot when idle, from 0 to 255 (110 by default). Lower the value to make it more discreet. |
| `_UCD_MARGIN` | Margin between the dot and the screen edge. |

## External access blocking

When blocking is enabled, the mod neutralizes:

- `webbrowser.open`, `open_new`, `open_new_tab` and `webbrowser.get()`;
- the `OpenURL` screen action;
- system commands containing a URL (`subprocess`, `os.system`, `os.startfile`);
- outgoing network connections (`connect`, `connect_ex`, `sendto`) and DNS resolution, except to `localhost` / `127.x`;
- each attempt is written to `log.txt` (`UCD blocked ...`), and a notification is shown for web pages.

The game sees a refused connection or a missing browser, which most games handle without crashing.

### What this blocking does not guarantee

This is a **Python-level block, running in the same process as the game**. It stops common practices, but not code that deliberately bypasses Python (`ctypes`, native libraries, etc.). **It is not a sandbox.** For real isolation:

- **Windows**: a blocking outbound rule in Windows Firewall for the game's executable.
- **Linux**: run the game with `firejail --net=none` or `unshare -n`.
- **macOS**: an application firewall such as LuLu or Little Snitch.

## How it works (annotations)

1. A Ren'Py callback (`config.statement_callbacks`) fires before each `menu`.
2. For each choice whose condition is true, the mod **simulates** the block: assignments (`$ x += 1`, `x = 5`, `x *= 2`...), `if`, `call`, `jump`, `return`.
3. It compares the values before/after and appends the colored result to the choice's label.
4. Disabling the mod cleanly removes the annotations.

## Known limitations

- Only `bool`, `int`, `float` and text variables are tracked (not lists, dictionaries or objects).
- Changes located **after** the end of the choice block are not analyzed.
- Expressions containing `renpy`, `random` or `input` are ignored, so as not to distort the game's randomness.
- Multiple assignments (`a, b = 1, 2`) are ignored.
- The dot does not appear in the main menu (like all Ren'Py overlay screens), only in-game.
- Games that completely replace the `choice` screen may display the annotations differently.
- A game that **needs** the network (multiplayer, updates, account server) will stop working while blocking is enabled: switch the button to **FREE** or add the host to `_UCD_ALLOWED_HOSTS`.

## Troubleshooting

The mod's internal errors do not crash the game: they are written to `log.txt` (prefix `UCD error`). If you report a problem, include that line.

## Public release of the game

Before distributing your own game, set `_UCD_FORCE_DEVELOPER = False` or remove the file, otherwise players will have access to the console and the developer menu.
