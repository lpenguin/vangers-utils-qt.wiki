# Model to VMAP: a tool for converting 3D models into Vangers levels

## Usage
```bash
Usage: model2vmap [options] input output-dir
OBJ to vmap converter

Options:
  -?, -h, --help     Displays help on commandline options.
  --help-all         Displays help including Qt specific options.
  -v, --version      Displays version information.
  --width <width>    World width, default is 2048
  --height <height>  World height
  --htr <htr>        height threshold
  --determine-mid    Try to determine middle level

Arguments:
  input              input .obj file
  output-dir         output directory
```
## Middle level recognition
#### Vangers 3-level heightmap
![Vangers 3-level heightmap](https://user-images.githubusercontent.com/564449/175009548-099be9a4-0d47-419c-8fb6-02dc572f724d.svg)


By default all data would be converted to *high* level. But user can add `--determine-mid` option and the converter will try to detect low and middle levels: 
* At first it assumes that all objects marked as "lower level" would be a *low* level. To mark object as "lower level" - add "down" to the object name
* For any other object
  * the triangles having normals pointing *down* are *middle* level
  * the triangles having normals pointing *up* are *high* level

## Input
* Input file must be a valid Wavefront .obj file. 
* You can mark an object as "lower level" in the .obj by adding "down" to the object name, for example: `Dirt_down`.
* You can set the terrain index in the material name. For example: all triangles having "terrain0.mysupermaterial" material would have `terrain=0`

## Output
Output directory would contain per-level heightmaps and materials in PNG format and Vangers `VMP` level. 

## Examples
### Convert obj and try to determine *low* and *middle* levels
```bash
model2vmap mysuper-level.obj mysuper-level-output/ --determine-mid --width 2048  --height 4096
```

### Convert obj and make everything as *high* level
```bash
model2vmap mysuper-level.obj mysuper-level-output/ --width 2048  --height 4096
```