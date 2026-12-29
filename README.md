# Plant Pot Stand

A 3D printable stand for plant pots, similar to traditional wooden designs. For more about this design, see it on my
website:
[Mostly Useful Stuff](https://mostlyusefulstuff.com/project/plant-pot-stand).

![](images/with_pot.webp)
|||
|-|-|
|![](images/disassembled.webp)|![](images/assembled.webp)|

## Printing

This model is designed to be printed on a standard consumer grade FDM printer using any standard filament such as PLA.

## Assembly

1. Align the notches on the top and bottom pieces of the stand.
2. Push the pieces together. They should loosely snap into place.

![](images/assembly.webp)

## Dimensions

By default, the export script will generate a stand for pots of 85mm, 125mm, and 175mm diameter. The diameter can be
adjusted in the export script, or directly by updating `default_pot_d` in `stand.scad`.

By default, the height of the stand is set dynamically based on the diameter of the pot it holds, but can be changed
in either the export script or by updating `default_pot_h` in `stand.scad`.

## Models in this Project

|Image|Name|File|Description|
|-|-|-|-|
|![](images/top_model.webp)|`stand_top`|`stand.scad`|The top of the stand.|
|![](images/bottom_model.webp)|`stand_bottom`|`stand.scad`|The bottom of the stand.|

# Project Setup for Local Editing

Everything below this point is only relevant if you want to download this project and make edits.

## Cloning this Repository

This project uses a submodule for common SCAD code. If the submodule is not initialized, the `openscad-utilities`
directory will be empty, and the project won't render.

To get the submodule code when cloning, add the `--recurse-submodules` option to the clone command. For example:
> `git clone [Project URL] --recurse-submodules`

If you've already cloned the project, run this command in the project root to pull down the submodule:
> `git submodule update --init`

## Exporting Model Files

There are two options for exporting the models:

1. Through the provided [SCAD Export](https://github.com/CharlesLenk/scad-export) script.
2. Manually through the [OpenSCAD](https://openscad.org/) UI.

Using a version of OpenSCAD with the Manifold rendering engine enabled is recommended. Manifold renders the models many
times faster than the older CGAL engine, regardless of how you export this project.

### 1. Exporting with the Script

The `export.py` script depends on SCAD Export. To set up SCAD Export and run the script, follow the
[SCAD Export quick start guide](https://github.com/CharlesLenk/scad-export/wiki/1.-Usage#quick-start).

### 2. Exporting Manually

1. Open `export map.scad` in OpenSCAD. This is the file that's used by the export script, and has a reference to the
models in the project. For more advanced control over the model, or if no `export map.scad` exists in the project, the
project `.scad` files can be used instead.
2. Set `name` at the top of `export map.scad` to the model to export, for example `name = "example_model";`. The
available names are listed in the `if/else` block in the same file.
3. If the file has other variables at the top, such as a size, set those to the values you want.
4. Using OpenSCAD's menu options, render the model, then export it.
