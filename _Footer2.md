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
Next step, add the contourf command with the assigned cmap index such as `15`
```python
bp.contourf(X, Y, ZT, cmap='15', levels=500, extend='both')
```


<a href="url"><img src="https://github.com/VVVICTORZHOU/pymeili_resource/blob/main/img/cmaplist_demo_v1.0.7.png" align="center" height="720" width="720" ></a>

