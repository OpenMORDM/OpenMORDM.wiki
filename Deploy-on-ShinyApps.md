Assuming you have a [ShinyApps](http://shinyapps.io) account, datasets can be shared using the OpenMORDM web visualization toolkit.  We also assume that you have configured shinyapps with your account information.  If not, find instructions [here](http://shiny.rstudio.com/articles/shinyapps.html).

Being by creating a folder with the name of the data.  The URL to the visualizations will use the name of this folder, such as `accountname.shinyapps.io/foldername`.  Within this folder, create a file called `app.R` with the following content:

    library(OpenMORDM)
    explore(iris, runShinyApp=FALSE)

Replace `iris` with the name of the matrix or data.frame containing the data, or a sting to the filename (for CSV, XLS, and XLSX files).  The filename can also point to an output file from the [Borg MOEA](http://borgmoea.org) or the [MOEA Framework](http://moeaframework.org).

Finally, deploy the application to shinyapps.io:

    library(shinyapps)
    deployApp()

The command `deployApp()` deploys the Shiny application located in the current directory.  You can alternatively specify the path, such as `deployApp("C:/OpenMORDM/MyApp")`.

**Next: [Building a Distributable Version of OpenMORDM](Distribute OpenMORDM)**