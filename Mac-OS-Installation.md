This page details the steps required to install OpenMORDM on Mac OS X.

## Prerequisite Software

1. Install R version 3.0.2 or later

2. Install XCode

## Setting up OpenMORDM

1. Download the latest version of OpenMORDM as a ZIP file

2. Extract the ZIP to a folder of your choice, in this example we will extract to `~/Desktop/OpenMORDM`

3. Start R

4. Set R's working directory to the OpenMORDM folder
  * e.g., `setwd("~/Desktop/OpenMORDM")`

5. Install devtools: `install.packages("devtools")`

6. Install OpenMORDM and its dependencies:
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