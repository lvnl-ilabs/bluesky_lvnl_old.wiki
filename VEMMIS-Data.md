Within the iLabs version of BlueSky, it is possible to load VEMMIS data (radar data from the LVNL) into BlueSky. In the first section it is explained how to load VEMMIS data into BlueSky. The reading, processing and initializing of the VEMMIS data is done within the python file _tools/vemmisread.py_, which contains two classes. The first class (`VEMMISRead`) is used to read and process the data, which is explained in the second section. The second class (`VEMMISSource`) is used to initialize the scenario, which is explained in the third section.

# Using VEMMIS data
The VEMMIS data contains of 6 csv files:
* Commands: Commands issued by the air traffic controller
* Flights: Flight information (e.g. callsign, aircraft type, ... etc.)
* Flighttimes: Trajectory information (e.g. TMA entry, waypoints, ... etc.)
* Landings: Information for inbound flights (e.g. runway, stack/arrival, ... etc.)
* Takeoffs: Information for outbound flights (e.g. runway, SID, ... etc.)
* Tracks: Radar data (e.g. latitude, longitude, ... etc.)

These files should be stored in a folder inside the folder _scenario/LVNL/Data_. By using the REPLAY or PLAYBACK command, the scenario can be started. More information about this can be found [[here|Data Source ; Data Feed]].

# Reading and processing


# Initializing