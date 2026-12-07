# ARAM

A HoloLens displays the next course of a concrete print. The operator follows it with a handheld extruder over a sand bed.

![Rhino study of the deposition geometry used to generate headset toolpaths.](images/aram-rhino-study.webp)

[Headset view over the bed](https://video.wixstatic.com/video/8c6b75_df34d0f839a94b599dd71f48c3e1a308/480p/mp4/file.mp4) · [Depositing a course by hand](https://video.wixstatic.com/video/8c6b75_02c57fdc7d3d4681a75d4961a5d42d4c/480p/mp4/file.mp4)

## Fologram toolpath

[Grasshopper definition](<grasshopper/fologram-MultiGrowth_04_17x17x18.gh>). `Populate 2D` supplies circle centers, the polyline Boolean joins their footprints, and the offset defines a course. Fologram sends the selected layer to the headset.

| Component output | Connected input |
| --- | --- |
| `Populate 2D · Population` | `Circle · Plane` |
| `Circle · Circle` | `Polyline Boolean · A` |
| `Polyline Boolean · Result` | `Flatten Tree · Tree` |
| `Flatten Tree · Tree` | `Polyline Offset · Polylines` |

The definition records Fologram, Telepathy, ClipperComponents, Anemone, Human, Pufferfish, and MetaHopper.

**Equipment** · HoloLens, Rhino with [Fologram](https://fologram.com/), handheld extruder, cementitious mix, and sand.

[Portfolio](https://www.rodrigogallardo.com/aram)

**Team** · Andrew Kudless, Rodrigo Gallardo, and Juan Barrón, University of Houston, 2022.
