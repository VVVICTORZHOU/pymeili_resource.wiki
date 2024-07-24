## Introduction of pymeili default colormaps

There are some default `cmaps` that can be used directly in pymeili, which can beautify your contour plot in simple. To use them, for example, create a plot at first:
```python
# import modules
import numpy as np
from pymeili import beautifyplot as bp

# create a 2D array ZT for contourf
X = np.linspace(-1, 1, 500)
Y = np.arange(23)
Z = np.linspace(-1, 1, 500)
ZT = np.tile(Z, (23, 1))

# create meshgrid for contourf
X, Y = np.meshgrid(X, Y)

assert ZT.shape == X.shape == Y.shape

# plot
fig = plt.figure(figsize=(10, 10))
bp.initplot(fig.add_subplot(111), theme='l', figsize=(10, 10))
```
The details of how to create or initialize a `pyemiliAxes` can be refered to the other [wiki page](https://github.com/VVVICTORZHOU/pymeili_resource/wiki/INITIAL-PLOTS); we will not introduce those  instructions here.
Next step, add the contourf command with the assigned cmap index such as `15`
```python
bp.contourf(X, Y, ZT, cmap='15', levels=500, extend='both')
```
Of course, the following `bp.colorbar()` is enabled to be added if you want to have an intuitive reference of the colormap.

To inspect the index of cmap used in `bp.contourf(cmap='...')`, please check out the image below. Note that the latest version of pymeili is required when using those default cmaps.

<a href="url"><img src="https://github.com/VVVICTORZHOU/pymeili_resource/blob/main/img/cmaplist_demo_v1.0.13.png" align="center" height="720" width="800" ></a>

By the way, the default cmaps of matplotlib are supported as well, please visit [colormaps info of matplotlib](https://matplotlib.org/stable/users/explain/colors/colormaps.html) for more informations.
You can also assign your own customized colormaps in a pretty easy way. For example, to create a grey colormaps from exactly black to white like this
```python
colorcodes = ['#000000', '#FFFFFF']
```
You don't have to use the traditional annoying method such as `from matplotlib.colors import LinearSegmentedColormap`, all you have to do is to assign this `colorcodes` to your cmaps index such as
```python
bp.contourf(X, Y, ZT, cmap=colorcodes, levels=500, extend='both')
```
Done!!! Very simple right? Those ways can also be used in `bp.contourf(colors=...)` in the case of specific levels. 
If here comes the error report like
```bash
ValueError: '19' is not a valid value for cmap; supported values are ...
```
You should check out that whether the cmap index are available in your settings.
