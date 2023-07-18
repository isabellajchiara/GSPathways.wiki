## Files and directories
The main files and directories are:
- `RunSims.R`: File executed to run simulations. Parses parameters, runs simulations and writes output results.
- `SimplifiedBreedingCyclePipeline.R`: Implementation of the simulations. Returns a list of 5 results matrices, stored in `ret`.
- `FunctionsLibrary.R`: Defines functions that do repetitive tasks in the simulations.
- `ModelVariables.R`: Defines variables specific to each training model.
- `InterfaceLibrary.R`: Library for the menu (`interactiveMenu()`) displayed at the start of simulations.
- `create_virtualenv.sh`: Shell script that creates a python virtual environment and installs keras and tensorflow in it.
- `models/`: Directory with implementations of all models used.
- `data/`: Directory with input data for the simulations

## How simulations work
Simulations are run by the `RunSims.R` script. It can be divided in three main steps:
1. Parsing arguments and setting parameters
2. Running simulations
3. Writing results

### Parsing arguments and setting parameters
Here is where the scenario for the simulation is defined, and it can be done in two ways: **command line arguments** or **interactive menu**.

- `parseArgs()` parses **command line arguments** and stores them in the `args` variable.
- `args$<longName>` has the value of `longName` argument. Example: `args$nReps` stores the value of `--nReps` argument.
- `interactive_menu()` runs the **interactive menu**.

### Running the simulations
In this step, the simulations are run and their outputs are collected. The replicas can be simulated **sequentially** or **in parallel**

- The replicas are simulated **sequentially** when the `nCores = 1`. They will also be run sequentially when the parallelism is implemented for the model. This means the replicas will be run sequentially but the model will be run in parallel.
- In all other cases, replicas will be run in **parallel**.

In both alternatives, the simulation outputs a list of results of a simulation. These results are then put together in single matrices by the function `bindSimResults(res)`

### Writing results
Finally, the ouput directory is created and the output data files are stored in it.

## Parallel execution
This code has 2 different implementations of parallelism.

1. **Model parallelism**: In this method, the model is trained in parallel. Useful when the model takes long to train. This option is chosen when the used model was implemented with the option of parallelism.
2. **Replica parallelism**: In this method, the replicas will be processed in parallel. This implementation is used when the used model has no support for parallelism.

### Advantages and disadvantages
- Model parallelism advantages:
    - Great speedup potential
- Model parallelism disadvantages:
    - Specific implementation for each model.
    - Some models can't be run in parallel.
- Replica parallelism advantages:
    - Can be applied to any model
- Replica parallelism disadvantages:
    - Speedup is limited to number of replicas.
    - Uses great amount of memory
