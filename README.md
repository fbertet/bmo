# BMO

[![GitHub License](https://img.shields.io/github/license/fbertet/bmo?label=License)](LICENSE)
[![Conventional Commits](https://img.shields.io/badge/Conventional%20Commits-1.0.0-%23FE5196?logo=conventionalcommits&logoColor=white)](https://conventionalcommits.org)


<p align="center">
  <img src="images/final_result.jpg" alt="BMO Final Result" width="600"/>
</p>

<p align="center">
  <em>A 3D printed BMO enclosure, designed to house a Raspberry Pi 3 💚.</em>
</p>

<p align="center">
  <a href="#requirements">Requirements</a> •
  <a href="#instructions">Instructions</a> •
  <a href="#acknowledgments">Acknowledgments</a> •
  <a href="#license">License</a>
</p>


## Overview


BMO is one of the main characters of Adventure Time, described as a *"living prototype video game console system"* according to the [Adventure Time Wiki](https://adventuretime.fandom.com). This project brings BMO to life as a functional gaming console enclosure.

The entire model was created in [Autodesk Fusion360](https://www.autodesk.com/products/fusion-360/overview) following CAD best practices:


- **Constraint-based design** - All components positioned using parametric constraints for easy modification
- **Print-optimized geometry** - Back panel and buttons designed as separate pieces to minimize support material
- **Modular approach** - Individual parts exported separately for easier printing

This repository contains all the files needed to 3D print your own BMO gaming console:

- `stl/`: Ready-to-print 3D models for all BMO parts
- `sources/`: Autodesk Fusion 360 project file for modifications
- `images/`: Progress photos from modeling to final assembly


## Instructions

### Requirements

To build this project you will need:
- Raspberry Pi 3 or compatible board
- 3D printer (FDM recommended)
- PLA filament
- Sandpaper (120, 220, 400+ grit)
- Automotive Filler
- Spray primer
- Acrylic or spray paint
- Thing black marker (1mm tip)
- Glue

### Print

<p align="left">
  <img src="images/printing.jpg" alt="Printing" width="375"/>
  <img src="images/printed_parts.jpg" alt="Printed parts" width="375"/>
</p>

First step is to print all STL files from the `stl/` directory.

**PLA** is recommended for this project:
- Easy to print with minimal warping
- Sufficient strength for this application
- Less toxic fumes during printing

In my case, I printed these parts with **0.2mm layer height** for best results. It took **10+ hours** for the largest piece.

### Post-Processing

<p align="left" >
  <img src="images/parts_before_finishing_1.jpg" alt="Before Finishing" width="250"/>
  <img src="images/parts_before_finishing_2.jpg" alt="Before Finishing" width="250"/>
  <img src="images/parts_after_finishing.jpg" alt="After Finishing" width="250"/>
</p>

#### Surface Preparation

FDM printing creates visible layer lines. To achieve a ready to paint smooth finish:

1. **Sanding** - Sand surfaces progressively (120 → 220 → 400 → etc. grit)
2. **Automotive Filler** - Fill remaining imperfections
3. **Loop** - Repeat step 1. and 2. until you achieve a perfectly smooth finish
3. **Spray Primer** - Create a uniform base for paint

Reference: [Polyworkshop finishing tutorial](https://www.youtube.com/watch?v=f-p6NR-_pfg)

#### Assembly

Assemble the following pieces using super glue or plastic cement:
- All buttons
- Back panel of the side holes
- Legs
- Letters using the provided alignment guide
- Arms

ℹ️ **Tip:** Painting before assembly makes the process easier, but account for paint thickness in tight-fitting joints. Test-fit all pieces before applying glue.

#### Painting

| Part | Color |
|------|-------|
| Main body | mint/teal green |
| Legs | Dark mint/teal green |
| Buttons | Yellow, Light blue, red, lime green, dark purple |
| Screen | Light mint/teal |
| Letters (BMO) | Black |

To paint it in the iconic BMO colors, I used **acrylic paint** and applied multiple thin layers (No need to wait too much time, it dries in minutes).

It is also possible to do it with **spray paint**, you'll just need a lot of spray-paint cans because of the many different colors BMO is made of.

Once the paint is dry, use the thin black marker to draw BMO's face and to draw the lines at its back.

### Recalbox

The penultimate step is to configure the Raspberry Pi 3.

In my case, I am using [Recalbox](https://www.recalbox.com), an open-source operating system that transforms the Raspberry Pi into a retro gaming console with:
- Easy-to-use interface
- Built-in emulators for multiple consoles
- Controller support

### Play

<p align="left">
  <img src="images/in_situation.jpg" alt="In situation" width="800"/>
</p>

... And last step is to enjoy old video games while BMO is smiling at you :-)


## Acknowledgments

- Adventure Time and BMO character design by Pendleton Ward
- Recalbox team for the amazing retro gaming OS
- 3D printing community for tutorials and guidance


## License

This project is licensed under the MIT License – see the [LICENSE](LICENSE) file for details.


## Project Links

- **Blog Post**: https://francois.bertet.dev/projects/bmo
- **Fusion 360**: https://www.autodesk.com/fr/products/fusion-360
- **Recalbox**: https://www.recalbox.com/fr/ 