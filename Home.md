# PyStim Wiki

Welcome to **PyStim** - Python-based stimulus generation and presentation platform currently used for 2-photon experiments in the [Marion Silies lab](https://ncl-idn.biologie.uni-mainz.de/) developed by Burak Gür. 

## Installation
1. Download and unzip the code. (alternatively fork it in your repo)
2. Using Conda, make an environment and install the required packages. Follow the instructions [here](https://github.com/bgur123/PyStim/wiki/Installing-PyStim). If you're not familiar with conda, read the related [wiki page](https://github.com/bgur123/PyStim/wiki/Conda-briefly:-Installation-and-environments) first.

## How to use it?
Now you're ready to use PyStim. Follow the instructions in [Run a PyStim experiment wiki page](https://github.com/bgur123/PyStim/wiki/Run-a-PyStim-experiment).

## Detailed information and functions used.
### Create and read stimulus and monitor information and generate routine and epochs
* [Generate your stimuli: stimulus input files.](https://github.com/bgur123/PyStim/wiki/Input-Files:-Create-your-stimulus)
* [Randomization options.](https://github.com/bgur123/PyStim/wiki/Randomization)
* [Monitors and stimulus view settings.](https://github.com/bgur123/PyStim/wiki/Monitors-and-stimulus-view-settings)

Functions for stimuli are located in `PyStim/helper.py`.
Functions depicting the monitor settings and calculating further parameters are in `PyStim/psyTools.py`.

### Present the stimulus
[Communication with the imaging computer during the experiment.](https://github.com/bgur123/PyStim/wiki/Communication-with-the-imaging-computer)

Functions for initializing stimuli are located in `PyStim/helper.py`.
Functions for running the stimuli are in `PyStim/psyTools.py`. 
Functions for communicating through the NiDAQ with the imaging computer are in `PyStim/nidaqTools.py`.

### Save stimulus output files.
* [Information about the output files.](https://github.com/bgur123/PyStim/wiki/Output-Files:-Save-what-happened)

Functions for creating and saving the output files are in `PyStim/helper.py`.
Functions for updating the output files are in `PyStim/psyTools.py`.



