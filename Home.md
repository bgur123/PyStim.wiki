# PyStim Wiki

PyStim is a Python based stimulus generation and presentation platform currently used for 2-photon experiments in the [Marion Silies lab](https://ncl-idn.biologie.uni-mainz.de/) (for now just Burak Gür and students :)). 

## Table of Contents

## Stimulus information
Stimuli are organized into different objects or parts.

### Routine (PyStimRoutine)
This defines the whole stimulus which can be composed of an arbitrary number of epochs.

### StimEpoch (PyStimEpoch)
This defines an epoch stimulus. Initializes the desired PsychoPy object and computes the necessary variables.

### Randomization
There are currently 4 conditions for randomization defined by an integer (defined in the <em>helper.py<em> function):
- 0 : No randomization
- 1 : Randomize with background epoch (defined as epoch 1) always present
- 2 : Randomize all epochs
- 3 : No randomization with background epoch (defined as epoch 1) always present


