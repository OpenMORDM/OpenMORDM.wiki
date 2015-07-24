The next step in MORDM is to optimize the model under well-characterized uncertainty.  Using the Lake Problem as an example, we are modeling the pollution in a lake over a 100 year period.  During this 100 year period, we have made educated guesses as to the parameters of the lake.  For example, over time pollution can be removed from the lake due to various natural processes.  Based on experimental evidence, we can produce a distribution of possible rates for the removal of pollution.  We refer to this distribution, based on experimental evidence, as well-characterized uncertainty.  Later, we will discuss how to handle situations where the distributions are not well-defined, called "deep uncertainty".

Since these well-characterized uncertainties are distributions, we elect to use Monte-carlo simulations to estimate our objectives.  In a Monte-carlo simulation, we randomly sample the uncertainties.  For example, assuming an uncertainty follows a normal distribution, we can sample potential values given the mean and standard deviation.  Running the lake model with 100 different samples and averaging the results will provide better estimates than running a single sample.  This sampling is built into the Lake Problem executable, `lake.exe`.  Refer to `main-lake.cpp` for details.

With the model setup, we can now attempt to discover the best pollution control strategy for the Lake Problem given our well-characterized uncertainties.  We use the Borg MOEA to optimize the model:

    data <- borg.optimize(problem, 100000)

It will take several minutes for the optimization to run.  Once finished, we can generate a 3D plot of the best solutions:

You will notice that there are several solutions printed.  I