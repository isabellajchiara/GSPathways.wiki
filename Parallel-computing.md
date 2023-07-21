The software will use parallel computing when the `--nCores` parameter is set to a value greater than 1.

## Methods of parallel computing implementation
Parallelism was implemented in two ways: **Model parallelism** and **Replica parallelism**. 
The method used depends on the prediction model chosen and its value for the variable `modelParallelism`, defined in `ModelVariables.R`.

### Model parallelism 
Used when `modelParallelism = TRUE`.

The bottleneck of a simulation is training the prediction model, as it takes more than 90% of the execution time. Therefore, speeding up model training greatly speeds up the simulations.

In this method, the prediction model is trained in parallel. It is useful when the model takes a long time to train and has a good parallel implementation.

This option is only available for models that have support for parallelism on this software(currently, only random forest). 

For help implementing model parallelism, refer to the [Implementing parallelism to a model](#implementing-parallelism-to-a-model) section.

### Replica parallelism
Used when `modelParallelism = FALSE`.
In this method, replicas are processed in parallel between each other. For example, if the number of cores is set to 10, replicas will be processed in batches of 10, as the following image shows.

![parallelRepChart drawio](https://github.com/isabellajchiara/MultipleCycles/assets/54919459/6bed7b76-3695-4592-9a6e-804113b3a1a6)

By default, replica parallelism is available for every training model of the software except for ANNs, which use GPUs.

## Implementing parallelism to a model
When a model takes long to train, it is recommended to implement model parallelism to it, since this method has a great potential of speeding the execution up.

In order to do this, the function that trains the model should have a parallel implementation. For example, the random forest model is trained with the following function:
```R
rf_fit = train(ID1 ~ ., 
               data = trainingset, 
               method = 'rf', # 'rf stands for random forest'
)
```

This function also has support for parallel random forest, which is applied when `'rf'` is changed to `'parRF'`. But if only this change is done, the model will still run sequentially, because we did not make other cores available for R to do parallel computing. 
This can be done with some functions of the `doParallel` package in the following way:

```R
cl <- makePSOCKcluster(10)
registerDoParallel(cl)
```
The first line stores a cluster of 10 cores in the variable `cl`. 
The second line, roughly speaking, activates this cluster, making the 10 cores available for R.

After these commands, the `train` function with `parRF` method will run in parallel with 10 cores. This basically splits the trees to be trained between the 10 cores. 

Once the model is trained, the cluster should be stopped.
```R
stopCluster(cl)
```

For the complete implementation of the random forest model with support to parallel computing, refer to [models/rf_RD.R](https://github.com/isabellajchiara/MultipleCycles/blob/main/models/RF_RD.R).