## Parallel execution
Parallelism was implemented in two ways: Model parallelism and Replica parallelism.

1. **Model parallelism**: In this method, the model is trained in parallel. Useful when the model takes long to train. This option is chosen when the used model was implemented with the option of parallelism.
2. **Replica parallelism**: In this method, the replicas will be processed in parallel. This implementation is used when the used model has no support for parallelism.