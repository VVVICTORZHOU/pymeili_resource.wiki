## Concept of pymeiliAxes: HOW TO INITIALIZE PLOT?
In pymeili, all types of figures should be initialized at first, we use `beautifyplot.initplot` or `bp.initplot()`, which helps us to pack different Axes types into pymeiliAxes. Always remember that most operating functions work on the pymeiliAxes interface. 

![axes_intro_img](https://github.com/VVVICTORZHOU/pymeili_resource/blob/main/img/axes_intro_v1.png)

The instructions below will tell you how to initialize three types of axes in pymeili step by step.

### Matplotlib Axes
Create a matplotlib figure or subplot, assign matplotlibAxes to ax argument in `bp.initplot` to access pymeiliAxes; for instance
```python
from pymeili import beautifyplot as bp
from matplotlib import pyplot as plt

matplotlibAxes = bp.subplot(111) # create matplotlib axes

pymeiliAxes = bp.initplot(ax=matplotlibAxes, figsize=(10, 8), theme='l') # initialize axes (assign matplotlibAxes to ax argument)

bp.plot(ax=pymeiliAxes, ...) # operational function on pymeiliAxes, 'ax' argument can be ignored
```
To create matplotlibAxes, **both** `plt.subplot()` or `bp.subplot()` are available. Note that the following operational functions (such as `bp.plot()`) after `pymeiliAxes = bp.initplot()` will use the last assign (such as `pymeiliAxes`) by default. You can assign ax manually by giving ax argument, or using the `bp.setax(...)` before operational functions.

One another way to create matplotlibAxes is using `fig = plt.figure(figsize=(10, 10))` at first, then `fig.add_subplot(121)` for instance, to assign subplot on the `fig` canvas. In this case, `figsize=(10, 10)` will directly configure the sizes of the canvas, you can alter the ratio to change the size of the inside subplots.

In case of the 3D Axes, try to add the specific projection such as `bp.initplot(fig.add_subplot(111, projection='3d'), figsize=(10, 10), theme='l')` to achieve the functionality.

### Cartopy Axes
Cartopy is a Python package to produce plots including map background, and multiple projection ways are supported. Fortunately, CartopyAxes has a similar creating way to matplotlibAxes, the only different is to assign the specific projection mode.
```python
import beautifyplot as bp
from matplotlib import pyplot as plt
import cartopy.crs as ccrs

CartopyAxes = plt.subplot(..., projection=ccrs.PlateCarree()) # same way to create matplotlibAxes, but having specific projection assignment

pymeiliAxes = bp.initplot(ax=CartopyAxes, figsize=(12, 8), theme='l') # initialize axes by using CartopyAxes

bp.coastlines(...) # following operational function will set ax to pymeiliAxes as last assignment of axes
bp.plot(...) # following operational function will set ax to pymeiliAxes as last assignment of axes
bp.scatter(...) # following operational function will set ax to pymeiliAxes as last assignment of axes
```

### Basemap Axes
Despite the deprecation of Basemap in Python, pymeili still supports the most functionality of Basemap. However, there are some different points between BasemapAxes and aforementioned Axes; Basemap **cannot** exist alone, it needs a "container" (as known as `pymeiliAxesContainer`) to contain BasemapAxes. Hence, there are three steps to initialize it: 1) Create a container 2) Create a basemap in the container 3) Initialize this basemap. Here is an example
```python
import beautifyplot as bp
from matplotlib import pyplot as plt

# step 1
matplotlibAxes = plt.subplot(111) # Create the container
pymeiliAxesContainer = bp.initplot(ax=matplotlibAxes, ...) # Initialize the container

# step 2
BasemapAxes= bp.basemap(ax=pymeiliAxesContainer, projection='cyl', ...) # Assign basemap into container with some arguments of Basemap, get the BasemapAxes

# step 3
pymeiliAxes = bp.initplot(ax=BasemapAxes, ...) # Initialize BasemapAxes

bp.drawcoastlines(...) # following operational function will set ax to pymeiliAxes as last assignment of axes
bp.contourf(...) # following operational function will set ax to pymeiliAxes as the last assignment of axes

bp.setax(pymeiliAxesContainer) # assign operational axes from pymeiliAxes to pymeiliAxesContainer
bp.colorbar(...) # add colorbar on pymeiliAxesContainer
```
There are obvious syntax differences between Cartopy and Basemap, not only the operational functions' names, also the operational object (axes). You should note that in Basemap, `bp.colorbar()` cannot be assigned on the pymeiliAxes by default. Putting the colorbar object on the outer container `pymeiliAxesContainer` instead of the inner map `pymeiliAxes` is necessary. Other operational functions should still be put on the inner map (as previous CartopyAxes). If you want to reset the axes into `pymeiliAxes` again after putting the colorbar, use `bp.setax()` as well.

### Windrose Axes
Since version.1.0.2, pymeili has supported the simple Windrose functionality, in which 'simple' means that WindroseAxes can only in the form of single plot currently, namely the WindroseAxes should be create in `WindroseAxes.from_ax()` way. To initialize WindroseAxes, for example
```python
# WINDROSE
from windrose import WindroseAxes
from matplotlib import pyplot as plt
import beautifyplot as bp

windroseAxes= WindroseAxes.from_ax()
pymeiliAxes = bp.initplot(ax=windroseAxes, ...)

...
```
After initializing, the following windrose function should be operated on the pymeiliAxes.

That's all! The further details of `bp.initplot()` can be found at [FUNCTIONS-GUIDE](https://github.com/VVVICTORZHOU/pymeili_resource/wiki/FUNCTIONS-GUIDE#bpinitplot).



