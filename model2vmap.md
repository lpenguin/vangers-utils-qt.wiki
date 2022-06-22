# Model to VMAP: a tool for converting 3D models into Vangers levels

## Usage
```bash
Usage: model2vmap [options] input output-dir
OBJ to vmap converter

Options:
  -?, -h, --help     Displays help on commandline options.
  --help-all         Displays help including Qt specific options.
  -v, --version      Displays version information.
  --width <width>    World width
  --height <height>  World height
  --htr <htr>        height threshold
  --determine-mid    Try to determine middle level

Arguments:
  input              input .obj file
  output-dir         output directory
```
## Middle level recognition
By default the converter writes only highest levels of the map (without low and middle level).  
But the user can add `--determine-mid` and the converter will try to detect it: 
* At first it assumes that all objects marked as "down" would be a *low* level
* For any other object
  * the triangles having normals pointing down are *middle* level
  * the triangles having normals pointing up are *high* level

## Input
* Input file must be a valid Wavefront .obj file. 
* You can mark an object as "bottom" in the .obj by adding "down" to the object name, for example: `Dirt_down`. Fors
## Examples
### 
```bash
model2vmap mysuper-level.obj mysuper-level-output/ --determine-mid --height 4098
```