Welcome to the MultipleCycles wiki!

Some of the topics covered here include
- How to install and run the software;
- What is the structure of the software;
- How parallel computing is used;
- How to run the software on a cluster;
- How to include parallel computing support for a prediction model.

## Information about the software
This software currently uses R 4.3.1.

The main package used is `AlphaSimR` 1.4.2, which defines functions for self and cross-pollinations, selection and other useful tools for breeding simulations.

Parallel computing in CPUs was implemented with `doParallel` 1.0.17 and is used by Random forest, Support Vector Machine and Ridge Regression BLUP models. To understand how parallel computing in CPUs was implemented, refer to the [parallel computing](https://github.com/isabellajchiara/MultipleCycles/wiki/Parallel-computing) wiki page.

Parallel computing in GPUs is automatically used by `tensorflow` and `keras` packages in the ANNs model.