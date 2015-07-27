Depending on your operating system and its current configuration, the instructions provided in this Wiki may differ from the steps required to install and use OpenMORDM.  This page details known issues and steps to resolve the issue.  **If you encounter issues not documented here, please [open a new issue](https://github.com/dhadka/OpenMORDM/issues).**

* OpenMORDM supports two versions of PRIM.  The interactive `sdtoolkit` version,
  enabled by the `method="sdprim"` argument to `analyze.prim`, can be error-prone.
  If errors are encountered, please use the default PRIM implementation.

* Any time you start a new R session, be sure to set the working directory:
    `setwd("/path/to/OpenMORDM Supplemental Material")`.
  Otherwise, you may see "unable to find executable" or "missing file" errors.

* Cygwin users will need to prepend `"./"` to the executable names in R.  For
  example, `"./lake.exe"`.  We recommend using MinGW instead and do not extensively
  test with Cygwin.

* If you see an error indicating a package is not available for your R version,
  such as `"package devtools not available for 3.0.1"`, please upgrade to a newer
  version of R.

* Mac OS X users who see an error about `llvm-g++-4.2` missing, run:
    * `cd /usr/bin`
    * `sudo ln -fs clang llvm-gcc-4.2`
    * `sudo ln -fs clang++ llvm-g++-4.2`

* Some `rgl` commands may output the warning `"internal error -3 in R_decompress1"`.
  It does not appear this warning affects the software in any way, and is likely
  safe to ignore.

**Next: [Deploy on ShinyApps](Deploy on ShinyApps)**