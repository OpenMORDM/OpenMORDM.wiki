R supports many different sensitivity analysis (SA) algorithms, but each defines its own function, requires different arguments, etc.  OpenMORDM provides a simplified and unified interface to many of these SA algorithms.  For this example, we will use the Rosenbrock function:

    rosenbrock <- function(x) {
        100*(x[2]-x[1]^2)^2 + (x[1]-1)^2
    }

In this case, the model has two inputs: `x[1]` and `x[2]`.  We want to use sensitivity analysis to determine the relative influence of each model input on model output(s).  We first use `define.problem` to setup the model and its parameters.  The bounds we define will bound the random sampling strategy used by the SA algorithm.

    problem <- define.problem(rosenbrock, 2, 1, 0,
        bounds=matrix(c(-100, 100, -100, 100), ncol=2))

Finally, we invoke `compute.sensitivity`.  At a minimum, three arguments are required: the model, the model output we are computing the sensitivities for, and the number of random samples.  By default, the `fast99` method is used.  A standardized output is produced containing the sensitivity index, it ranking, and the associated confidence interval (if available).  Depending on the SA method, the algorithm may produce first and/or total-order sensitivity indices.  For example, running with `method="fast99"` produces first and total-order indices:

    > compute.sensitivity(problem, objective=1, nsamples=10000)
    $Si
    [1] 0.9174433506 0.0002084252

    $rank
    [1] 1 2

    $Si.total
    [1] 0.981635730 0.000379059

    $rank.total
    [1] 1 2

Alternatively, we could use `method="plischke"` to use the Estimation of Borgonovo's Delta Moment Independent Measure method:

    > compute.sensitivity(problem, objective=1, nsamples=10000, method="plischke")
    $Si
    [1] 0.9780607 0.001217905

    $rank
    [1] 1 2

or `method="sobol2007"` to use a variant of Sobol's sensitivity analysis:

    > compute.sensitivity(problem, objective=1, nsamples=10000, method="sobol2007")
    $Si
    [1] 0.9258469425 0.0005393242

    $rank
    [1] 1 2

    $Si.total
    [1] 0.985419445 0.000629908

    $rank.total
    [1] 1 2

Supported methods include `fast99`, `sobol`, `sobol2002`, `sobol2007`, `sobolEff`, `soboljansen`, `sobolmara`, `sobolroalhs`, `morris`, `prc`, `src`, and `plischke`.  See the R `sensitivity` package for descriptions of these algorithms.

Note: Python users may be interested in [SALib](http://salib.github.io/SALib/), which provides convenient implementations of most of these SA methods.