The file _traffic/lvnlvariables.py_ contains a class which contains LVNL specific variables. This class is initialized in the _traffic/traffic.py_ file as `lvnlvars`. Therefore in the code, these variables can be accessed by `bs.traf.lvnlvars.variable_name`.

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

# Commands
