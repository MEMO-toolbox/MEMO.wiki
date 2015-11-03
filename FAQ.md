1. How to set up a MEMO model?
 * Basics
    * `M.mixture.type` - String for the type of distribution of the mixture.
    * `M.label.x ` - String for the label of the x axis in plots.
    * `M.label.y` - String for the label of the y axis in plots.
 * Experimental conditions
    * `M.experiment(i).name` - String describing the experimental condition i.
    * `M.experiment(i).size` - Number of mixture components in experimental condition i.
    * `M.experiment(i).w` - Cell array of symbolic variables for the fraction of the individual mixture    components.
    * `M.experiment(i).mu` - Cell array of parameter µ of the individual mixture components or function of input and symbolic variables. 
    * `M.experiment(i).sigma` - Cell array of parameter µ of the individual mixture components. 
 * Input dependency (optional)
    * `M.experiment(i).cond.y` - Input value for experimental condition i.
    * `M.experiment(i).cond.e` - Symbolic variable for measurement error.
    * `M.experiment(i).cond.sigma` - Sigma of the distribution of log-normally distributed measurement error.
    * `M.experiment(i).cond.param` - Cell array of symbolic variables contained in input dependency.
 * Data
    * `D{i}.name` - String for the name of dataset of experimental condition i.
    * `D{i}.description` - String for description of the dataset.
    * `D{i}.data.uncensored` - Column vector of uncensored / interval censored measurement values in this dataset.
    * `D{i}.data.censored` - Column vector of right censored measurement values in this dataset.
    * `D{i}.observation_interval` - Value of inter observation time / censoring interval.

2. What are the most important functions of MEMO?
 * `getMixtureModel.m` - Function compiling a symbolically defined MEMO model.
 * `logLikelihoodMMc.m` -  Function computing the likelihood of the data given a set of parameters for models     that do not specify the distribution of censoring times for right censored data.
 * `logLikelihoodMM.m` - Function computing the likelihood of the data given a set of parameters for models that specify the distribution of censoring times for right censored data.
 * `performModelSelection.m` - Function selecting the optimal model in terms of the number of subpopulations of the different experimental conditions.

For detailed documentation please see Supplementary Material for 'MEMO - Multi-experiment mixture model analysis
of censored data' and [Implementation Information] (https://github.com/MEMO-toolbox/MEMO/blob/master/doc/MEMO_Implementation_Info.pdf).