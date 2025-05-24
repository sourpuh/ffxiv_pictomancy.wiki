XIV On Mac's default configuration will crash the game when loading a plugin that uses D3DForwarder. To fix this crash, follow these steps:
1. Open XIVOnMac.
1. In the menu bar, click on `Tools` -> `Wine Configuration`.
1. On the Wine Configuration window, click the Libraries tab. The overrides list should be empty.
<img height=500 src="./images/wine_config.png">
1. Type in the name of the library "d3d10core" to override and click "Add".
1. Repeat for each of the following items:
   * d3d10core
   * d3d11
   * d3d9
   * dxgl
1. Select every item you just added, click `Edit...`, select `Native (Windows)`, and then click OK.
<img height=200 src="./images/edit_override.png">
1. When completed, all override items should look like `d3d10core (Native)`.
<img height=500 src="./images/wine_config_native.png">
1. Click `Apply` and run the game.
