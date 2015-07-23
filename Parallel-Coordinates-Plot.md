For a dataset with N attributes, a parallel coordinates plot contains N vertical bars corresponding to each attribute.  Each sample in the dataset is represented by a horizontal line.  Where the line intersects each vertical bar indicates the value for that attribute.

![Parallel Coordinates Plot](https://github.com/dhadka/OpenMORDM/blob/wiki_images/images/parallelPlot.png)

Parallel coordinates plots are useful for seeing the tradeoffs among the attributes by observing where lines intersect.  For example, note how the red lines and green/blue lines cross between Sepal.Length and Sepal.Width.  This indicates that flowers with shorter sepals (the usually green part of the flower protecting the buds) tend to be be wider, and vice versa.  Where lines are parallel, such as between Pedal.Length and Pedal.Width, indicate positive correlations among the attributes.  For example, flowers with longer pedals also tend to have wider pedals.

The downside to parallel coordinates plots is that interpretation can be affected by the ordering of the attributes, and the scaling and orientation of the values along each vertical bar.

**Next: [Scatter Matrices](Scatter Matrix)**