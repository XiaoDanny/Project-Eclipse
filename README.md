# Project Eclipse

**Eliminates input lag in Halo: Reach online Campaign co-op.**

Project Eclipse is a mod for Halo: The Master Chief Collection (PC, Steam). In the native game, every client's input has to travel to the host and back before the game advances, so your controls feel delayed by your connection's round trip. Project Eclipse moves Campaign to the game's distributed simulation model: your player reacts instantly to your own input, and the host stays authoritative for everything else. Movement, aiming and firing no longer wait on the network.

> **Status: experimental.** Expect bugs and crashes. See [Limitations](#limitations).

## Features

- **No input lag:** new netcode removes the delay between your input and what happens on screen
- **Up to 16 players** in online Campaign co-op
- **Experimental encounter scaling** for larger player counts

## Limitations

This mod is experimental. Known issues:

- **Theatre mode** does not work.
- **Cutscenes** are not fully functional.
- **World divergence:** the host's and clients' worlds can drift apart, so objects, vehicles or AI may differ between players.

> **IMPORTANT: all players must use the same DLL.** Mixed versions can cause crashes or make missions unable to start.

## Install

1. Download `WTSAPI32.dll` from the [Releases page](https://github.com/XiaoDanny/Project-Eclipse/releases).
2. Close MCC completely.
3. Copy `WTSAPI32.dll` into the MCC install folder:

   ```text
   Halo The Master Chief Collection\mcc\binaries\win64\
   ```

   In Steam, **Manage > Browse local files** opens the game folder.
4. Launch MCC with anti-cheat disabled. Steam offers a launch option for this when you press Play; choose the one that starts MCC without Easy Anti-Cheat.
5. Start a Halo: Reach Campaign session. The host creates the lobby and the other players join it.

Requires MCC on Steam, version `1.3528.0.0`. Only Halo: Reach is supported.

## Community & Feedback

Join the [Project Eclipse Discord](https://discord.gg/YtPR7f3X6) for development updates, bug reports, feedback and community playtests.

If you encounter a bug, please include the mission, player count, what happened and your log file (`halo_coop_reforged.log`) when possible.

## Credits

Project Eclipse is by XiaoDanny.

Its proxy, hook and logging infrastructure is derived in part from [Alpha Ring](https://github.com/WinterSquire/AlphaRing) by WinterSquire and contributors. It also uses [MinHook](https://github.com/TsudaKageyu/minhook) and [spdlog](https://github.com/gabime/spdlog). Their licence notices are in [NOTICE.md](NOTICE.md) and [licenses/](licenses/).

## Disclaimer

Halo and Halo: The Master Chief Collection are trademarks of Microsoft. This project is not affiliated with or endorsed by Microsoft, Halo Studios, 343 Industries or Bungie. Use at your own risk.
