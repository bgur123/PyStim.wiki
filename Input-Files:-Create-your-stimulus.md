# Creating the stimulus
`PyStim/stimuli` contains stimulus info and stimulus input files. All available stimulus types can be seen by their respective stim_info file under `PyStim/stimuli/stim_info`. `PyStim/helper.py` is the module where the stimuli are coded and can be matched with their stim_info.txt file.

### General structure of a stimulus: Routines and epochs
To generate our stimulus of interest we need our program to understand which type of stimulus do we want to present (a grating, a bar, a moving edge, etc.) and what are the properties of this stimulus (contrast, speed, width, etc.).

We may also want to present different types of stimuli in sequence. In order to achieve stimuli in PyStim are organized into `routines` and `epochs`. The wording `routine` is inspired by PsychoPy but used in a slightly different manner here.

- A stimulus `epoch` defines a _single_ stimulus type. For example, this can be a grating with certain properties.
- A stimulus `routine` enables us to organize _different_ stimulus epochs flexibly into a single trial. For example, a routine can consist of 5 grating epochs with different properties.

![Routine and epochs diagram](https://github.com/bgur123/PyStim/blob/main/media/wiki_pics/png/routine_epoch.png)


### How do we encode stimulus properties? Stim-info files.
Each epoch within a routine consists of a single stimulus type. In order to define this stimulus type, we need to first define which properties it should have. What are the names of these properties (contrast, luminance, speed, etc.) and the kind of values we can assign them to (a number, a string, a boolean, etc.)? Afterward, we will assign values (contrast = 100, speed = 30, etc.) to these properties while creating our routine.
Here we will use the word `parameter`:
- `Parameters` define a certain property of our stimulus. (e.g. `contrast` of a grating)
- They can be modified according to our needs. (e.g. `contrast` can be set to `100` or `50`)

>Before changing the parameters, we need to make sure that we actually **understand** how they affect our stimulus. Then we can ask ourselves why changing this parameter is important for answering scientific your question, and how should it be changed systematically in order to get a better answer? 

We can define which parameters does each stimulus type has by creating a `stim-info.txt` file for each stimulus type (e.g. _"stim-info_gratings.txt"_). In this file, the first row depicts the stimulus type (e.g. grating) and the following rows define the parameters (shortened with `param` followed by its number). When we define the parameters we should follow the following organization:
| Column 1 | Column 2 | Column 3 |
| ----------- | ----------- | ----------- |
| Parameter ID | Description | Data type |

- In the stim_info.txt files the columns are separated by a _tab_ key (text-wise: "\t") and rows are separated by an _enter_ key (text-wise: "\n"). 
- Data types here are important for correct usage of these values in the code. Check [here](https://www.w3schools.com/python/python_datatypes.asp) for more explanation on Python data types.

![Stim info](https://github.com/bgur123/PyStim/blob/main/media/wiki_pics/png/info_file.png)

### How do we create a routine? Stimulus input files.

Stimulus input files will be read by PyStim to generate the stimulus routine you want as you're running the experiment. 

Stimulus input files are organized and related to the info file in the following way:

![Stim info](https://github.com/bgur123/PyStim/blob/main/media/wiki_pics/png/input_info_files.png)


- In the stim_input_.txt files the columns are separated by a _tab_ key (text-wise: "\t") and rows are separated by an _enter_ key (text-wise: "\n"). 

Tip: You can open the .txt files in excel and modify and then save all fields as text to save again as a .txt so that PyStim can read them.

There are already generated input files located in the PyStim/stimuli folder.

