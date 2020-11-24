# Creating the stimulus
All stimuli have certain **properties**. For example, a sinusoidal grating will have a certain contrast, a mean luminance, and some spatio-temporal properties (wavelength, velocity etc.).

To generate our stimulus of interest we need our program to understand which type of stimulus do we want to present (a grating, a bar, a moving edge, etc.) and what are the properties of this stimulus (contrast, speed, width, etc.).

We may also want to present different types of stimuli in sequence. In order to achieve stimuli in PyStim are organized into `routines` and `epochs`. The wording `routine` is inspired by PsychoPy but used in a slightly different manner here.

- A stimulus `epoch` defines a _single_ stimulus type. For example, this can be a grating with certain properties.
- A stimulus `routine` enables us to organize _different_ stimulus epochs flexibly into a single trial. For example, a routine can consist of 5 grating epochs with different properties.

![Routine and epochs diagram](https://github.com/bgur123/PyStim/blob/main/media/wiki_pics/png/routine_epoch.png)


### How do we encode stimulus properties?
Here we will use the word `parameter`:
- `Parameters` define a certain property of our stimulus. (e.g. `contrast` of a grating)
- They can be modified according to our needs. (e.g. `contrast` can be set to `100` or `50`)

Before changing the parameters, we need to make sure that we actually **understand** how they affect our stimulus. Then we can ask ourselves why changing this parameter is important for answering scientific your question, and how should it be changed systematically in order to get a better answer? 

We can define which parameters does each stimulus type have by creating a `stim_info.txt` file.

