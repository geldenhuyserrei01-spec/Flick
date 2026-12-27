# FLICK

**Notice:** the first install takes longer, as it downloads what FLICK needs and builds the app.

A lightweight game clipper for Windows. FLICK keeps recent gameplay in memory and saves it when you press a key, say your voice line or get a kill.

**Status:** early test version. Not all features have been fully tested on Windows.

## Features
- Replay buffer with a clip hotkey and a choice of clip lengths
- 480p to 4K at 30, 60 or 120 FPS, limited by your screen and hardware
- Hardware H.264 encoding, with a processor fallback
- Separate volume for game, Discord, music and microphone, plus a mic threshold
- Automatic kill clips for Counter-Strike 2, Dota 2 and League of Legends
- Custom kill and weapon markers for other games, set up per game
- Auto clipping can be turned off
- Voice command with your own phrase
- Always-on, movable overlay badge
- Quick menu for recording and sound controls, synced with the app
- Clip library with thumbnails and labels such as 2K, 3K and ACE
- Clip preview in the Edit tab (no sound; editing tools in development)
- Choose where clips are saved
- Classic, Abyssal, Ember and custom themes, with selectable effects
- Remappable hotkeys
- Built-in updates with an update window

## How it works
The interface is written in Python (Tkinter). A small C++ recorder (flickrec) captures the screen and audio on one shared clock.

## Requirements
- Windows 10 (version 2004 or later) or Windows 11
- An internet connection for setup and updates
- A Windows English speech pack for the voice command

## Install
Run `FLICKSetup.exe` and follow the steps. It replaces any previous version and keeps your settings and clips.

The installer is unsigned, so Windows may show a "Windows protected your PC" warning.

## Updates
FLICK checks for a new version when you launch it. If there is one, choose **Update now** or **Later**. Updating takes a few minutes and FLICK reopens by itself.

## Hotkeys
| Key | Action |
| --- | --- |
| F9 | Save a clip |
| F7 | Open or close the quick menu |
| F10 | Turn recording on or off |
| F6 | Screenshot for marking a kill or weapon icon |
| Ctrl+Shift+Q | Quit |

## Game setup
- **CS2:** restart the game after installing FLICK.
- **Dota 2:** add `-gamestateintegration` to the launch options.
- **Other games:** add the game in the Games tab, then mark its kill icon. Turn on **Extra** to mark weapons.

## Known limitations
- The mouse cursor is not recorded
- Only the main screen is recorded
- The overlay and quick menu work best in borderless windowed mode
- With speakers, your mic can pick up music even when music volume is 0
- Kill-icon detection may miss animated icons or busy backgrounds
- Check your game's anti-cheat and tournament rules before using FLICK

## Feedback
Advice and bug reports are welcome. Please include `recorder.log` from `%LOCALAPPDATA%\FLICK`.
