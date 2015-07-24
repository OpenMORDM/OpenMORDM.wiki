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

OpenMORDM also accepts models from any other programming language so long as the models can be executed via the command line.  OpenMORDM uses a simple communication protocol for passing the model inputs to the executable and reading the model outputs/constraints.  After starting the program, OpenMORDM writes the model inputs on a single line to the program's standard input stream.  The inputs are separated by spaces.  Similarly, when the program finishes evaluating the model, the objectives and constraints are written to the program's standard output and separated by spaces.  This process repeats until OpenMORDM writes an empty line, indicating the program can safely terminate.  A Python example of the Rosenbrock function is shown below:

    from sys import *

    while True:
        # Read the next line from standard input
        line = raw_input()

        # Stop if OpenMORDM is finished
        if line == "":
            break

        # Parse the decision variables from the input
        x = map(float, line.split())

        # Evaluate the Rosenbrock problem
        objs = sum(100.0*(x[1:]-x[:-1]**2.0)**2.0 + (1-x[:-1])**2.0)

        # Print objectives to standard output, flush to write immediately
        print " ".join(["%0.17f" % obj for obj in objs])
        stdout.flush()

Note that after writing the objectives/constraints to the standard output, the program should flush the output stream to ensure the values are written immediately.  Otherwise, the values may be buffered and the programs will stall.

### Connecting the Model to OpenMORDM

Models are connected to OpenMORDM using the `define.problem` function.  To see the documentation for this function, run `?define.problem` within R.  For this exercise, we will use the Rosenbrock function.  There are two decision variables with the bounds `[-100, 100]`.

    library(OpenMORDM)

    rosenbrock <- function(x) {
        n <- length(x)
        as.vector(sum(100*(x[2:n]-x[1:(n-1)]^2)^2 + (x[1:(n-1)]-1)^2))
    }

    problem <- define.problem(rosenbrock, 2, 1, 0,
	    bounds=matrix(c(-100, 100, -100, 100), ncol=2))

