# Installing

**Requires:** Foundry VTT v13.

**Works well with:**
- **[KG Transit](https://github.com/KonteiKeisei/kg-transit)**, for each city's rail network, its airports and flights between cities. See [[KG Transit]].
- **[Calendaria](https://github.com/Sayshal/calendaria)**, so the map follows the world's time of day (day and night looks).

## From Foundry

In Foundry's setup screen, go to **Add-on Modules > Install Module**, paste this manifest URL and click **Install**:

```
https://github.com/KonteiKeisei/kg-cities/releases/latest/download/module.json
```

Then enable **KG Cities** in your world under **Manage Modules**.

## From a release zip

1. Download `kg-cities-<version>.zip` from the repository's **Releases** page.
2. Unzip it into your Foundry `Data/modules` folder, so that you have `Data/modules/kg-cities/module.json`.
3. Restart Foundry, open your world and enable **KG Cities** under **Manage Modules**.

## Where city data goes

Each city's map is saved once, in `Data/kg-cities/<city>/`, the first time you make a scene of it. Later scenes of the same city reuse it, and after that the city works offline.
