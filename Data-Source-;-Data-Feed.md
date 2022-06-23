The iLabs BlueSky version has the feature to display aircraft based on a data source, i.e. the aircraft are not simulated, but their state is taken from a data source (e.g. VEMMIS).

# Structure
The overall structure is shown below:

![image](https://user-images.githubusercontent.com/93335573/153829228-03c00316-8e02-4f8b-a7b6-c4366887b294.png)

There are three main components:
1. _Tools_: Currently, there are two tools that process the data, based on the source (VEMMIS and live traffic). The python files contains one or more classes that process the data and format the data such that the plugin _DATASOURCE_ can merge and send the data into the simulation.
2. _Plugin_: The plugin merges the data coming from the different sources and sends the data to the simulation. The plugin also initializes the data feed traffic for the different sources (e.g. REPLAY command).
3. _Traffic_: The _trafficdatafeed_ python file overwrites the “simulation” data with the data from the sources, and makes sure that the traffic keeps its previous state (e.g. latitude, longitude, ... etc.) when there no new data.

# Adding a source
!!!To Do!!!
# Commands
|Command|Arguments|Description|File
|-------|---------|-----------|----
|LIVE   |DATASOURCE|Initialize live traffic|_plugins/datasource.py_
|PLAYBACK|DATATYPE FOLDER (DATE TIME)|Initialize playback traffic (only take initial position from data source)|_plugins/datasource.py_
|REPLAY|DATATYPE FOLDER (DATE TIME)|Initialize replay traffic (update from data source)|_plugins/datasource.py_
|SOURCES|-|List the current active sources|_plugins/datasource.py_