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

OpenMORDM currently supports models in two forms: an R function or a compiled executable.  If using an R function, the function should be of the form:

    model <- function(x) {
        # evaluate the model
        return(c(obj1, obj2, obj3, constr1, constr2))
    }

where `x` is a vector of model inputs (decision variables), and the function returns a vector containing the objectives and constraints.  Alternatively, the function can also return a list separating the objectives and constraints:

    return(list(objectives=c(obj1, obj2, obj3), constraints=(constr1, constr2)))

For example, here is an implementation of the [Rosenbrock function](https://en.wikipedia.org/wiki/Rosenbrock_function):

    rosenbrock <- function(x) {
        n <- length(x)
        as.vector(sum(100*(x[2:n]-x[1:(n-1)]^2)^2 + (x[1:(n-1)]-1)^2))
    }

Note that all objectives are to be minimized.  For maximized objectives, the easiest option is to negate the value.  When you call `define.problem` within OpenMORDM, you will also want to include the `maximize` argument to ensure OpenMORDM handles your maximized objectives correctly.  Any non-zero constraint value is considered a constraint violation.  Additionally, smaller constraint values are considered "better" than larger constraint values (ignoring sign).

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

### Connecting the Model to OpenMORDM

Models are connected to OpenMORDM using the `define.problem` function.  To see the documentation for this function, run `?define.problem` within R.  For this exercise, we will use the Rosenbrock function written in Python.  The first four arguments to `define.problem` is the function (in this case, the command to start the Python program) and the number of inputs, outputs, and constraints, respectively.  We additionally specify the lower and upper bounds of each input.  In this case, the bounds for each input are `[-100, 100]`.

    library(OpenMORDM)

    problem <- define.problem("python rosenbrock.py", 2, 1, 0,
	    bounds=matrix(c(-100, 100, -100, 100), ncol=2))

This assumes that you have installed Python on your computer and that `rosenbrock.py` is located in the current working directory for R.  Run the R command `getwd()` to determine the current working directory.

### Testing the Model

If you have [installed the Borg MOEA](Installing Optional Features), you can attempt to optimize this function with the following command:

    result <- borg.optimize(problem, 10000)

The output from this call should appear similar to:

    Running command: borg.exe -n 10000 -v 2 -o 1 -c 0 -l -100,-100 -u 100,100 -e 0.01 python rosenbrock.py
    # BORG version: 1.8
    # Current time: Fri Jul 24 10:33:56 2015
    # Problem: python rosenbrock.py
    # Number of variables: 2
    # Number of objectives: 1
    # Number of constraints: 0
    # Lower bounds: -100 -100
    # Upper bounds: 100 100
    # Epsilons: 0.01
    # Directions: 0
    # Constraint mode: E
    # Seed: (time)
    1.0014853186230686 1.0029857722109079 2.22288678181e-006
    #
    # Finished

The line `1.0014853186230686 1.0029857722109079 2.22288678181e-006` shows the two decision variables and the objective value.  This is near the true optimum of `[1,1]` with an objective value of `0`.

### Handling Multiple Objectives

The Rosenbrock function has a single-objective, but to take full advantage of MORDM the model should ideally have two or more objectives.  To demonstrate this, we will use an environmental model called the Lake Problem.  Details on the Lake Problem can be found in the following journal article:

> Hadka, D., J. Herman, P. Reed, and K. Keller.  "An Open Source Framework for Many-Objective Robust Decision Making."  Accepted to Environmental Modelling & Software.  DOI: 10.1016/j.envsoft.2015.07.014

To use the Lake Problem, we must first compile the executable, `lake.exe`.  First, download the [Lake Problem source code](https://github.com/dhadka/OpenMORDM/releases/download/1.0/LakeProblem.zip).  Extract the ZIP file and run `make`.  This will compile the executable `lake.exe`.  We recommend copying `lake.exe` to your current working directory in R.

Within R, we can configure OpenMORDM for the Lake Problem as follows:

    nvars <- 100
    nobjs <- 4
    nconstrs <- 1

    problem <- define.problem("./lake.exe", nvars, nobjs, nconstrs,
        bounds=matrix(rep(range(0, 0.1), nvars), nrow=2),
        names=c("Phosphorus in Lake", "Economic Benefit", "Inertia", "Reliability"),
        maximize=c("Economic Benefit", "Inertia", "Reliability"),
        epsilons=c(0.0001,0.0001,0.000001,0.000001))

The Lake Problem defines 100 inputs, each ranging from 0 to 0.1.  These inputs define pollution control strategies, or the amount of acceptable pollution for a given year.  Thus, we are considered a 100 year timeframe.  The four objectives measure the amount of pollution (phosphorus) in the lake, the economic benefit gained from polluting the lake, a restriction on how significant the pollution control strategy can change from year-to-year (inertia), and the probability that the lake becomes irreversibly polluted (reliability).  Please refer to the paper cited above for additional details.

We also include several additional arguments.  `names` provides a list of names for the objectives.  These names are used later when generating plots.  `maximize` indicates which objectives are maximized.  By default, OpenMORDM assumes all objectives are minimized unless specified by this argument.  `epsilons` specifies the resolution of solutions for each objective.  OpenMORDM automatically ignores solutions whose differences are less than the specified resolution.  This avoids enumerating a potentially infinite number of solutions.  Larger epsilons will result in fewer solutions, and vice versa.

**Next: [Optimizing a Model](Optimizing a Model)**