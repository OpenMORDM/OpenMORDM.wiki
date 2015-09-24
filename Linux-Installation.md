This page details the steps required to install OpenMORDM on Linux.  These instructions are tailored for Ubuntu.  Different Linux distributions may require different steps.

## Prerequisite Software

1. Install R version 3.0.2 or later
  * `sudo apt-get install r-base`
  * Note: the installed version of R may be older than version 3.0.2.  If this happens, see http://askubuntu.com/a/614715 for directions on installing the latest version.  Searching for `r-base` on http://packages.ubuntu.com/ will show which version is available for your Ubuntu installation.

2. Install GCC and Make
  * `sudo apt-get install build-essential`

3. Install OpenGL and its dependencies
  * `sudo apt-get install libsdl1.2debian libsdl1.2-dev libgl1-mesa-dev libglu1-mesa-dev libsdl-image1.2 libsdl-image1.2-dev`

4. Install Curl and its dependencies:
  * `sudo apt-get build-dep libcurl4-gnutls-dev`
  * `sudo apt-get install libcurl4-gnutls-dev`
  * `sudo apt-get install libxml2-dev`

5. Install devtools and rgl
  * Start R: `sudo R`
  * Run `install.packages("devtools")`
  * Run `install.packages("rgl")`

## Installing OpenMORDM

1. Start R: `sudo R`

2. Configure R for compiling on Windows
  * `options(devtools.install.args="--force-biarch")`

3. Install OpenMORDM and its dependencies:
  * `library(devtools)`
  * `install_github("OpenMORDM/rdyncall")`
  * `install_github("OpenMORDM/shinyRGL")`
  * `install_github("OpenMORDM/OpenMORDM")`
  * `install_github("OpenMORDM/rgl@working")`

## Test Installation

1. Within R, run
  * `library(OpenMORDM)`
  * `explore(iris)`

2. Your default web browser should appear (or a new tab opened) showing the OpenMORDM Web Visualization toolkit.  If you can see the OpenMORDM web page with a 3D scatter plot, then OpenMORDM was installed successfully.

**Next: [Installing Optional Features](Installing Optional Features)**