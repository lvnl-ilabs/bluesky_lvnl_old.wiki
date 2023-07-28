The file _traffic/lvnlvariables.py_ contains a class (`LVNLVariables`) which contains LVNL specific variables. This class is initialized in the _traffic/traffic.py_ file as `lvnlvars`. Therefore in the code, these variables can be accessed with `bs.traf.lvnlvars.variable_name`.

# Adding Variables
If you would like to add an LVNL specific variable, you can just add it in the `initialize` method within the class (the length of the array/list is automatically changed when an aircraft is created/deleted):

```python
def __init__(self):

    ...

    with self.settrafarrays():

        ...

        self.variable_name = ...

        ...
```

If you would give the variable a default value for new aircraft, you can add this in the `create` method within the class:

```python
def create(self, n=1):

    ...

    self.variable_name[-n:] = ...

    ...
```

If you would like to be able to change the variable with a command, you can create a method within the class and use the `stack.command()` decorator:

```python
@stack.command(name='COMMAND_NAME')
def setvariable_name(self, idx: 'acid', ...)
    self.variable_name[idx] = ...
```

When a variables needs to be updated over a specific interval, you can add this to the `udpate` method. In this example the method is called every 0.1 seconds, but this can be changed (`dt=...`).
```python
@timed_function(name='lvnlvars', dt=0.1)
def update(self)

    ...

    self.variable_name = ...

    ...
```

# Commands
|Command|Arguments|Description|File
|-------|---------|-----------|----
|ARR|CALLSIGN ARRIVAL/STACK (ADDWPTS)|Set the arrival/stack|_traffic/lvnlvariables.py_
|FLIGHTTYPE|CALLSIGN TYPE|Set the flight type|_traffic/lvnlvariables.py_
|FIRSTWP|CALLSIGN WAYPOINT|SET FIRST WAYPOINT IN FMS|_traffic/lvnlvariables.py_
|POSLABEL|CALLSIGN POSLABEL|Set the position of the track label|_traffic/lvnlvariables.py_
|MICROLABEL|CALLSIGN|Show/Hide the micro label|_traffic/lvnlvariables.py_
|REL|CALLSIGN|Release command|_traffic/lvnlvariables.py_
|RWY|CALLSIGN RUNWAY|Set the runway|_traffic/lvnlvariables.py_
|INTERCEPT|CALLSIGN (RUNWAY,DEST,HDG)|Intercept runway with current Autopilot Heading|_traffic/lvnlvariables.py_
|SID|CALLSIGN SID (ADDWPTS)|Set the SID|_traffic/lvnlvariables.py_
|SSR|CALLSIGN SSR|Set the SSR code|_traffic/lvnlvariables.py_
|SSRLABEL|CALLSIGN|Show/Hide mode in SSR label|_traffic/lvnlvariables.py_
|TRACKLABEL|CALLSIGN|Show/Hide the track label|_traffic/lvnlvariables.py_
|SETCLR|GROUP COLOR/(R,G,B)|Set the color of a group|_traffic/lvnlvariables.py_
|SETTRAILCOLOR|CALLSIGN COLOR/(R,G,B)|Set the color of an aircraft (by making its own distinct group)|_traffic/lvnlvariables.py_
|UCO|CALLSIGN|Under control command|_traffic/lvnlvariables.py_
|WTC|CALLSIGN WTC|Set the wake turbulence category|_traffic/lvnlvariables.py_
|SYMBOL|CALLSIGN SYMBOL|Set the responsible flight officer|_traffic/lvnlvariables.py_