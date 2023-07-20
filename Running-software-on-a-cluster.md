Simulations can take long times to execute. For this reason, they are preferrably run with **parallel computing**, and a cluster is a good environment for this.

A cluster is a set of computers (nodes), each with an amount of CPUs (cores). As clusters have many users, its resources are controlled by **slurm**, a workload manager software. 

Before running any program in the cluster, the user must first request for resources, such as number of CPUs, time and memory to slurm. This can be done in two ways: **interactive** or **non-interactive**.

## Interactive mode

In this mode, when the resources are allocated, the user is allowed to interact with an interface to use them.

Resource allocations are made with the `salloc` command. 

```shell 
$ salloc --account=def-haricots --time=01:00:00 --mem=50G --ntasks=16 --nodes=1
```
This command allocates 16 cores in 1 node and 50GB of memory for 1 hour. After that, `slurm` will take some time to find the requested resources and grant them for the user. Once this is done, the user can interact with the terminal and run programs as needed.

**Note**: Our simulations are usually run in one node. Otherwise, we would need to specify a big amount of memory per cpu and the job would take longer to be allocated.

## Non-interactive mode
In this mode, the user submits the job to slurm and all the command line outputs are redirected to a file.

`script.sh` 
```shell
#! /bin/bash
#SBATCH --account=def-haricots
#SBATCH --time=01:00:00
#SBATCH --mem=50G
#SBATCH --ntasks=16
#SBATCH --nodes=1

Rscript RunSims.R -ni --nCores 16
```
This command allocates 16 cores in 1 node and 50GB of memory for 1 hour. Note that the resources are requested in a similar way than the `salloc` command, but this time they are inside the script.

The script is submitted to the cluster with `sbatch`:
```shell
$ sbatch script.sh
```

## GPUs and the ANN model
When using the **Advanced Neural Networks** prediction model, you should also specify the use of GPUs for the cluster, otherwise the software will take many hours to run. This can be done in the following way:

```shell
#! /bin/bash
#SBATCH --account=def-haricots
#SBATCH --time=01:00:00
#SBATCH --mem=50G
#SBATCH --nodes=1
#SBATCH --gpus-per-node=1
```

## Useful resource allocation parameters
When using `sbatch` and `salloc`, these are some of the most used options for resource allocation.
- `--time` (mandatory): specifies time to be allocated. Example: allocate 1 day and 12 hours with `--time=1-12:00:00`
- `--mem` (highly reccommended): specifies memory to be allocated for job. Example: allocate 10GB of memory with `--mem=10G`
- `--ntasks` (optional): specifies amount of cpus to be allocated. Example: allocate 16 cores with `--ntasks=16`
- `--nodes` (optional): specifies amount of nodes to be allocated. Example: to specify that all cores allocated should be of the same node, use `--nodes=1` 
- `--gpus-per-node` (optional): specifies amount of gpus to be allocated per node. Should be used with ANN model. Example: To allocate one gpu, use `--gpus-per-node=1`
- `--account` (optional): only necessary when user has more than one account. Example: for VHV lab, you specify `--account=def-haricots`


## Useful commands
These are some of the most frequently used `slurm` commands:
- `salloc`: allocates machines in the cluster in interactive mode.
- `sbatch`: submits an sbatch script to the cluster.
- `sq`: lists all of the jobs you submitted. Useful for getting **job ids** used by other commands.
- `scancel`: cancels a specific job submitted with `sbatch`. Usage: `scancel <job_id>`.
- `seff`: after a job is finished, this command shows you the time and memory used by the job. Usage: `seff <job_id>`

For more information about allocating resources and sbatch/salloc options, refer to the [Alliance Canada wiki](https://docs.alliancecan.ca/wiki/Running_jobs#Use_sbatch_to_submit_jobs) and the [sbatch](https://slurm.schedmd.com/sbatch.html) and [salloc](https://slurm.schedmd.com/salloc.html) documentations.

For more information about the cluster, visit the how-to guides in the [Digital Research Alliance of Canada documentation](https://docs.alliancecan.ca/wiki/Technical_documentation).
