## The whole guideline of the functions in `pymeili.beautifyplot'.
The abbreviation `bp` will be used at the below, which exactly means the package's name `beautifyplot`.

### `bp.default()`

➡️ _function **`bp.default()`**_

Reset all configurations to default, including the attributions of `Mute()`, `FontSize()`, `FontScale()`, `FontFamily()`, `Theme()`, `Linewidth()`, and `Color()`.

No argument required and nothing returned.

***

### `bp.inspect_resource()`

➡️ _function **`bp.inspect_resource()`**_

Inspect the folder path of pymeili's resources on your devices. Note that he result will be printed on the terminal, it might be muted if the setting of `Mute()` is turned on.

No argument required and nothing returned

***

### `bp._GetFontSize_()`

➡️ _function **`bp._GetFontSize(key)`**_

To get the value of the fontsize of specific font's key. 

One argument required:
> **key**: str; The font's key include "title", "subtitle", "label", "ticklabel", "clabel", "legend", "text".

One return:
> fontsize: int; The value of the fontsize of specific font's key.

***

### `bp._GetColorCode_()`

➡️ _function **`bp._GetColorCode_(key)`**_

To get the colorcode (#RRGGBB) of specific color's key.

One argument required:
> **key**: str or 1D-list; The pymeili's color's key include "bg", "fg", "bg2", "fg2", "fg3", "fg4", "fg5", "fg6", "fg7", "fg8", "fg9". The list of color's key is acceptable, which will returns a list of colorcodes.

One return:
> colorcode: str; The colorcode of specific font's key.

***

### `bp.initplot()`

➡️ _function **`bp.initplot(ax, figsize, theme, background)`**_

To initialize the plot, by changing matplotlibAxes to pymeiliAxes, the details can refer to the wiki page [INITIALIZE-PLOTS](https://github.com/VVVICTORZHOU/pymeili_resource/wiki/INITIALIZE-PLOTS). In addition, some basic attributions of the axes can be altered in this function.

Four argument:
> **ax**: axes; The axes you want to initialize; matplotlibAxes, CartopyAxes, BasemapAxes, or WindroseAxes are acceptable.

> **figsize**: tuple(int, int) (optional); The figure size of the corresponding axes, in which the tuple(width, height) is required.

> **theme**: str (optional); The theme of the corresponding axes, the string must be 'l' or 'd' or 'light' or 'dark' or 'w' or 'white' or 'b' or 'black', or 'default', where the default is the light theme. This assign will not apply on the other axes.

> **background**: bool (optional); The option that whether turn on the background of the axes, the default is turned on, which makes the background be light blue in light theme or dark blue in dark theme. If this option is turned off, the background will be transparent as the default appearance of matplotlib.

One return:
> ax: axes; Return a pymeiliAxes after initializing, the following operational function should be assigned on this axes.

*** 

### `bp.setax()`

➡️ _function **`bp.setax(ax)`**_

To reset the current axes on the canvas, otherwise it will use the last assigned axes in default. After set the axes, the following operational functions will be applied on this axes.

One argument required:
> **ax**: axes; The axes you want to set; pymeiliAxes, matplotlibAxes, CartopyAxes, BasemapAxes, or WindroseAxes are acceptable.

One return:
> ax: axes; to return the axes what you set.

***

### `bp.subplot()`

➡️ _function **`bp.subplot(*args, **kwargs)`**_

Same functionality of the `plt.subplot(*args, **kwargs)` in matplotlib.

Arguments: 
> *args: please refer to the related documents [documents of matplotlib](https://matplotlib.org/stable/api/matplotlib_configuration_api.html#).

> **kwargs: please refer to the related documents [documents of matplotlib](https://matplotlib.org/stable/api/matplotlib_configuration_api.html#).

One return:
> ax: axes; the return of `plt.subplot()`.

***
