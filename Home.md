Welcome to the windlands wiki!

* Live map (maptalks): https://joric.github.io/windlands/
* Live map (leaflet): https://joric.github.io/windlands/leaflet.html
* Source code: https://github.com/joric/windlands/

## Disclaimer

This project is public domain. I do not own Windlands or Windlands 2, all data belongs to their respective owners.

## Development

Use AssetRipper on apk (uTinyRipper works for PC version, see [#1843](https://github.com/AssetRipper/AssetRipper/issues/1843)) to export game data. It needs and a little bit work to fix broken textures and models. Use Unity scripting to capture camera view and export coordinates.

* Live map: https://joric.github.io/windlands/
* Scripts directory: https://github.com/joric/windlands/tree/main/scripts
* Script to export tileset: https://github.com/joric/windlands/blob/main/scripts/TiledScreenshotTool.cs

To export objects coordinates to json, use this script:

* https://github.com/joric/windlands/blob/main/scripts/EntitiesTool.cs

Put it into `Assets/Editor/EntitiesTool.cs`, wait until Unity compiles it, then run Tools - Entities Tool from the Unity menu.

To make it export hidden objects, remove `&& child.gameObject.activeInHierarchy` from the code.

## References

* https://www.reddit.com/r/OculusQuest/comments/1l0nhla/7_years_later_windlands_2_still_worth_playing_in/
* https://www.reddit.com/r/oculus/comments/5a1uaq/windlands_dev_says_tutorial_video_infringes_on/