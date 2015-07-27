OpenMORDM includes an interactive, web-based visualization toolkit for displaying and sharing 2D and 3D plots and analyses.  This toolkit is powered by a Shiny server that is instantiated by the `explore` command.

A simple demonstration can be seen using the Iris dataset.  The dataset consists of 50 samples from three different flower species.  More information can be found on [Wikipedia](https://en.wikipedia.org/wiki/Iris_flower_data_set).  To start the web-based visualization toolkit, run the following commands within R:

    library(OpenMORDM)
    explore(iris)

Your web browser should automatically open to the web page, or if already open a new tab will appear.  If the web page does not appear, look for the line similar to `Listening on http://127.0.0.1:3847` in your R console.  Copy and paste the URL (e.g., `http://127.0.0.1:3847`) into your web browser.  The web page should appear similar to:

![Web Visualization Toolkit](https://github.com/dhadka/OpenMORDM/blob/wiki_images/images/mainWindow.png)

This web interface provides access to the following plotting and analysis tools:

  * [Plots](OpenMORDM Plotting Capabilities)
    * [3D Plot](3D Plot)
    * [Parallel Coordinates Plot](Parallel Coordinates Plot)
    * [Scatter Matrix](Scatter Matrix)
    * [Tradeoffs](Tradeoffs)
    * [Histogram](Histogram)
  * [Analysis](OpenMORDM Analytical Capabilities)
    * [Correlations](Correlations)
    * [Sensitivity Analysis](Sensitivity Analysis)
    * [Patient Rule Induction Method (PRIM)](PRIM)
    * [Classification and Regression Trees (CART)](CART)
  * [Advanced Use](Advanced Use)

**Next: [Plots](OpenMORDM Plotting Capabilities)**