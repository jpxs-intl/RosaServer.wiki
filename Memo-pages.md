![20240222005924_1](https://github.com/jpxs-intl/RosaServer/assets/148926251/92be68ce-2249-41d4-b581-97722080656a)

Item No. 34<br>
63 characters can be entered per line<br>
31 rows<br>
1024 characters MAX per memo, going past this makes the lines look weird<br><br>
![20240221235014_1](https://github.com/jpxs-intl/RosaServer/assets/148926251/90743963-1fd1-454d-b477-e0aa4fc1d4db)
<br>
_don't_
<br>
<br>
Example code:
```lua
local paper = items.create(itemTypes[34], Vector(1722, 29,1748), orientations.n)
paper.memoText = "Hello World!"
```
You can use \n for line breaks
```lua
paper.memoText = "Hello\nWorld!"
```
