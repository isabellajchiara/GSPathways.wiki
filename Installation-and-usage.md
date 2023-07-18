## Installation
First, install all dependencies. This can be done running:
```shell
$ Rscript InstallDependencies.R
```

Alternatively, you can run this script from an interactive R session:
```shell
$ R
...
> source('InstallDependencies.R')
```

If any package is missing, you can install it manually in an interactive session with the `install.packages` function. Example:

```shell
$ R
...
> install.packages( c("AlphaSimR", "argparse") )
```

## Usage
To start a simulation, run the `RunSims.R` script.
```shell
$ Rscript RunSims.R
```
Then, select the options you wish in the interactive session and run the simulations.

You can also use **command line arguments** when interaction with an interface is not possible or wanted. They are usually used when the code is run by a script. A common usage of them is when running the software on a cluster using the `sbatch` command. 
The argument `-ni` should be used to activate this mode.
Usage example:
```shell    
$ Rscript RunSims.R -ni --model rf --nCores 10
```
In this command, the parameters mean:
- `-ni`: skip interactive menu in the beginning.
- `--model rf`: use random forest prediction model.
- `--nCores 10`: run software in 10 cores.

Non-specified parameters are set to their default values. Default values are set in `ParameterSettings.R` file.

For help with other parameters use the `-h` option
```shell
$ Rscript RunSims.R -h
```
