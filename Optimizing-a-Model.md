Previously, we defined the Lake Problem as an R function.  The next step in MORDM is to optimize the model under well-characterized uncertainty.

Before we begin, first ensure the Borg MOEA is installed on your computer by following the [steps to install the Borg MOEA](Installing Optional Features).  Once setup, we can optimize the model to discover the best pollution control strategy for the Lake Problem given our well-characterized uncertainties:

    data <- borg.optimize(problem, 100000)

It will take several minutes for the optimization to run.  Once finished, we can generate a 3D plot and a parallel coordinates plot of the best solutions:

    palette <- colorRampPalette(c("green", "yellow", "red"))(100)
    mordm.plot(data, color="Reliability", palette=palette)
    mordm.plot.parallel(line.width=3)

We are defining a custom color palette so that green solutions have good reliability and red solutions have poor reliability.  The resulting figures will appear similar to:

![Pareto Set](https://github.com/dhadka/OpenMORDM/blob/wiki_images/images/WellCharacterizedParetoSet.png)

You'll note that there are many "best" solutions.  Since the model has multiple performance objectives, we typically find solutions that are better in some objectives and worse in others.  However, no solution is clearly best (e.g., better in all objectives).  For this reason, this is often referred to as the "Pareto set" since it contains the [Pareto efficient](https://en.wikipedia.org/wiki/Pareto_efficiency) solutions.

**Next: [Adding Deep Uncertainties](Adding Deep Uncertainties)**