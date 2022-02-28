In the BlueSky repository, the following folders can be found:
* _bluesky_: This folder contains the python files of the simulator
  * _core_: This folder contains the core of the simulator. For example, managing the simulation time, the traffic arrays (change length when aircraft are created/deleted), loading plugins, ... etc.
  * _navdatabase_: In this folder the navigation databases are loaded and managed (waypoints, airports, ... etc.).
  * _network_: This folder contains python files that manage the nodes/servers and sending data to the different parts.
  * _[[simulation|Screen Input Output]]_: In this folder the data is send from the simulation to the graphics part (_screenio.py_) and the the simulation is performed, i.e. start, stop, performing a step (_simulation.py_).
  * _stack_: These python files process the commands.
  * _test_: -
  * _tools_: This folder contains tools used within BlueSky, e.g. ISA calculations.
  * _[[traffic|Traffic]]_: In this folder all calculation for the air traffic is performed.
  * _[[ui|Graphics]]_: From this folder everything related to the graphics is managed.

* _data_: This folder contains the data needed for the simulation (e.g. navigation data, cache, performance).
* _docs_: This folder contains some BlueSky documentation.
* _extra_: -
* _output_: In this folder the outputs of the simulation are stored (data logging).
* _plugins_: This folder contains the BlueSky plugins.
* _scenario_: This folder contains the scenario files.
* _utils_: This folder contains some miscellaneous python files (e.g. creating scenarios).
* (_venv_): When a virtual environment is created, this is stored in this folder.