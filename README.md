# FM27 Editor

A free in-game player editor for Football Manager 27 on PC (Xbox app version).

Open a player's profile, click the quill-and-inkpot button next to FM's Search button (or press F7), type new values, and click Apply. Changes show in the game straight away, and are kept when you save.

You can edit:

- Current and Potential Ability
- all visible attributes, including goalkeeping
- hidden attributes and personality
- left and right foot
- position ratings

## Before you start

- **Back up your save.** Edits change it for good once you save the game.
- This is an unofficial fan project. It isn't made, approved, or supported by Sports Interactive or SEGA. SEGA's licence agreement restricts modifying the game, so read it and use the editor at your own risk.
- It works on the Xbox app version only, for now. It was tested on game version 0.9.2701.0.

## Install

1. Close Football Manager 27.
2. Download the zip from Releases and extract all of it to a folder.
3. Run `Install.cmd`. It finds the game, downloads [BepInEx](https://github.com/BepInEx/BepInEx) (the mod loader the editor needs) from its own site if you don't have it, and copies the editor in. Windows may warn you because the script isn't signed. You can open `install.ps1` in Notepad to see what it does.
4. Start the game from the Xbox app. Stay online for the first launch: BepInEx sets itself up, which can take several minutes.

BepInEx opens a black console window beside the game. Leave it open, because closing it closes the game.

To update, close the game and run the new version's `Install.cmd`.

### Install by hand

1. Download [BepInEx 6.0.0-be.794, Unity IL2CPP, Windows x64](https://builds.bepinex.dev/projects/bepinex_be/794/BepInEx-Unity.IL2CPP-win-x64-6.0.0-be.794%2B54792c7.zip).
2. Extract it into the game's `Content` folder, usually `C:\XboxGames\Football Manager 27\Content`, so that `winhttp.dll` sits next to `fm.exe`.
3. Put `FM27Editor.dll` in `Content\BepInEx\plugins\FM27Editor` (create the folders if they aren't there).

## If it says "Read-only"

- **Online game:** the editor shows a player's values but never changes them in an online game.
- **Check failed:** before allowing edits, the editor compares what it reads with what the game shows for your squad. If they don't match, which is most likely after a game update, editing stays off until there's a new version.

## Reporting a problem

Open an issue here, say what you did and what happened, and attach `Content\BepInEx\LogOutput.log`.

## Uninstall

Delete `Content\BepInEx\plugins\FM27Editor`. To turn off BepInEx as well, delete `winhttp.dll` from `Content`. Edits you've already saved stay in your save.

## Licence

Free for personal use. You can't change it or share copies, so please link to this page instead. See `LICENCE.txt`.
