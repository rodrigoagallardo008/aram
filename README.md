# ARAM

[View the project on Rodrigo Gallardo’s website](https://www.rodrigogallardo.com/aram) · [Grasshopper definition](<grasshopper/fologram-MultiGrowth_04_17x17x18.gh>)

Augmented Reality Additive Manufacturing tests whether a person holding an extruder can follow a projected toolpath. A HoloLens shows one concrete course at a time. The operator decides where to start and how quickly to move the nozzle.

The Grasshopper study generates a footprint from seed points and circle radii. Fologram synchronizes the selected layer with the headset. The project page shows the geometry, layer control, and deposition trials.

## From seed points to a toolpath

`Populate 2D` places the circle centers. The circle boundaries feed a planar Boolean operation, and its flattened result feeds the offset that forms the contour.

| Component output | Connected input |
| --- | --- |
| `Populate 2D · Population` | `Circle · Plane` |
| `Circle · Circle` | `Polyline Boolean · A` |
| `Polyline Boolean · Result` | `Flatten Tree · Tree` |
| `Flatten Tree · Tree` | `Polyline Offset · Polylines` |

To explore the footprint, start with the count and seed inputs on `Populate 2D`. For the headset stage, the file uses Fologram and its utilities. It also records Telepathy, ClipperComponents, Anemone, Human, Pufferfish, and MetaHopper.

**Team** · Andrew Kudless, Rodrigo Gallardo, and Juan Barrón, University of Houston, 2022.
