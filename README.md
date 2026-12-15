# Ascension Mudlet UI

A minimal Mudlet `.mpackage` powered by the server's GMCP protocol.

## What It Includes
- **Top Row Above Main Output:** Live text panels pinned above the main window, toggled with the `hud` (`hud on` / `hud off`) command or the `[Hide]` / `[HUD]` button:
  - **Look** (top-left): Live `look` command output (map + legend) via `Room.Look`.
  - **Party** (upper-right): Live `party` command output via `Char.Party`.
  - **Target** (lower-right, under Party): Live target table (name, level, type, HP%, combo points, auras, location, and who it's fighting) via `Char.Target`.
- **Right Panel (beside Main Output):**
  - **Auras:** Live player buffs and debuffs rendered as ANSI progress bars that tick down with remaining duration via `Char.Auras`.
- **Pinned Prompt Bar:** The server's pure ANSI text prompt pinned directly above Mudlet's input field via `Char.Prompt`, keeping the main output window free of repeated prompt lines without using any graphical HP/mana bar rendering.

## Installing in Mudlet
### Automatic (Default)
In Mudlet, make sure **Settings → Special Options → Enable GMCP** is checked (enabled by default), then connect to your Ascension server. The server automatically advertises the GitHub raw `.mpackage` URL via `Client.GUI` so Mudlet downloads and installs the HUD on its own.

To override the advertised URL (or pass `""` to disable auto-install):

```bash
go run ./server -mudlet-gui-url https://example.com/ascension-ui.mpackage
```

### Manual / Local Development
To install locally, open **Toolbox → Package Manager → Install** in Mudlet and select `mudlet/ascension-ui.mpackage`.

Once installed, you can reload local rebuilds directly from Mudlet without using the Package Manager UI:

```text
hud reload /path/to/mudlet/ascension-ui.mpackage
```

The path is remembered per Mudlet profile, so subsequent reloads are just `hud reload`.

## Rebuilding the Package
After editing files in `mudlet/src/`, run:

```bash
./mudlet/build.sh
```
