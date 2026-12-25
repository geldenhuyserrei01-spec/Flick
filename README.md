# FLICK

A lightweight game clipper for Windows. FLICK keeps recent gameplay in memory and saves it when you press a key or get a kill.

> **Status: early test version.** The new recorder has not been fully tested on Windows yet.

## Features

- Replay buffer with a clip hotkey (F9 by default)
- Up to 1080p at 60 FPS, using NVIDIA, AMD or Intel hardware encoding, with a processor fallback
- Separate volume for game, Discord, music and microphone
- Automatic kill clips for Counter-Strike 2, Dota 2 and League of Legends
- Custom kill-icon markers for other games
- In-game overlay, clip library, voice command and themes

## How it works

The interface is written in Python (Tkinter). A small C++ recorder (`flickrec`) captures the screen and audio on one shared clock.

## Requirements

- Windows 10 (2004 or later) or Windows 11
- An internet connection during setup (it installs Python, FFmpeg and other dependencies)

## Install

Run `FLICKSetup.exe` and follow the steps.

## Hotkeys

| Key | Action |
|---|---|
| F9 | Save a clip |
| F8 | Show or hide the overlay |
| F10 | Turn recording on or off |
| F6 | Screenshot for marking a kill icon |
| Ctrl+Shift+Q | Quit |

## Known limitations

- The mouse cursor is not recorded
- With speakers, your microphone can pick up music even when its volume is 0

- Any advice to improve is welcome
