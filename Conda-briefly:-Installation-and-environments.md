# Installation instructions 

## Contents

### [1. Anaconda installation](#Anaconda)

### [2. Setting up an **environment** ](#TermMac)

<a name="Anaconda"></a>
## 1. Anaconda installation
### Anaconda is the most convenient way to start and use python for scientists.

### [Click and install the "Python 3.7 version"](https://www.anaconda.com/distribution/#download-section)

<a name="Env"></a>
## 2. Setting up an environment

- You will make use of **python packages** in your analysis workflow.
- Most python packages are made using other python packages :) And they depend on certain versions of these packages (called **Dependencies**, check the figure below).
- Different computers might have different versions of certain packages and even different versions of Python installed.(2.7 or 3.7, for example)
    - Thus, your analysis workflow might **fail in a different computer** (figure below).
    - Or, two packages ,might have different dependencies and thus might fail in one computer.
- To overcome this we can organize packages into **ENVIRONMENTS** which are basically isolated folders in your computer. In an environment you can install the required dependencies of each program separately so they don't mix.

Now that we learned about environments, let's get going with the rest. 

<a name="TermMac"></a>
### Setting up an enviornment using the terminal: Mac OS X (or windows anaconda terminal)

Open up **"Terminal"** (You can search for it in the searchbar). Let's see if conda is installed by writing the following command:

*$conda*

press Enter and just after your typed command you will see: 

*'''
usage: conda [-h] [-V] command ...
conda is a tool for managing and deploying applications, environments and packages.
Options:
'''*

This means that you have successfully installed conda.

Now you will type things in the terminal in order to create a new environment and install the required packages in it. Follow the instructions [here](https://github.com/bgur123/PyStim/wiki/Installing-PyStim).