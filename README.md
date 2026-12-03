# Hoshiyama Mod Menu

An **offline-only** in-game mod menu for Splatoon (Wii U, US v288) on Cemu, made as a Cemu graphic pack.

> [!WARNING]
> **Offline only. Always disable this pack before connecting online (e.g. Pretendo Network).**
> Using god mode or noclip online ruins the game for other players.

## Requirements

- Cemu
- Your own legally obtained copy of Splatoon (US, `0005000010176900`) with update v288
  - The pack will not load on other regions or versions
- This repository does not contain any game files

## Features

- **Fly**: fly around freely. Speed: 1 / 2 / 3 / 5 / 8
  - **Hover (default)**: you can shoot while flying
  - **Freeze**: stops the player's physics while flying (you can't shoot)
  - While flying you are **invincible** and can **pass through walls and the enemy base barrier** (only you)
- **Scene Warp**: Plaza / Lobby / Shooting Range / Octo Valley / Battle Dojo
- **Bot Battle**: 4v4 offline battles against bots on any map. 16 battle maps + Shooting Range + Tutorial
- **Bring Enemy Bots Here**: lines up the enemy team's bots in front of you
- **Bots Stand Up**: makes the summoned bots stand in humanoid form
- **Bot Weapon: Random**: gives the bots random weapons
- Bot names are picked at random from a set of 8 preset names

Note: the bots don't move (they have no AI). Turning them into moving targets is planned for the future.

## Install

1. Copy the whole `HoshiyamaModMenu` folder into Cemu's `graphicPacks` folder
   - Portable version: `<Cemu folder>\graphicPacks`
   - Installed version: `%APPDATA%\Cemu\graphicPacks`
2. In Cemu, go to Options > Graphic packs > Splatoon > Mods and enable "Hoshiyama Mod Menu"
3. Launch the game

To uninstall, just disable the pack. It does not modify the game or Cemu's own files.

**Do not enable this together with other mod menus that patch the same locations, such as OneShotted.**

## Controls

| Input | Action |
|---|---|
| Click Left Stick | Open / close the menu |
| D-pad Up / Down | Move the cursor |
| D-pad Left / Right | Change a value (Fly Speed, Bot Battle map) |
| L | Select |
| Tilt Right Stick up | Fly ON (works without opening the menu) |
| Press A + B together | Fly OFF |

## How it works

Using Cemu's graphic pack patching, a few instructions in the game's executable are replaced with `bl` / `b` jumps to my own functions.
Every patched location and its purpose is listed at the end of `patch_hoshiyama.asm`.

I wrote up the reverse-engineering process in a Qiita article (in Japanese):
https://qiita.com/jaki/items/a6bbaf6616f0949fe832

## Credits

- [OneShotted Safe](https://gamebanana.com/mods/727374) by Folp (MIT License)
  - The addresses for player position, input, rendering and scene switching started from this mod's research (the code itself is newly written)
- [GhidraRPXLoader](https://github.com/Maschell/GhidraRPXLoader) by Maschell (used for analysis)
- Claude / Claude Code were used to write the assembly and help with the analysis

## Disclaimer

- This is an unofficial fan project. It is not affiliated with Nintendo or any other company. Splatoon is a trademark of Nintendo.
- The author is not responsible for any bans from online services, data loss, or other damage caused by using this pack. Use it at your own risk.

## License

The code in this repository (`rules.txt`, `patch_hoshiyama.asm`) is released under the MIT License. See [LICENSE](LICENSE).
It does not apply to any Nintendo content.
