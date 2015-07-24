To build a Windows binary package of OpenMORDM that can be deployed on CRAN, follow these instructions.  Having a binary version is useful since many Windows systems will not have a compiler available.

1. Open a new command prompt window

2. Setup the PATH environment variable to include (the exact paths may differ on your machine)
  * `C:\Program Files\RTools\bin`
  * `C:\Program Files\RTools\gcc-4.6.3\bin`
  * `C:\Program Files\R\R-3.1.1\bin` (or your installed version of R)
  * `C:\Program Files (x86)\TeXLive\2011\bin\win32` (or any other LaTeX build)

3. Start R and run `roxygen2::roxygenize("C:/OpenMORDM")`

4. Within R, run `promptPackage("OpenMORDM", filename="C:/path/to/openmordm/OpenMORDM/man/OpenMORDM-package.Rd", final=TRUE)`

5. Exit R

6. In the command prompt, run `R CMD check --preclean --force-biarch C:/OpenMORDM`

7. Run `R CMD build C:/OpenMORDM`
  * If your system does not have the necessary tools to build the package, you can alternatively upload the source to win-builder.r-project.org

8. Run `R CMD Rd2pdf C:/OpenMORDM` to generate a single PDF containing the documentation
