
## Setting up a run

The *real* input files for Nek are a `.box` file that specifies the mesh, a `SIZE` file that specifies spatial discritization of each element, an `.usr` file that specifies the physics and is compiled into the code, and a `.rea` file that contains parameters (e.g. time step).  These files need to be converted to input files that nek recognizes:
 1. `genbox` produces mesh information in `.rea` or `.re2` file
 2. `genmap` produces a map from mesh element to process index in `.map` file
 3. `makenek` compiles the `.usr` and `SIZE` files into the `nek5000` executable

This process can be automated with [genrun.py](https://github.com/maxhutch/nek-tools/blob/maxhutch/genrun/genrun.py).
Runs require the executable `nek5000`, `.rea` [and `.re2`], and `.map` files to be present.

If the 2nd line of the `.box` files is positive, then the mesh is appended to the end of the `.rea` file.  If it is negative, then a binary `.re2` file is generated to contain the mesh.  The boundaries are part of the mesh information.