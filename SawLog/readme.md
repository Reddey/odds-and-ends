# SawLog
## General Info
Simple BepInEx plugin that logs the multiplayer chat, saving each chat from each game session to a new file created in /root/BepInEx/ChatLogs. It will log Lobby changes (Joining or Leaving), Who leaves and joins the lobby, system messages and normal messages (ofcourse) while stripping rich text tags. Each message will have a timestamp attached. Every time the game is restarted, a new log file is created. **THE FILES DO NOT GET AUTOMATICALLY DELETED! YOU WILL HAVE TO MANUALLY CLEAN UP LOG FILES (Though they do not reach a large size thankfully, you should still do it semi-regularly!)**

## [Download](https://github.com/Reddey/odds-and-ends/raw/refs/heads/main/SawLog/SawLog.dll)

## Data For Nerds
- Author: Reddey
- Current Version: 1.0
- Dependencies: BepInEx, [Pan4ur's Gunsaw Multiplayer Mod (Verified working 0.5.4)](https://github.com/Pan4ur/Gunsaw-Multiplayer-Mod)
- Multiplayer Compatibility: Yes, won't work without it.
- Client-sided

## Installation
1. Download "SawLog.dll"
2. Place it in Gunsaw/BepInEx/plugins/
3. Play.
4. Read log files at Gunsaw/BepInEx/ChatLogs/

## Changelog
v1.0
- Release
- Will log the multiplayer chat to individual files tracking lobby changes, players joining or leaving, system messages and player messages.

## Known issues
- None
