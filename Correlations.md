Computing correlations is an efficient way to determine which attributes are strongly correlated, weakly correlated, or inversely correlated.  Two attributes that are positively correlated tend to move in unison.  This is in contrast to negative, or inverse, correlations, where an increase of one attribute tends to result in a decrease in the other.

For example, the output below shows that Pedal.Length and Pedal.Width are strongly correlated.  Flowers with long pedals tend to also be wide.  Conversely, flowers with small pedals tend to be narrow.

![Correlations Text](https://github.com/dhadka/OpenMORDM/blob/wiki_images/images/correlations.png)

OpenMORDM can also generate a graphical representation of the correlations, called a correlogram, as shown below.  Blue represents positive correlations while red/pink signifies negative correlations.  The strength of the color (e.g., light vs. dark blue) indicates the strength of the correlation, where darker colors represent stronger correlations.

![Correlogram Plot](https://github.com/dhadka/OpenMORDM/blob/wiki_images/images/correlogram.png)

## Correlations in R

Within R, correlations are computed with the `cor()` function.  For example, we can compute the correlations for the Iris flower data as follows:

    library(stats)
    data <- iris
    cor(data[,1:4]) # the 5th column is the species category

Note that we are skipping the 5th column in the `iris` data.frame.  The 5th column contains the species category, which is a string, and can not be used in the correlation calculation.  In some cases, we can convert the string into a number, but this transformation does not make sense in all cases:

    data <- iris
    data[,5] <- as.numeric(factor(data[,5])
    cor(data)

The correlogram can be generated using the `corrgram()` function:

    library(corrgram)
    corrgram(data, order=FALSE, lower.panel=panel.shade,
        upper.panel=panel.pie, text.panel=panel.txt)

**Next: [Sensitivity Analysis](Sensitivity Analysis)**