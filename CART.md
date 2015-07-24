Classification and Regression Trees (CART) recursively partition the samples within a dataset.  When using CART for classification, the dataset is partitioned to predict the sample category.  For regression, the partitioning allows predicting the outcome of continuous dependent variables.  The result from CART is a decision tree, such as the one shown below for the Iris dataset:

![CART Decision Tree](https://github.com/dhadka/OpenMORDM/blob/wiki_images/images/CART.png)

Starting at the root (top) of the tree, each node specifies the predominant category (for classification) or the mean response value (for regression).  Additionally, the numbers within the node specify the number of samples belonging to each category.  In this example, the three numbers corresponding to the three Iris flower species.  The partition defined by the root node, which always encompasses the entire dataset, shows each category contains 50 samples.

Immediately underneath a node is a partitioning rule, such as `Pedal.Length < 2.5` (abbreviated in the figure to `Petal.Le`).  This rule defines two partitions of the dataset.  The left branch is the partition satisfying the rule (e.g., `Pedal.Length < 2.5`), and the right branch does not satisfy the rule (e.g., `Pedal.Length >= 2.5`).  In this example, the left branch leads to a partition identifying the setosa species.

A similar technique, known as Conditional Inference Trees, also recursively partitions a dataset but uses non-parametric statistical tests for determining the location of partitions.  This has the advantage of avoiding predictor bias and does not require pruning.

### Decision Trees in R

To apply CART within R, first load the `rpart` and `rpart.plot` libraries:

    library(rpart)
    library(rpart.plot)

In addition to the data.frame containing the samples, we also need to construct a formula specifying the response we are predicting or classifying and the attributes used for prediction:

    data <- iris
    formula <- Species ~ Sepal.Length + Sepal.Width + Pedal.Length + Pedal.Width

Next, we use the `rpart` function to generate the decision tree.  Here, we specify `method="class"` to perform categorical classification.  Other methods include `anova`, `poisson`, and `exp`. 

    fit <- rpart(formula, data, method="class")

CART has a tendency to overfit the data.  The command below find the complexity parameter, `CP`, that minimizes cross-validation error, `xerror`, and prunes the decision tree.

    fit <- prune(fit, cp=fit$cptable[which.min(fit$cptable[,"xerror"]),"CP"])

Finally, we use `prp` to plot the decision tree.  The two options, `type=2` and `extra=1`, control the appearance of the plot.

    prp(fit, type=2, extra=1)

If you instead would like to use conditional inference trees, the following commands can be used to generate and plot the decision tree:

    library(party)
    fit <- ctree(formula, data)
    plot(fit, type="extended")

**Next: [Web Visualization](Web Visualization)**