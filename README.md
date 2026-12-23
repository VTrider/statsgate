# Statsgate

Super work in progress, only use this if you know what you're doing!

Currently supports freestanding mode where you can collect stats as a player without any map implementation.
In the future it will support hosted mode where a lua or dll mission can implement stats directly.

## How to record stats

Things you need:
- [Extra Utilities 2](https://steamcommunity.com/sharedfiles/filedetails/?id=3515140097) (the workshop item just needs to be installed)
- BZCC Version >= 2.0.208 (latest devtest)
- Stat recorder app (currently just the development version linked below)

[Download the nightly build here](https://nightly.link/VTrider/statsgate/workflows/build/main/statsgate-nightly.zip)

Simply run statslauncher.exe with BZCC open and it will start the stat client. Use the `stats` command
in the console for a list of commands. Games will be automatically recorded until you close BZCC. 
The stat sessions will be saved to the `statsgate` folder in mydocs. 

Set `record_replay_data = true` in `statsgate.toml` to also record every player's orientation and controls,
and the position and velocity of every shot. The files get noticeably larger, so it is off by default.

## Website

For the latest data go to https://vtstats.bz

The name is a VSR joke from when players stopped playing out of fear of their winrate
decreasing after F9bomber started publishing stats.

## Development

Currently working on replays, see the replays branch.

To build it yourself you need:
- Latest MSVC build tools
- vcpkg
- CMake
- Ninja

Only tested on Windows 11
