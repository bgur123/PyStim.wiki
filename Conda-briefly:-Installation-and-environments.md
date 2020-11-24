# Installation instructions 

## Contents

### [1. Anaconda installation](#Anaconda)

### [2. Setting up an **environment** ](#Env)

<a name="Anaconda"></a>
## 1. Anaconda installation
### Anaconda is the most convenient way to start and use python for scientists.

### [Click and install the "Python 3.7 version"](https://www.anaconda.com/distribution/#download-section)

<a name="Env"></a>
## 2. Setting up an environment



- Mostly, you will make use of **python packages** in your analysis workflow.
- Most python packages are made using other python packages :) And they depend on certain versions of these packages (called **Dependencies**, check the figure below).
- Different computers might have different versions of certain packages and even different versions of Python installed.(2.7 or 3.7, for example)
    - Thus, your analysis workflow might **fail in a different computer** (figure below).
    - Or, two packages ,might have different dependencies and thus might fail in one computer.
- To overcome this we can organize packages into **ENVIRONMENTS** which are basically isolated folders in your computer. In an environment you can install the required dependencies of each program separately so they don't mix.
![Environments summary](https://github.com/bgur123/PyStim/blob/main/media/wiki_pics/png/environments_bg.png)


Now that we learned about environments, let's get going with the rest. Now we have two options for using conda:

### 2.1. Using the desktop app: [Anaconda Navigator](#Nav)
### 2.2. Using the command line: [MAC](#TermMac) - [Windows](#TermWin)
<a name="Nav"></a>
### 2.1. Using Anaconda Navigator (User interface)
Open up "Anaconda Navigator" (You can search for it in the searchbar).
Many applications, including Jupyter notebooks, are available in the navigator by default, but you need to install them first.

Navigator is an easy, point-and-click way to work with packages and environments without needing to type conda commands in a terminal window. You can use it to find the packages you want, install them in an environment, run the packages, and update them, all inside Navigator.
1. In Navigator, click the Environments tab, then click the Create button. The Create new environment dialog box appears.
2. In the Environment name field, type a descriptive name for your environment (e.g., python_intro_course_environment), and select Python version 3.7.
3. In Navigator, click the Home tab, select your environment at "Application on", and click to INSTALL Jypyter Notebook.
4. LAUNCH Jupyter Notebook.

It should open up a browser which will show you some directories that are located in your computer. Here navigate to the directory where you downloaded our course material.

To learn much more,
go to: https://docs.anaconda.com/anaconda/navigator/


<a name="TermMac"></a>
### 2.2. Using the terminal: Mac OS X

Open up **"Terminal"** (You can search for it in the searchbar). Here we will type commands in order to do some stuff. In this tutorial (also probably in your own terminal) the commands you will write will start with either **"$" or "%"**. Let's see if conda is installed by writing the following command:

*$conda*

press Enter and just after your typed command you will see: 

*'''
usage: conda [-h] [-V] command ...
conda is a tool for managing and deploying applications, environments and packages.
Options:
'''*

This means that you have successfully installed conda.

Now you will type things in the terminal in order to create a new environment and install the required packages in it. Type the following:

*$conda create -n python_intro_course_environment*

This will create a new environment named "python_intro_course_environment (name is determined with whatever follows the '-n' within that line of code). We now created the environment but we're not inside yet so let's go in this environment by  typing:

*$conda activate python_intro_course_environment*

Are we in? We can check it by looking at the leftmost part of the command line. It should show (python_intro_course_environment).

Now let's install Jupyter Notebook package. First let's search if there is any package named jupyter. 

*$conda search jupyter*

It will give us a bunch of different jupyter packages but we don't need to worry about which ones to install since conda takes care of that automatically. The command for installing a package with conda is "install".

*$conda install jupyter*

after that we can run jupyter notebook:

*$jupyter notebook*

It should open up a browser which will show you some directories that are located in your computer. Here navigate to the directory where you downloaded our course material.

<a name="Env"></a>

2.3 Using the terminal: Windows



