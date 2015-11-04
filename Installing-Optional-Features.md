This page provides instructions for installing two optional features of OpenMORDM.

### Optimizing with the Borg MOEA

OpenMORDM provides the `borg.optimize` method for optimizing a model with the Borg Multiobjective Evolutionary Algorithm (Borg MOEA).  Follow these steps to install the Borg MOEA:

1. Download the Borg MOEA
  * Visit http://borgmoea.org and fill out the form to request access
  * After receiving the BitBucket invitation, visit the [Download](https://bitbucket.org/dmh309/serial-borg-moea/downloads) page
  * Download and extract the `Borg-1.8.zip` file (never versions may be available)

2. Compile the Borg MOEA executable
  * Within the extracted folder, run:
  * `gcc -O3 -o borg.exe frontend.c borg.c mt19937ar.c -lm`

3. Compile the Borg MOEA shared library
  * Within the extracted folder, run:
  * On Windows: `gcc -O3 -shared -o borg.dll borg.c mt19937ar.c -lm`
  * On Linux: `gcc -O3 -shared -o libborg.so borg.c mt19937ar.c -lm`

4. Add the compiled libraries to the system path
  * On Windows: Add the path to `borg.exe` and `borg.dll` to the `PATH` environment variable
  * On Linux:
    * Add the path to `borg.exe` to the system `PATH`
    * Add the path to `borg.dll` to `LD_LIBRARY_PATH`

## Loading from Excel Documents

OpenMORDM uses the `gdata` library to load Excel documents.  Windows users should follow [these instructions](https://cran.r-project.org/web/packages/gdata/INSTALL) for installing `gdata`.  Linux and Mac OS users should first install Perl, then run `install.packages("gdata")` within R.

## Mobile Support

The Web Visualization Toolkit provided by OpenMORDM has experimental support for mobile (touch) devices.  This allows someone to interact with the 3D plots on their mobile device.  To enable this feature, run the following within R:

    library(devtools)
    install_github("OpenMORDM/rgl@mobile")

**Next: [Multiobjective Robust Decision Making](Multiobjective Robust Decision Making)**