## Python Version
Python 3.8 is used because 3.9 is not supported currently. Go to https://www.python.org/downloads/release/python-3810/ and follow the instillation process. 

## Installing `scenic`
`pip install scenic`

## Add model.scenic
In the scenic library that was installed you will need to add a folder to the **simulators** folder called **sumo**. Inside this folder add the `model.scenic` file found in the scenic-sumo package. The file creates all of the objects that will be used in the scenarios.

## Installing Sumo
Go to https://www.eclipse.org/sumo/ and follow the steps for your specific operating system. 

## Installing Traci
Go to https://sumo.dlr.de/docs/TraCI/Interfacing_TraCI_from_Python.html and follow the steps to use the sumo tools directory. If you encounter and issue with the SUMO_HOME variable not being declared go to https://sumo.dlr.de/docs/Basics/Basic_Computer_Skills.html#additional_environment_variables

## Reconfigure *.sumocfg Files
The *.sumocfg files found in the Map/<mapName> folders need to be reconfigured to have the correct relative path. To reconfigure a file open the .net.xml file that has the same name. Then under `Edit` select `Open in sumo-gui`. Then save the file with the same name as the existing *.sumocfg file. Repeat this process for every map used.  

## Running scenic-sumo.py  
From the command line make sure you're in the directory that scenic-sumo is in. From there enter `python scenic-sumo.py -sc scenicFileName.scenic -so sumoFileName.sumocfg`. To set parameters for the SUMO simulation edit the commands in the config.py file to suite your needs.

