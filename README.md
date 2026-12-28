# FLICK

FLICK is a **free Windows cliping softweaR** SETUP VIDEO:(https://www.youtube.com/watch?v=jaeoI87cCz4)

**Status:** Early test version. Not all features have been fully tested on Windows.

**Notice:** The first installation takes longer because it downloads the required tools and builds the app. 

**Notice:** For orc games you have to enter your ingame name in the games tab that it can properly work

## Features

- Replay buffer with a clip hotkey and adjustable clip lengths
- Recording options from 480p to 4K at 30, 60 or 120 FPS, depending on your screen and hardware
- Hardware H.264 encoding with a processor fallback
- Separate volume controls for game audio, Discord, music and microphone, plus a microphone threshold
- Automatic kill clips for Counter-Strike 2, Dota 2 and League of Legends
- Per-game kill and weapon markers for other games
- Option to turn automatic clipping off
- Voice command using your own phrase
- Always-on, movable overlay badge
- Quick menu for recording and sound controls, synced with the main app
- Clip library with thumbnails and labels such as 2K, 3K and ACE
- Custom themes, overlay shapes, colours, size and opacity
- Remappable hotkeys and built-in updates

## Edit tab

The Edit tab is a lightweight, single-clip editor. It includes:

- Clip preview, seeking and trim in/out controls
- Visual effect presets, including Black & White, Vintage, Warm, Cool, Vivid, Cinematic, Vignette, Soft Focus and Sharpen
- Brightness, contrast and saturation adjustments
- Playback speed, aspect-ratio cropping and export-size options
- Audio volume, mute, fade-in and fade-out controls
- MP4 export with Faster, Balanced and Compact encoding options, progress feedback and cancellation

## How it works

The interface is written in Python using Tkinter. The small C++ recorder (`flickrec`) captures screen and audio using a shared clock.

## Requirements

- Windows 10 version 2004 or later, or Windows 11
- Internet access for installation and updates
- A Windows English speech pack for voice commands

## Install

Download the latest installer from the [GitHub Releases](https://github.com/geldenhuyserrei01-spec/Flick/releases/latest) page and run it. It replaces the previous version while keeping your settings and clips.

The installer is unsigned, so Windows may display a **“Windows protected your PC”** warning.

## Updates

FLICK checks for updates when it launches. If an update is available, choose **Update now** or **Later**. Updating may take a few minutes, and FLICK reopens automatically.

## Known limitations

- The mouse cursor is not recorded.
- Only the main screen is recorded. FOR NOW 
- The overlay and quick menu work best in borderless windowed mode.
- Kill-icon detection may miss animated icons or busy backgrounds.
- Check your game's anti-cheat and tournament rules before using FLICK. MOST ARE TESTED R6, CS2, DELTA FORCE, ECT

## Feedback

Advice and bug reports are welcome. Please include `recorder.log` from `%LOCALAPPDATA%\FLICK`.
