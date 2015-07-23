This page details the steps required to install OpenMORDM on Mac OS X.

## Prerequisite Software

1. Install R version 3.0.2 or later

2. Install XCode

3. Install devtools and rgl
  * Start R
  * Run `install.packages("devtools")`
  * Run `install.packages("rgl")`

## Installing OpenMORDM

1. Start R

2. Install OpenMORDM and its dependencies:
  * `library(devtools)`
  * `install_github("dhadka/rdyncall")`
  * `install_github("dhadka/shinyRGL")`
  * `install_github("dhadka/OpenMORDM")`
  * `install_github("dhadka/rgl@working")`

## Test Installation

1. Within R, run
  * `library(OpenMORDM)`
  * `explore(iris)`

2. Your default web browser should appear (or a new tab opened) showing the OpenMORDM Web Visualization toolkit.  If you can see the OpenMORDM web page with a 3D scatter plot, then OpenMORDM was installed successfully.

**Next: [Installing Optional Features](Installing Optional Features)**