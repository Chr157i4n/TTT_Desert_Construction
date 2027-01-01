# TTT_Desert_Construction
TTT Map for SourceEngine.

This is a map for the SourceEngine.
It is made for the TTT_Gamemode (Trouble in Terrorist Town).

The map contains a few building as a construction site.
It offers a lot of Traitor-traps, which can only be used in the TTT_Gamemode.

![](Map_Preview.png)

## Building and releases

Push a version tag such as `v1.0.0` to build the map on a GitHub-hosted
Linux runner. The workflow compiles the VMF for Garry's Mod and attaches
`ttt_desert_construction-v1.0.0.zip` (containing the BSP) to a GitHub Release.
No Steam credentials are needed; the workflow downloads the dedicated-server
game files and the standalone map compilers.

The map uses Counter-Strike: Source materials. Players need the corresponding
game content mounted in Garry's Mod to see those materials correctly.
