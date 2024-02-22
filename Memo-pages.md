![20240222005924_1](https://github.com/jpxs-intl/RosaServer/assets/148926251/a20db70d-271d-46e9-92cf-42d8fd82a185)

63 characters can be entered per line
31 rows
1024 character per memo MAX, going past this makes the lines look weird

Example code:

```lua
local paper = items.create(itemTypes[34], Vector(1722, 29, 1748), orientations.n)`
paper.memoText = "Hello World!"
```