### Dependencies

Assuming that the working directory is the root of this repository, a quick way to install all the Python dependencies is by running
```
python -m pip install dependencies/requirements-workflow.txt
```

A quick way to install all the R dependencies is by running
```
Rscript --vanilla dependencies/install-libraries-app.r
```

The binary dependencies are as follows:
1. _ClusterOne (for module detection)_ 
   1. Download the JAR file from the [website of Paccanaro Lab](https://paccanarolab.org/static_content/clusterone/cluster_one-1.0.jar), or build it from its [source](https://github.com/ntamas/cl1).
   1. Save the JAR file in the directory `prepare_data/workflow/scripts/module_detection`.

1. _LazyFox (for module detection)_ 
   1. Compile the binary from its [source](https://github.com/TimGarrels/LazyFox).
   1. Save the compiled binary in the directory `prepare_data/workflow/scripts/module_detection`.
