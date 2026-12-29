# Animal Crossing: New Leaf Vita

This is a native port of Animal Crossing: New Leaf for the PS Vita. It runs in 960x544 at 30 FPS with 4x MSAA and uses the language of your console (English, French, German, Italian or Spanish).

## Installation

You need the European version of the game (not Welcome amiibo), a 3DS with [GodMode9](https://github.com/d0k3/GodMode9/releases) and Python 3 on your PC.

1. Install [kubridge](https://github.com/bythos14/kubridge/releases) 0.3 or newer. Copy `kubridge.skprx` to `ur0:tai/`, add `ur0:tai/kubridge.skprx` below `*KERNEL` in `ur0:tai/config.txt` and restart the Vita.
2. Dump the game and the two system files listed below with GodMode9. They end up in `gm9/out` on the SD card of the 3DS.
3. Unzip `acnl-prepare.zip`, put the three files next to `prepare.py` and run it with their names:

       python prepare.py game.cxi mii.app words.app

4. Copy the `acnl` folder it creates into `ux0:data/`.
5. Install `acnl.vpk` with VitaShell.

### Files to dump

| File | Where to find it in GodMode9 |
| --- | --- |
| Game | HOME, Title manager, `[A:] SD CARD`, New Leaf (`0004000000086400`), Manage Title, Dump CXI/NDS file |
| Mii data | `1:/title/0004009b/00010202/content`, A on the `.app` file, NCCH image options, Decrypt file |
| Word filter | `1:/title/000400db/00010302/content`, same as above |

## Controls

| Vita | Action |
| --- | --- |
| Circle, Cross, Triangle, Square | A, B, X, Y |
| L | Swap the two screens |
| R | Show or hide the small screen |
| Start | Save |
| Right stick | Camera |
| Select + L or R | L or R of the 3DS |
| Select + D-pad up or down | More or less MSAA (off, 2x, 4x) |
| L + R + Start + Select | Quit |

Online and local multiplayer don't work.

## License

This port is closed source. The game data is not included and belongs to Nintendo.
