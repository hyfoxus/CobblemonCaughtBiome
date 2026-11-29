# Cobblemon Caught Biome

A Fabric mod for Cobblemon that records the biome where each Pokémon was caught and adds Soul Link runs, played solo or with a partner.

## Requirements

| Dependency | Version |
| --- | --- |
| Minecraft | 1.21.1 |
| Cobblemon | 1.8.4 or newer |
| Fabric Loader | 0.18.1 or newer |
| Fabric API | any |

Version 1.2.0 targets COBBLEVERSE 1.8.1. For Cobblemon 1.7.3, use version 1.1.0.

Put the jar in the `mods` folder. In multiplayer, install it on the server and on each client.

## Caught biome

The summary screen's Info panel shows the biome where the Pokémon was caught. Pokémon without a recorded biome show "Unknown". A Pokémon caught during a run also shows the run's name.

## Soul Link runs

A run allows one catch per biome for each player. In a shared run, the two catches from the same biome form a linked pair, and you are told when your partner's half of a pair faints.

- Shiny Pokémon can always be caught and are not tracked.
- Pausing a run lifts the limit, and catches made while paused do not count.
- Free play turns the limit off until you switch back to a run.
- You can keep several runs and switch between them.

Press `J` to open the menu, which has Runs, Biomes and Logs tabs. The key can be changed in Controls.

### Commands

| Command | Effect |
| --- | --- |
| `/soullink` | List the commands |
| `/soullink menu` | Open the menu |
| `/soullink solo` | Start a solo run |
| `/soullink invite <player>` | Invite a player to a shared run. The invitation expires after 60 seconds |
| `/soullink accept` / `decline` | Answer an invitation |
| `/soullink switch <run-id>` | Switch to another run |
| `/soullink free` | Switch to free play |
| `/soullink stop` / `resume` | Pause or resume the selected run |
| `/soullink status` | Show the selected run and its pairs |
| `/soullink biomes [all\|available\|waiting\|linked] [page]` | Open the biome journal |
| `/soullink logs` | Open the run's log |
| `/soullink online` | Open the Runs tab |
| `/soullink end [run-id]` | End a run after confirmation. Your Pokémon are kept |

## Building

Building needs JDK 21.

```sh
./gradlew build
```

The jar is written to `build/libs`.

For local testing, `./gradlew runClient` and `./gradlew runSecondClient` start two clients.

Keep `fabric-language-kotlin` at 1.13.6 in `build.gradle`. With 1.14.2, Loom 1.11.8 fails to remap it.

## Changelog

### 1.2.0

- Updated to Cobblemon 1.8.4. Cobblemon 1.7.3 is no longer supported.
- Added this README.

### 1.1.0

- Added solo runs, switching between runs and free play.
- Added the run's name to the summary screen.
