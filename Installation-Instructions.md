##### Table of contents
[Ubuntu](#ubuntu)  
[Windows](#windows)  
[Plastimatch](#plastimatch)  

<a name="ubuntu"/>

### Ubuntu
> Note: OnkoDICOM should work on other Linux distributions, however it has not been tested on them. If you identify any issues preventing OnkoDICOM from running on other Linux distributions, please make a ticket.

*These instructions are based off this
[comment](https://github.com/didymo/OnkoDICOM/issues/7#issuecomment-552151910)
posted by @sjswerdloff*

Onko can be installed on Ubuntu 18.04, if you do not run Ubuntu you can 
try it on a virtual machine such as [Virtualbox](https://www.virtualbox.org/) 
A premade Ubuntu virtual machine can be downloaded from 
[OSBoxes](https://www.osboxes.org/).

Onko requires virtualenv, python3-dev, gcc, Libopengl0 and git installed and can be
installed by running this command in the terminal.

`sudo apt install virtualenv git python3-dev gcc libopengl0*`

OnkoDICOM uses poetry, please follow the poetry installation instructions here: https://python-poetry.org/docs/


Clone the Onko repository

`git clone https://github.com/didymo/OnkoDICOM.git`

Enter the directory and create a virtual environment with a name of
your choice, in this case it's venv.

    cd OnkoDICOM
    `poetry config virtualenvs.in-project true`
    `poetry install`
    `poetry shell`
    `pip install opencv-python`
    `pip install pyradiomics`


Note that when cloning into a PyCharm workspace, it is recommended to create a virtual environment from the terminal
_outside_ of PyCharm, as PyCharm's built-in virtual environment creation often leads to issues with the pip version.


You can execute Onko by running

`python main.py`

<a name="windows"/>

### Windows

In order to run OnkoDICOM on Windows, you will need to have installed:
* _64-bit_ Python 3.7 or later. OnkoDICOM will not run on 64-bit computers that have a 32-bit version of Python installed. Additionally, OnkoDICOM has not been tested on 32-bit machines.
* Visual Studio Build Tools

If you do not already have virtualenv installed into your global packages, execute the command:

`pip install virtualenv`

First, clone the OnkoDICOM repository and switch to it:

    git clone https://github.com/didymo/OnkoDICOM.git
    cd OnkoDICOM

Then, create and activate the virtual environment:

    python -m virtualenv venv
    venv\Scripts\activate

If you get an error saying execution of scripts is disabled on your system, use [this solution](https://stackoverflow.com/a/4038991) to fix it.

Once you are within the virtual environment, install the requirements:

    pip install -r pre-requirements.txt
    pip install -r requirements.txt

After the requirements are installed, you can run OnkoDICOM with the command:

`python main.py`

OnkoDICOM will always need to be run within the virtual environment, so make sure it is activated before attempting to run Onko.

<a name="plastimatch"/>

### Plastimatch

To utilise OnkoDICOM's radiomics toolset, the external program Plastimatch is required.

On Linux systems that use the APT package manager, the following command can be used:

`sudo apt-get install plastimatch`

For Windows, the binaries can be downloaded from [Plastimatch's SourceForge](https://sourceforge.net/projects/plastimatch/).

**Note that in order to be able to use Plastimatch in OnkoDICOM on Windows, Plastimatch's binaries must be added to the system's PATH.** Plastimatch's installation wizard will give you the option to add Plastimatch to the system PATH for the current or all users. Alternatively, the binaries can be [manually added](https://www.architectryan.com/2018/08/31/how-to-change-environment-variables-on-windows-10/) to the system PATH.