XIV On Mac's default configuration will crash the game when loading a plugin that uses D3DForwarder.

To fix this crash, follow these steps:
1. Open XIVOnMac.
2. In the menu bar, click on `Tools` -> `Wine Configuration`.
3. On the Wine Configuration window, click the Libraries tab. The overrides list should be empty.
<img height=500 src="https://github.com/sourpuh/ffxiv_pictomancy/wiki/images/wine_config.png">

4. Type in the name of the library "d3d10core" to override and click "Add".
5. Repeat for each of the following items:
   * d3d10core
   * d3d11
   * d3d9
   * dxgl
6. Select every item you just added, click `Edit...`, select `Native (Windows)`, and then click OK.
<img height=200 src="https://github.com/sourpuh/ffxiv_pictomancy/wiki/images/edit_override.png">

7. When completed, all override items should look like `d3d10core (Native)`.
<img height=500 src="https://github.com/sourpuh/ffxiv_pictomancy/wiki/images/wine_config_native.png">

8. Click `Apply` and run the game.

Thanks to krptg for discovering the fix and documenting the steps.