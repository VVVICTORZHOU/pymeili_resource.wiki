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
