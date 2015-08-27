To define a new model in OpenMORDM, you need several pieces of information:

1. The model executable or an R function for calling the model
2. The number of model inputs (decision variables);
3. The number of model outputs (objectives);
4. The number of constraints, if any;
5. The lower and upper bounds of the model inputs;
6. The names of each objective;
7. The direction of each objective for optimization (e.g., maximized or minimized); and
8. The resolution for the objectives (epsilons)

We will discuss the details of each of these below.

### The Model

OpenMORDM currently supports models in two forms: an R function or an executable program.  This tutorial will focus primarily on using an R function.  See the [OpenMORDM Supplemental Materials](https://github.com/dhadka/OpenMORDM/releases/download/1.0/OpenMORDM.Supplemental.Material.Rev2.zip) for an example using an executable program (compiled from C).

If using an R function, the function should be of the form:

    model <- function(decisions) {
        # evaluate the model
        return(c(obj1, obj2, obj3, constr1, constr2))
    }

where `decisions` is a vector of model inputs (decision variables), and the function returns a vector containing the objectives and constraints.  Alternatively, the function can also return a list separating the objectives and constraints:

    return(list(objectives=c(obj1, obj2, obj3), constraints=(constr1, constr2)))

Note that all objectives are to be minimized.  For maximized objectives, the easiest option is to negate the value.  When you call `define.problem` within OpenMORDM, you will also want to include the `maximize` argument to ensure OpenMORDM handles your maximized objectives correctly.  Any non-zero constraint value is considered a constraint violation.  Additionally, smaller constraint values are considered "better" than larger constraint values (ignoring sign).

For example, in the following we will use an environmental test problem called the Lake Problem.  Details of this problem can be found in our paper:

> Hadka, D., J. Herman, P. Reed, and K. Keller.  "An Open Source Framework for Many-Objective Robust Decision Making."  Accepted to Environmental Modelling & Software.  DOI: 10.1016/j.envsoft.2015.07.014

The Lake Problem models a hypothetical town situated near a lake.  The lake provides tourism and recreation activities for the town, and thus the town's inhabitants wish to maintain the quality of the lake.  However, industrial activities and farming release pollutants into the lake.  The goal of this exercise is to determine an acceptable level of pollution that can be released without polluting the lake.  We will have to balance the desire for increased economic activity (which increases pollution) with the aversion to polluting the lake.  A diagram of this system is shown below.

![Lake Problem Image](https://github.com/dhadka/OpenMORDM/blob/wiki_images/images/lakeProblemWithUncertainties.png)

This system is driven by five parameters.  `mean` and `stdev` control the amount of naturally-occurring pollution that enters the lake.  This type of pollution can not be controlled.  `b` and `q` control how quickly the lake can remove pollution through various natural processes.  `delta` specifies the discount rate for valuing the economic benefit in future years.  

The R model for the Lake Problem is shown below. The argument `decisions` will reflect the level of allowed pollution.  `decisions` will be a vector with 100 values, specifying the allowed pollution for each year in the 100 year simulation.  The remaining arguments will remain fixed for this exercise.

    lake.eval <- function(decisions, samples=100, days=100, b=0.42, q=2, mean=0.02,
                          stdev=0.001, delta=0.98, alpha=0.4, beta=0.08,
                          reliability.threshold=0.9, inertia.threshold=-0.02) {
        pcrit <- uniroot(function(y) y^q/(1+y^q) - b*y, c(0.01, 1.5))$root
        X <- rep(0, days)
        objs <- rep(0, 4)
   
        for (i in 1:samples) {
            X[1] <- 0
            natural.pollution <- rlnorm(days,
                                        log(mean^2/sqrt(stdev^2 + mean^2)),
                                        sqrt(log(1+stdev^2/mean^2)))
       
            for (t in 2:days) {
                X[t] <- (1-b)*X[t-1] + X[t-1]^q/(q+X[t-1]^q) + decisions[t] + natural.pollution[t]
            }
       
            objs[1] <- objs[1] + max(X) / samples
            objs[4] <- objs[4] - sum(X < pcrit) / (samples*days)
        }
   
        objs[2] <- -sum(alpha*decisions*delta^(1:days))
        objs[3] <- -sum(diff(decisions) > inertia.threshold) / (days-1)
   
        list(objectives=objs, constraints=max(reliability.threshold+objs[4], 0))
    }

The Lake Problem has four objectives and one constraint.  The four objectives measure the amount of pollution (phosphorus) in the lake, the economic benefit gained from polluting the lake, a restriction on how significant the pollution control strategy can change from year-to-year (inertia), and the probability that the lake becomes irreversibly polluted (reliability).  The constraint requires that that lake must remain unpolluted for at least 90% of the time periods in each simulation.

The goal of this exercise is to find the optimal set of decisions that will minimize the pollution in the lake, maximize economic benefit, minimize the need for policy changes (inertia), and maximize the reliability.  The optimal decisions depends on the system properties, primarily `b`, `q`, `mean`, `stdev`, and `delta`.  In real-world scenarios, the values for these properties might not be known.  In this case, we have estimated what the value should be.  However, since we are not 100% certain that our estimates are correct, we say these parameters have well-characterized uncertainty.  Later, we will discuss how to handle situations where the parameters or their distributions are not well-defined or cannot be reliably estimated, called "deep uncertainty".

We can test this function by passing in example inputs.  For example, what happens if we allow a pollution level of `0.1` every year:

    lake.eval(rep(0.1, 100))

    $objectives
    [1]  1.679454 -1.700066 -1.000000 -0.140000

    $constraints
    [1] 0.76

### Connecting the Model to OpenMORDM

Models are connected to OpenMORDM using the `define.problem` function.  To see the documentation for this function, run `?define.problem` within R.  The first four arguments to `define.problem` is the function (either an R function or the command line to invoke the executable) and the number of inputs, outputs, and constraints, respectively.

    library(OpenMORDM)

    nvars <- 100
    nobjs <- 4
    nconstrs <- 1

    problem <- define.problem(lake.eval, nvars, nobjs, nconstrs,
        bounds=matrix(rep(range(0, 0.1), nvars), nrow=2),
        names=c("Phosphorus in Lake", "Economic Benefit", "Inertia", "Reliability"),
        maximize=c("Economic Benefit", "Inertia", "Reliability"),
        epsilons=c(0.0001,0.0001,0.000001,0.000001))

The Lake Problem defines 100 inputs, each ranging from 0 to 0.1.  These inputs define pollution control strategies, or the amount of acceptable pollution for a given year.    Please refer to the paper cited above for additional details.

We also include several additional arguments.  `names` provides a list of names for the objectives.  These names are used later when generating plots.  `maximize` indicates which objectives are maximized.  By default, OpenMORDM assumes all objectives are minimized unless specified by this argument.  `epsilons` specifies the resolution of solutions for each objective.  OpenMORDM automatically ignores solutions whose differences are less than the specified resolution.  This avoids enumerating a potentially infinite number of solutions.  Larger epsilons will result in fewer solutions, and vice versa.

### Non-R Models

OpenMORDM also accepts models from any other programming language so long as the models can be executed via the command line.  OpenMORDM uses a simple communication protocol for passing the model inputs to the executable and reading the model outputs/constraints.  After starting the program, OpenMORDM writes the model inputs on a single line to the program's standard input stream.  The inputs are separated by spaces.  Similarly, when the program finishes evaluating the model, the objectives and constraints are written to the program's standard output and separated by spaces.  This process repeats until OpenMORDM writes an empty line, indicating the program can safely terminate.  A Python example of the Rosenbrock function is shown below:

    from sys import *
    import numpy as np

    while True:
        # Read the next line from standard input
        line = raw_input()

        # Stop if OpenMORDM is finished
        if line == "":
            break

        # Parse the decision variables from the input
        x = np.array(map(float, line.split()))

        # Evaluate the Rosenbrock problem
        objs = sum(100.0*(x[1:]-x[:-1]**2.0)**2.0 + (1-x[:-1])**2.0)

        # Print objectives to standard output, flush to write immediately
        print " ".join(["%0.17f" % obj for obj in np.nditer(objs)])
        stdout.flush()

Note that after writing the objectives/constraints to the standard output, the program should flush the output stream to ensure the values are written immediately.  Otherwise, the values may be buffered and the programs will stall.

**Next: [Optimizing a Model](Optimizing a Model)**