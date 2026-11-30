<p align="center">
  <img src="src/assets/tray-tooltip.svg" alt="The tray icon and its tooltip while Steam processes the shaders of Grand Theft Auto IV" width="600">
</p>

# steam-shader-tray

A tray icon for Linux that shows whether Steam still has Vulkan shaders to
process, so you can tell before pressing Play whether Steam will make you wait
on its "Processing Vulkan shaders" dialog.

Steam processes a game's shaders in the background after the game installs or
gets new shader data. Pressing Play before that is done stops the background
pass and runs the rest in the dialog. Steam also stops its background pass
when another game starts and holds its passes until that game exits. The tray
runs those passes itself while the game runs, at idle priority, as described
under [Processing during games](#processing-during-games).

| Icon | Shown when | Tooltip |
| --- | --- | --- |
| <img src="src/icons/steam-shader-tray-busy.svg" width="22" alt="Hourglass"> | Steam or the tray is processing shaders | Each game, with Steam's progress figures for a pass Steam runs |
| <img src="src/icons/steam-shader-tray-paused.svg" width="22" alt="Pause"> | A game has shaders left but nothing processes them, or a game on the pause list runs | Each game with the last progress figures |

When no game has shaders left, the icon goes away, and a notification with
<img src="src/icons/steam-shader-tray-idle.svg" width="16" alt="Check mark"> a
check mark names the games whose processing finished while it showed. Clicking
the notification opens Steam's library.

## Requirements

- Steam installed natively, in `~/.local/share/Steam`. The Flatpak is not
  supported.
- Python 3 with PyGObject, and GdkPixbuf that loads SVG. On Arch Linux these
  are the packages `python-gobject` and `gdk-pixbuf2`.
- A tray that shows StatusNotifierItem icons, such as KDE Plasma's.

Tested on KDE Plasma 6.8 on CachyOS.

## Install

The script installs the tray for your user, adds it to the programs that start
at login and starts it.

The version of 2026-11-25 also added `bShaderAlwaysProcessWhenRunningGame 1`
to Steam's `steam_dev.cfg`. With it, Steam's desktop window showed "Something
went wrong while displaying this content" each time a non-Steam game started.
The install and uninstall scripts now take the line out and say so; restart
Steam after that.

```bash
git clone https://github.com/zululima/steam-shader-tray.git && \
  steam-shader-tray/src/install.sh
```

## Processing during games

When a game starts, Steam stops the background pass it is running and starts
no other until the game exits. While a game runs, the tray runs the pass of the
game whose shader work is the newest, once Steam has merged what its stopped
pass wrote:

- It runs `fossilize_replay` with the command line and shader cache settings
  Steam last used for that game, without Steam's progress and control
  channels, so the work lands in the same caches. Steam runs its passes in its
  runtime container, whose library and driver paths do not exist outside it,
  so the rest of the environment is the tray's own. For a game Steam has not
  processed since the tray started recording, it takes the latest pass of
  another game, with that game's shader folder swapped in.
- The pass runs at idle priority (`chrt --idle`), so it takes only processor
  time the game leaves free. It still shares the processor's cores and caches
  with the game, which can cost frames in a game that needs every one; the
  [pause list](#pause-list) is for those.
- The tray stops its pass within a second of the game exiting, of Steam
  starting a pass of its own, or of Play being pressed on the game it
  processes. Steam then runs its own pass, which reads the shader cache the
  tray's pass wrote to. Until that pass completes, Steam counts the game
  unfinished, and so does the tray.

The commands are kept in `~/.local/state/steam-shader-tray/state.json`, so the
tray can process a game during the first game after a restart too.

## Pause list

`~/.config/steam-shader-tray/pause-during` lists the Steam app IDs of the games
during which shader processing pauses, one per line, such as a game where every
frame counts. The installer creates it empty. A game's app ID is the number in
the address of its Steam store page.

While a listed game runs, the tray stops the shader processes, and it continues
them when the game exits or the tray quits. It starts no pass of its own while
a listed game runs. The tray reads the list every 5 seconds, so a change
applies without a restart.

## Uninstall

```bash
~/steam-shader-tray/src/uninstall.sh
```

## How it works

Every 5 seconds the tray looks for `fossilize_replay`, the program Steam
processes shaders with, and for `reaper SteamLaunch AppId=<app ID>`, the
program Steam starts each game with. It also reads the new lines of Steam's
`logs/shader_log.txt`:

- New shader data for a game, or a pass that starts, marks the game
  unfinished.
- A pass that completes marks the game done.
- A pass Steam stops ends without a completion, so the game stays unfinished.
- "Starting processing job for app" and "Destroyed compile job" bracket the
  time in which Steam works on a game's shader files.

While a pass of its own runs, the tray checks every second.

What it has read is kept in `~/.local/state/steam-shader-tray/state.json`,
since Steam starts a new log once the old one reaches 4 MB. On its first start
the tray knows only what Steam's current and previous logs hold.

The tray depends on the program names and the log lines above, which a Steam
update can change.

## License

The code is licensed under the GNU Affero General Public License, version 3
or later, in [LICENSE](LICENSE). The README, the icons and the picture are
licensed under CC BY-SA 4.0, in [src/LICENSE-PROSE](src/LICENSE-PROSE).
