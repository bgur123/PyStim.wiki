An important aspect of stimulation is to make sure that the stimulus we generated is presented (projected in our case) correctly in terms of it's position on the screen (centered on the screen) and size (covering full screen which corresponds to a certain degree of visual angle). 

Position on the screen 
* `Distance to the screen` and `Screen width` are required to calculate the visual angle -> explained [here](#deg)
* The `pixel size` of our stimulus area -> explained [here](#pixS)

<a name="pixS"></a>
### Figuring out the positions we need


<a name="deg"></a>
### Calculating the visual angles covered by the screen
We can change the size of our stimuli easily by giving inputs to PyschoPy stimulus generation functions. For example, we can write a code that simply says: "draw me a 20° circle in the middle of the screen". In order for PsychoPy to create the desired stimuli, it needs to understand the size of our stimulus screen in terms of visual angles (degrees). We calculate this using the subject's (fly's) distance to the screen and the width of the screen.
1. Measure the fly's distance to the center of the screen
2. Measure the width (height should be the same since it is a square)
3. Enter these values in the PsychoPy Monitor Center (Tools menu in the app) in the monitor that is used (This has to correspond to the Dlp)
4. Calculate the visual angle (done in the PyStim code *psyTools.py > setup_params()* )






