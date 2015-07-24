In the previous section, we optimized the Lake Problem under well-characterized uncertainty.  That is to say we were able to make an educated guess or reasonably estimate the model parameters.  In many situations, estimating the model parameters is not possible.  This is called "deep uncertainty".

In MORDM, we can model deep uncertainty by defining additional distributions on the model parameters.  For the Lake Problem, we identify five deeply-uncertain variables: `b`, `q`, `mean`, `sigma`, and `delta`.  `b` and `q` correspond to the removal of pollution from the lake due to natural processes, `mean` and `sigma` control the inflow of naturally-occurring pollution into the lake, and `delta` is our discounting factor.

    param_names <- c("b", "q", "mean", "sigma", "delta")
    baseline_SOW <- c(0.42, 2, 0.02, 0.0017, 0.98)

When we optimized the Lake Problem under well-characterized uncertainty, we used baseline values for these five parameters.  If it turns out our baseline values were incorrect in the future, then our predictions based on the model will be incorrect.  For the Lake Problem, this means we may end up over-polluting the lake and rendering it inhospitable.  We would like to provide better advice, and therefore want to determine how robust our pollution control strategy is to such uncertainties.  To do so, we will define lower and upper bounds based on what is feasible:

    param_bounds <- matrix(c(
        c(0.1, 0.45),
        c(2, 4.5),
        c(0.01, 0.05),
        c(0.001, 0.005),
        c(0.93, 0.99)), nrow=2)

Next, we generate 1000 hypothetical futures, called states of the world (SOWs), within these new bounds.  These hypothetical states of the world may not actually occur in reality, but we can attempt to find pollution control strategies that work well across all of these states of the world.  If we can do so, then our policy will be robust regardless of the future conditions.  We use a Latin hypercube sampling (LHS) to generate the states of the world

    nsamples <- 1000
    SOWS <- randomLHS(nsamples, length(param_names))
    SOWS <- t(apply(SOWS, 1, function(x) x*diff(param_bounds)+param_bounds[1,]))
    colnames(SOWS) <- param_names

Next, we instantiate a version of the Lake Problem model using these parameters.  The `lake.exe` is designed to accept these parameters as command-line arguments.

    model_calls <- do.call(sprintf, c(list("./lake.exe -b %f -q %f -m %f -s %f -d %f"),
        lapply(1:ncol(SOWS), function(i) SOWS[,i])))

    models <- lapply(model_calls, function(command) {
        define.problem(command, nvars, nobjs, nconstrs,
            bounds=matrix(rep(range(0, 0.1), nvars), nrow=2),
            names=c("Phosphorus in Lake", "Economic Benefit", "Inertia", "Reliability"),
            maximize=c("Economic Benefit", "Inertia","Reliability"))
    })

While the two commands above are a bit complex, they are simply calling `define.problem` on each state of the world.

Next, we take our Pareto set of solutions we generated in the previous section and see how well they perform in the future states of the world.  The following command takes each solution in the Pareto set and runs it against each state of the world:

    uncertainty.samples <- mordm.sample.uncertainties(data, nsamples, models)

When we run each solution against the states of the world, we expect that the performance objectives will change given the new model parameters.  There are different ways to measure how significantly a solution is affected by these changes.  One such way, which we call "Regret Type 1" is to measure the deviation in performance within each state of the world against the performance of the baseline solution (under well-characterized uncertainty).  Larger deviations indicate we may regret our policy choice if it performs differently than what we expect.  Another measure, called "Satisfying Type 1", looks at the percentage of states of the world where some criteria is satisfied.  This criteria can be anything, and for this exercise, we want to ensure the reliability is > 75% (the lake becomes overpolluted in fewer than 15% of the simulations) and our economic benefit is > 0.2.  We encode these criteria with the function `function(x) sum(abs(x$constrs)) == 0 && x$objs["Economic Benefit"]>0.1`.  We can compute these robustness measures as follows:

    robustness <- mordm.evaluate.uncertainties(uncertainty.samples,
        function(x) sum(abs(x$constrs)) == 0 && x$objs[2]>0.1,
        SOWS,
        baseline_SOW)

    mordm.plot(data, color=robustness[,"Regret Type I"], palette=palette)
    mordm.plot(data, color=robustness[,"Satisficing Type I"], palette=palette)

Like before, the color green indicates better robustness to the deep uncertainties.  You may notice that the two robustness measures produce different results.  How we define robustness can produce dramatically different results, and we must always consider the consequences of our experimental design.  However, OpenMORDM lets us compare different robustness measures so we can become better informed.

![Deep Uncertainty Plot](https://github.com/dhadka/OpenMORDM/blob/wiki_images/images/DeepUncertaintyParetoSet.png)

**Next: [Identifying Vulnerabilities](Identifying Vulnerabilities)**