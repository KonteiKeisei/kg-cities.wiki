# Settings

In **Configure Settings > KG Cities**.

| Setting | What it does |
|---|---|
| Map look | Follow the time of day (the world clock), always night, or always day. |
| Day starts at / Night starts at | The hours the look changes, when following the time of day. |
| Building tilt | How far buildings lean, in degrees (0 is a flat map). Per player. |
| Sharp map on high-DPI screens | Full resolution on screens scaled 150% or more. Per player. |
| Shops and restaurants | Today's businesses in a past era: by type only, hidden, or by name. |
| Map tile server | Optional: your own server of OpenMapTiles-schema vector tiles (a TileJSON address). Empty uses [OpenFreeMap](https://openfreemap.org). |

## What the module downloads

Only when a city is generated or refreshed: that city's map tiles from OpenFreeMap (free, no key) or your own tile server. Everything else ships with the module.
