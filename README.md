# FLICK

Notice!! first install takes longer

A lightweight game clipper for Windows. FLICK keeps recent gameplay in memory and saves it when you press a key, say your voice line or get a kill.

**Status:** early test version. It compiles, but the latest recorder and features have not been fully tested on Windows.

## Features
- Replay buffer with a clip hotkey (F9 by default) and a choice of clip lengths
- 480p to 4K at 30, 60 or 120 FPS, limited by your screen resolution and hardware
- Hardware H.264 encoding, with a processor fallback
- Separate volume for game, Discord, music and microphone, plus a mic threshold
- Automatic kill clips for Counter-Strike 2, Dota 2 and League of Legends
- Custom kill-icon markers for other games
- Add any game by selecting its .exe
- Voice command with your own phrase
- Movable in-game overlay with a quick menu
- Clip library with thumbnails and labels such as 2K, 3K and ACE
- Classic, Abyssal, Ember and custom themes
- Remappable hotkeys

## How it works
The interface is written in Python (Tkinter). A small C++ recorder (flickrec) captures the screen and audio on one shared clock.

## Requirements
- Windows 10 (version 2004 or later) or Windows 11
- An internet connection during setup (it installs Python, FFmpeg and other dependencies)
- A Windows English speech pack for the voice command

## Install
Run FLICKSetup.exe and follow the steps. It replaces any previous version and keeps your settings and clips.

The installer is unsigned, so Windows may show a "Windows protected your PC" warning.

## Hotkeys
| Key | Action |
| --- | --- |
| F9 | Save a clip |
| F7 | Open the quick menu |
| F8 | Show or hide the overlay |
| F10 | Turn recording on or off |
| F6 | Screenshot for marking a kill icon |
| Ctrl+Shift+Q | Quit |

## Game setup
- **CS2:** restart the game after installing FLICK.
- **Dota 2:** add `-gamestateintegration` to the launch options.
- **Other games:** mark the kill icon from the Games tab.

## Known limitations
- The mouse cursor is not recorded
- Records the main screen only
- The overlay needs borderless windowed mode
- With speakers, your microphone can pick up music even when the music volume is 0
- Kill-icon detection may miss animated icons or busy backgrounds
- Check your game's anti-cheat and tournament rules before using it

Advice and bug reports are welcome. Please include `recorder.log` from `%LOCALAPPDATA%\FLICK`.
