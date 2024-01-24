# Installing PyStim

After installing conda, you use the terminal in order to create a new environment and install the required packages in it. 
There are two ways of installing it:
1. Using the provided .yml file
2. Manually installing the required packages

## using the provided .yml file

Use the .yml file provided in the repository: [PyStim-environment.yml](https://github.com/bgur123/PyStim/blob/main/environment/PyStim-environment.yml). Just type this in the terminal: 
`conda env create -f environment.yml`

## Manually installing the packages

Open the terminal.
* `conda create -n PyStim`

This will create a new environment named "PyStim (name is determined with whatever follows the '-n' within that line of code). We now created the environment but we're not inside yet so let's go in this environment by  typing:

* `conda activate PyStim`

Are we in? We can check it by looking at the leftmost part of the command line. It should show `(PyStim)`.

Now let's install the required packages (using the format `conda install PACKAGE-NAME`):
* First install the Python version suggested by PsychoPy and the PscyhoPy package using pip following the instructions [here](https://www.psychopy.org/download.html#pip-install).
* Then install the following packages
* [numpy](https://numpy.org/install/)
* [scipy](https://scipy.org/install/#installing-via-conda)
* [pickle](https://anaconda.org/conda-forge/pickle5)
* [h5py](https://anaconda.org/anaconda/h5py)
* [PyDAQmx](https://anaconda.org/fallen/pydaqmx): this is for data communication between the microscope and the stimulus computer.

Ready to go!
