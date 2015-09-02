# MEMO - Multi-experiment mixture MOdeling
![MEMO](https://github.com/E-M-Geissen/MEMO/blob/master/figs/MEMO_v3.png)

A Matlab Toolbox for multi-experiment mixture model analysis of censored data.

## Features
MEMO is an easy to use software toolbox for the statistical analysis of uncensored and censored single cell data. It can deal with a variety of data types. The subpopulation structure and statistical properties of heterogeneous
cell populations are assessed by the application of maximum likelihood inference and hypothesis testing to mixture models. MEMOs key features are
* support of uncensored, interval and right censored data,
* symbolic definition and compilation of the mixture models,
* support of normal, log-normal, gamma and Johnson-SU distributions, 
* integration and simultaneous analysis of multiple experimental conditions,
* multi-start local optimization using gradient information,
* automated backward model selection,
* identifiability and uncertainty analysis using profile likelihoods and Markov chain Monte Carlo methods.

## Requirements
MEMO is a software package for MATLAB. To exploit its functionality the [Optimization Toolbox](http://www.mathworks.com/products/optimization/), the [Symbolic Math Toolbox](http://www.mathworks.com/products/symbolic/) and the [Statistics and Machine Learning Toolbox] (http://www.mathworks.com/products/statistics/) are required. For parameter estimation the MATLAB toolbox [PESTO] (http://www.helmholtz-muenchen.de/icb/research/groups/data-driven-computational-modelling/staff/ma/2519/index.html) is required. For MCMC sampling the MATLAB toolbox [DRAM] (http://helios.fmi.fi/~lainema/mcmc/) is required.