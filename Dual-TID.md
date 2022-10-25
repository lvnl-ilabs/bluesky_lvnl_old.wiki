In iLabs, the commands can be passed through the Touch Input Device (TID) that has been installed in the workplace. The setup is similar to the ATCs work desk where the left TID will be acting as Display TID to pass display-related settings for the radar screen whereas the right TID will be acting as Function TID to pass function-related commands for the flights.

The TIDs can be activated through the button click event that has been enabled in _mainwindow.py_ file that can be accessed through the _bluesky/ui/qtgl_ directory. The toolboxes in the main program are shown in the above figure and by clicking this toolbox, corresponding windows will be popped on with the initial menu. The button click event will activate the `start_tid()` function which is present in _tid.py_ having the same directory as mentioned above. The `start_tid()` function has the layout set with the necessary file path and will enable the execution of buttons for the initial case. This function requires 2 arguments and they are the window name and layout name. The window name should be always named as `'TID_Function'` and `'TID_Display'` for their respective operations. The layout format is explained below. The commands are passed by calling the stack function.


```python
my_layout = [list1, list2, list3, ...]
#each list has procedure to implement the button
list1 = ['obj_name1', 'TID button name', ['command1', 'command2', ...]]
list2 = ['obj_name2', 'TID button name', ['command1', 'command2', ...]]
```
Some buttons will also be acting to present another submenu.
