OpenMORDM includes an interactive, web-based visualization toolkit for displaying and sharing 2D and 3D plots and analyses.  This toolkit is powered by a Shiny server that is instantiated by the `explore` command.

A simple demonstration can be seen using the Iris dataset.  The dataset consists of 50 samples from three different flower species.  More information can be found on [Wikipedia](https://en.wikipedia.org/wiki/Iris_flower_data_set).  To start the web-based visualization toolkit, run the following commands within R:

    library(OpenMORDM)
    explore(iris)

Your web browser should automatically open to the web page, or if already open a new tab will appear.  If the web page does not appear, look for the line similar to `Listening on http://127.0.0.1:3847` in your R console.  Copy and paste the URL (e.g., `http://127.0.0.1:3847`) into your web browser.  The web page should appear similar to:

![Web Visualization Toolkit](https://github.com/dhadka/OpenMORDM/blob/wiki_images/images/mainWindow.png)

### 3D Plot
The first page contains a 3D plot showing the 150 samples from the Iris dataset.  The 3D plot is capable of displaying up to 5 attributes, three spatial axes (x, y, z), color and size.  The drop-down controls to the left control which attributes are plotted on which axis.

### 2D Plots
Clicking on the **2D Plots** tab at the top of the webpage switches to displaying one of four 2D plots:

* Parallel coordinates plot
* 2D scatter plots
* 2D tradeoff plots
* Histograms

Each of these plots has their own plotting controls on the left portion of the screen.  In addition, by clicking one of the Download buttons, you can save the image to a PNG, SVG, or EPS format.  Note: SVG and EPS may not be available on all installations (e.g., Windows).

### Analyze
The analyze tab provides access to four analytical methods.  First, **Correlations** displays the attributes that are strongly correlated (both positively and negatively [inversely] correlated).  **Sensitivity** uses first-order sensitivity analysis to determine which attributes .