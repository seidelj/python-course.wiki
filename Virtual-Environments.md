This guide was created using the Conda documentation [here](https://docs.conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html).

## Introduction

Software evolves over time and as a result code you wrote last year might not work using today's software -- packages get updates, python runtimes change. When working on a project that will take year to complete, it is a good idea to create a virtual environment specific to the project.  



## List environments

```
conda env list
```

## Creating an environment

To create an environment with a specific version of Python

```
conda create -n myenv python=3.8
```

## Activating an environment

```
conda activate myenv
```

## Deactivate an envirnonment

```
conda deactivate
```

## Determining your current environment

You command prompt should display the name of your environment, for example

```
(base) $
```

If you don't see that enter the command.

```
conda info --envs
```

## View install packages

To view a list of packages installed to the current environment, run the command.

```
conda list
```
## Exporting the environment.yml file

If you want to share your environment you can use the following command to create a .yml file that will contain all of the required packages and versions.

```
conda activate myenv
conda env export > environment.yml
```

## Creating an environment from .yml file

```
conda env create -f environment.yml
```

## Removing an environment

```
conda remove --name myenv --all
```