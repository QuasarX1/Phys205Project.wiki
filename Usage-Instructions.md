# Overview
The source code can be downloaded using Git, by downloading as a .zip file from the repository home page or from the "releases tab".

There are two main ways to use the software to produce simulations - the simplest is to use an XML defined simulation (some are already pre-created) and to load it with the "run.py" file in the "experiments" folder.  
Alternatively, a simulation object may be created manually in a python code file by importing the "simulation" package found in the root of the repository.

For an explanation of the different available running modes, please refer to [this](https://github.com/QuasarX1/Phys205Project/wiki/Controls) wiki page.

A note on convention: All file paths given from here on will be given relative to the root directory ".\" unless otherwise specified (e.g. in an example terminal command). The convention is also to use a backslash "\" as is convention for Windows as this is the platform the software was developed on - other OS's should still be compatible but there is no guarantee it will be supported.

# Python Environment
The software uses several modules that do not come with standard the Python installation. It is recommended that you use the Anaconda Python distribution as this comes with some of the necessary packages and then create a conda environment in which to install the remaining optional packages. The root of the repo contains an environment.yml file that has all the necessary packages listed and can be used to generate new conda environments. The instructions for doing so are available from Anaconda's docs.

In order to make use of any of the available windows batch script files for automating running of the simulation code, the name of this environment MUST be "Phys205" - any other name will not work! You can still run the python script files manually regardless after activating the appropriate environment manually.

Alternatively, there is a batch file in the root of the repository that will create the necessary environment for you or update an existing one.

The relivant environment MUST be activated before running any Python script file or the batch automation files should be used as otherwise the simulation software will crash.

# Running using XML
XML used must conform to a schema - this can be found in the .\simulation\custom_xml folder.  
NOTE: this schema is not currently enforced due to a bug but it should provide guidelines for writing any XML. As a consequence, default attributes MUST be added manually!

To load an XML file, open a terminal and navigate to the .\simulation folder and run the following command where <path\to\the\file.xml> should be replaced with the file path of the desired XML file.
~~~
python .\run.py --file=<path\to\the\file.xml> --show
~~~
This will display the simulation in a Pygame window. You can use the "Esc" key to return to the Pause Menu and the window can be closed using the X button or by pressing "Alt+F4" at any time.

If you are using any of the pre-created scripts then you will need to run:
~~~
python .\run.py --file=<path\to\the\file.xml> --show --timescale=86400
~~~
This will increase the rate at which the simulation is run allowing movements to be seen on a sensible timescale.  
Alternatively, to run without the GUI front end, omit the "--show" from the original command. Doing this will require the use of commands to control the simulation - it is recommended that you familiarise yourself with the available commands [here](https://github.com/QuasarX1/Phys205Project/wiki/Controls). You can also type "help" to display a list of available commands. To exit run the "stop" command or to pause, the "pause" command.

NOTE: There is currently a bug with the "stop" command where it needs to be executed multiple times. This generally occurs when several loggers are attached as with the example XML simulations. In this case you can also terminate the simulation by pressing "Ctrl+C" or whatever the kill command is in your terminal software. If this fails (very rare!) then you can safely close the terminal window to kill the program however this may corrupt any files being created by any loggers at the time so do not use this (or the "Ctrl+C") approach unless you have no choice.

# Manually Created Simulations
Simulations may be created in-code by directly using the "simulation" package. This allows maximum control over how the simulation is created along with the ability to add custom objects, menus, layers, loggers and custom event subscriptions.

To import the package:
~~~
import simulation as sim
~~~
The simulation class used for creating simulation objects is available as:
~~~
exampleSimulationObject = sim.Simulation(timeScale = 86400)
~~~
The layers namespace provides three types of layers - Layer_3D being the most useful:
~~~
simulation_layer = sim.layer.Layer_3D()
exampleSimulationObject.addLayer("simulation_layer", simulation_layer)
~~~
The name "simulation_layer" is advised to enable some of the object jump-to behaviour using the number keys however any non-reserved name (not "background", "HUD" or "pause_menu") is allowed.

To ad an entity to the simulation, you will need to use the "entities" namespace. This has sub-namespaces for different types of pre-defined entity classes as well as ones to subclass in order to create your own. The following is an example to add the Earth and the Sun which are part of a set of pre-defined solar system objects for example use:
~~~
sun = sim.entities.astro_bodies.Sun()
simulation_layer.addEntity("sun", sun)

simulation_layer.addEntity("earth", sim.entities.astro_bodies.Earth(sun))
~~~
Now a simulation has been constructed, you can run it using:
~~~
exampleSimulationObject.run()
~~~

Simulations can also be created from XML manualy by calling the "create_from_xml" static method of the "Simulation" class. "forceVisable" takes a Boolean allowing 3D real-time rendering even if the XML file sets it as off and "forceTimescale" takes a float indicating the ratio of simulated seconds to either each tick or each real-world second depending on which render mode is used.

More instructions are available [here](https://github.com/QuasarX1/Phys205Project/wiki/API-Documentation).

Logging objects also exist however these are too complex for this simple guide but they are covered in the link above.

# Pre-Existing Simulations - Evaluation
## XML Investigation Files
For evaluation purposes, the simulations we used to create our investigation data are avalable in the ".\experements\experement_simulations" folder. These have 5 loggers attached to each and run at 1/4 of an hour (900s) per tick and as a result may be slow to run (the largest - the Blue Giant ones) took an hour for one orbit of the nearby planet and the distant ones took too long to run - even on a server. The best one to try are the Yellow Dwarf ones which are based of the Earth or Jupiter orbiting the sun in either Earth's or Jupiter's regular orbit.

## In Code Example - Capability Experimentation
There is also an example simulation created in-code included in the root folder. This can be run using either the "manual_run.bat" file which will give you an option to pass a paramiter to it or if you are running directly from a terminal, "run.bat". You can also run the file "exoplanetSimulation.py" manually if you are using a conda environment not named "Phys205" or you don't wish to use the batch script files. One one paramiter can be specified - a Boolean determining whether or not the simulation should be displayed with the GUI interface.

The file contains a large portion of commented out code that can be un-commented to add extra features other than just the Earth and Sun with no loggers - its default state.