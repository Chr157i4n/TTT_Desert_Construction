# TTT_Desert_Construction
TTT Map for SourceEngine.

This is a map for the SourceEngine.
It is made for the TTT_Gamemode (Trouble in Terrorist Town).

The map contains a few building as a construction site.
It offers a lot of Traitor-traps, which can only be used in the TTT_Gamemode.

![](Map_Preview.png)

## Building and releases

Every push to `master` builds the map on a GitHub-hosted Linux runner and uploads
the ZIP containing the BSP as a downloadable Actions artifact. Push a version
tag such as `v1.0.0` to also publish that ZIP as a GitHub Release.
No Steam credentials are needed; the workflow downloads the dedicated-server
game files and the standalone map compilers.

The map uses Counter-Strike: Source materials. Players need the corresponding
game content mounted in Garry's Mod to see those materials correctly.
