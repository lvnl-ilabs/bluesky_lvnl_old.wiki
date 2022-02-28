When using QtGL, which is the default, the python files in _ui/qtgl_ are used. Every python file processes a different part of the graphics interface. For example, _gltraffic.py_ is used to draw the traffic related graphics on the screen and _glnavdata.py_ is used to draw all navigation related graphics (like waypoints, airports, ... etc.). The python files that are used to draw things on the radar screen (the ones that start with _gl_) all have the same structure, which is explained below. These python files use functionalities from _glhelpers.py_.

To eventually draw things on the screen, OpenGL is used. If you want to learn more about this, you can checkout [this](https://learnopengl.com/) website.

# Radar screen graphics
Every file that is used to draw things on the radar screen, contains a class (e.g. `Traffic(glh.RenderObject, layer=100)`). There are basically two important variable types:
* **Buffers**: A buffer contains data, which the graphics card need to draw things on the screen (e.g. latitude, longitude, ... etc.).
* **Vertex Array Objects (VAOs)**: The VAO basically combines all the data that is needed to draw a certain object. So the buffers are used, together with other variables, inside the VAO. One important special type is the Text object, which is used to draw text on the radar screen (e.g. labels).

There are basically four "phases", which are explained below:
* **Initialize**: Here the variables are initialized. This looks something like this:
```python
def __init__(self, parent=None):
    super().__init__(parent)
    ...
    # Initialize buffers
    self.buffer_name = glh.GLBuffer()
    ...
    # Initialize VAOs
    self.object_name = glh.VertexArrayObject(PRIMITIVE_TYPE)
    ...
    # Initialize text objects
    self.text_name = glh.Text(text_size, (width, height))
    ...
```
* **Create**: Here the buffers and VAOs are created. This looks something like this:
```python

```

# glhelpers