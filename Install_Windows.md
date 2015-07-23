# Windows Installation

This page details the steps required to install OpenMORDM on Windows.

## Prerequisite Software

1. Download and install R version 3.0.2 or later [(link)](https://cran.r-project.org/bin/windows/base/)

2. Download and install R Tools [(link)](http://cran.r-project.org/bin/windows/Rtools/)

3. Add R Tools to your PATH environment variable
  * Open **System** in the **Control Panel**
  * On the **Advanced** tab, click **Environment Variables**
  * Locate and select the **PATH** entry and click **Edit**
  * Add the path to R Tools, typically `C:\Program Files\Rtools\bin`, separating it from other entries with a semicolon (`;`)
  * For example, `C:\Program Files\Rtools\bin;C:\Program Files\OtherApp;...`
  * Click **OK**

4. Download and install MinGW and MSYS
  * Download [mingw-get-setup.exe](http://sourceforge.net/projects/mingw/files/Installer/mingw-get-setup.exe/download)
  * Run mingw-get-setup.exe
  * When selecting the tools to install, ensure `gcc` and `make` are selected

6. Add MinGW and MSYS to your PATH environment variable
  * Follow the instructions for (3) for modifying the environment variable
  * The paths are typically `C:\MinGW\bin` and `C:\MinGW\msys\1.0\bin`

## Setting up OpenMORDM

1. Download the latest version of OpenMORDM as a ZIP file

2. Extract the ZIP to a folder of your choice, in this example we will extract to `C:/OpenMORDM`

3. Start R

4. Set R's working directory to the OpenMORDM folder
  * e.g., `setwd("C:/OpenMORDM")`

5. Install devtools: `install.packages("devtools")`

6. Configure R for compiling on Windows
  * `options(devtools.install.args="--force-biarch")`

7. Install OpenMORDM and its dependencies:
  * `library(devtools)`
  * `install_local("rdyncall")`
  * `install_local("shinyRGL")`
  * `install_local("OpenMORDM")`
  * `install_local("rgl")`

## Test Installation

1. Within R, run
  * `library(OpenMORDM)`
  * `explore(iris)`

2. Your default web browser should appear (or a new tab opened) showing the OpenMORDM Web Visualization toolkit.  If you can see the OpenMORDM web page with a 3D scatter plot, then OpenMORDM was installed successfully.