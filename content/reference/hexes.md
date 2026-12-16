---
title: Hexes
weight: 20
---

Hexes are the basic building blocks of the world.
Each hex is identified by its axial coordinates `(q,r)`.
Each coordinate pair `(q,r)` is unique within the world.

## Physical attributes

A hex's physical attributes are its terrain, biome, and land cover.
See the [glossary]({{< relref "/reference/glossary" >}}) for their definitions.

### Terrain

Named terrain categories are plains, rolling hills, rugged hills, mountains, plateaus, valleys, and depressions.
Terrain is derived primarily from elevation, slope, and local relief.
Terrain generally changes very slowly.
A mountain remains a mountain whether forested, snow-covered, cultivated with terraces, or barren.

### Biome

Named biome categories are tropical rainforest, tropical seasonal forest, savanna, temperate deciduous forest, temperate grassland, boreal forest, Mediterranean woodland and scrub, desert, and tundra.
Biomes are derived primarily from temperature, precipitation, seasonality, and moisture availability.
Biomes generally change on climatic timescales.
Current agricultural use does not by itself change a hex's biome.

### Land cover

Land cover replaces the earlier term “ground cover.”
Named land cover categories are dense forest, open woodland, shrubland, grassland, cropland, pasture, bare soil, exposed rock, wetland, permanent snow and ice, built-up areas, and open water.
Land cover can change within a single game turn.
Land cover can change without changing terrain or biome.

### Combinations

| Terrain | Biome | Land cover |
| --- | --- | --- |
| Plains | Temperate deciduous forest | Dense forest |
| Plains | Temperate deciduous forest | Cropland |
| Rolling hills | Temperate deciduous forest | Open woodland |
| Mountains | Temperate deciduous forest | Exposed rock |
| Plateaus | Temperate grassland | Grassland |

## Land use

“Land use” is the provisional name for an additional layer describing human activity.
The same land cover can support different land uses.
Examples include sheep grazing or common grazing on grassland, wheat cultivation or fallow on cropland, and quarrying on exposed rock.

## Open rules

{{< callout type="warning" >}}
Generation formulas and thresholds for terrain and biome are not yet specified.
The category lists are not yet confirmed as exhaustive.
The supplied examples also use abandoned pasture, sand, bare rock, irrigated cropland, peat bog, permanent ice, abandoned fields, young forest, mature forest, and cleared ground as land cover.
Their status as separate categories or variants of the listed categories is not yet specified.
The example biome “temperate forest” has no specified mapping to a listed biome.
{{< /callout >}}

{{< callout type="warning" >}}
Terrain implications have been identified for movement costs, construction difficulty, defensive advantages, visibility, drainage, and accessibility.
Biome implications have been identified for growing seasons, suitable crops, native plants and animals, potential timber production, natural vegetation recovery, and agricultural potential.
Land cover implications have been identified for available timber, grazing capacity, current agricultural production, concealment, movement penalties, fire susceptibility, and clearing and reclamation costs.
Exact effects are not yet specified.
{{< /callout >}}

{{< callout type="warning" >}}
The final name and representation of land use are not yet specified.
Ecological succession and reclamation rules, including triggers and timing, are not yet specified.
The supplied succession timeline is illustrative and does not establish turn or year durations for these changes.
{{< /callout >}}
