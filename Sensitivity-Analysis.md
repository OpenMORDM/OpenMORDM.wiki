Sensitivity analysis investigates how uncertainty in the output of a model, sometimes called the response, can be apportioned to changes in each of the model's inputs.  Sensitivity analysis techniques come in many flavors.  OpenMORDM includes an implementation of the recently-introduced Estimation of Borgonovo's Delta Moment Independent Measure introduced in:

> Plischke, Borgonovo, Smith: "Global sensitivity measures from given data", European Journal of Operational Research 226(3):536-550, 2013.

Unlike many sensitivity analysis algorithms that require specific sampling strategies, this algorithm works on any dataset.  Having well-distributed samples is important, but the algorithm still remains effective on arbitrary data.

For example, computing the sensitivities of the Iris flower data to the species category (the response) produces the figure below.  The height of the bar indicates the corresponding attribute has more influence in deciding the species.  We observe that Pedal.Length and Pedal.Width are the most important attributes.

![Sensitivities Plot](https://github.com/dhadka/OpenMORDM/blob/wiki_images/images/sensitivites.png)

**Next: [Patient Rule Induction Method (PRIM)](PRIM)**