Classification and Regression Trees (CART) recursively partitions the samples within a dataset.  When using CART for classification, the dataset is partitioned to predict the sample category.  For regression, the partitioning allows predicting the outcome of continuous dependent variables.  The result from CART is a decision tree, such as the one shown below for the Iris dataset:

![CART Decision Tree](https://github.com/dhadka/OpenMORDM/blob/wiki_images/images/CART.png)

Starting at the root (top) of the tree, each node specifies the predominant category (for classification) or the mean response value (for regression).  Additionally, the numbers within the node specify the number of samples belonging to each category.  In this example, the three numbers corresponding to the three Iris flower species.  The partition defined by the root node, which always encompasses the entire dataset, shows each category contains 50 samples.

Immediately underneath a node is a partitioning rule, such as `Pedal.Length < 2.5` (abbreviated in the figure to `Petal.Le`).  This rule defines two partitions of the dataset.  The left branch is the partition satisfying the rule (e.g., `Pedal.Length < 2.5`), and the right branch does not satisfy the rule (e.g., `Pedal.Length >= 2.5`).  In this example, the left branch leads to a partition identifying the setosa species.

OpenMORDM's web visualization tree also supports conditional inference trees, which uses non-parametric statistical tests for determining the location of partitions.  This has the advantage of avoiding predictor bias and does not require pruning.

