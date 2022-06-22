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
## Examples
### 
```bash
model2vmap mysuper-level.obj mysuper-level-output/ --determine-mid --height 4098
```