During the experiment, through the NIDAQ, the stimulus computer where PyStim is running communicates with the imaging computer where T-series are being acquired. This communication is done thanks to the NiDAQ python package "PyDAQmx".

This communication is important for three reasons:

1. Starting the stimulus at the same time with imaging
2. Recording imaging frames to the stimulus output file to synchronize imaging and stimulation data
3. Ending the stimulus once the imaging finishes

All the functions are in `PyStim/nidaqTools.py`

## Starting the stimulus
A rising edge (voltage) is sent in every new frame the microscope starts to record. So in the first frame there is a voltage signal that stimulus computer receives through NIDAQ and PyStim starts the presentaton of the stimulus.

## Recording imaging frames
If a new voltage is received through NIDAQ, this means a new frame has started and thus the variable that counts the frame numbers is updated. This variable will then be recorded in the stimulus output file.


## Ending stimulus
When the imaging ends, no more voltage signal will be sent. That's why PyStim understands as the experiment is done if 1 second has passed since the last frame (no new voltage signal since 1 second). PyStim will automatically stop the stimulation and save the output files.