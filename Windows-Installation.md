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
  * Follow the instructions from (3) for modifying the environment variable
  * The paths are typically `C:\MinGW\bin` and `C:\MinGW\msys\1.0\bin`

7. Install devtools and rgl
  * Start R
  * Run `install.packages("devtools")`
  * Run `install.packages("rgl")`

## Installing OpenMORDM

1. Start R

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

## Troubleshooting

If you see the message `"there is no package called 'ABC'"` when installing any of the libraries, run the command `install.packages("ABC")` to install the missing package.  Then, re-run the installation command that failed.

**Next: [Installing Optional Features](Installing Optional Features)**