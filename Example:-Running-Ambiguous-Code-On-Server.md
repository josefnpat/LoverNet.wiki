To run ambiguous code on the server, we use the `:getStorage()` function.

Note that all processing and validation have immediate access to `storage`.

_In this example, we store random data in storage._

For the server:

```lua
lovernetlib = require('lovernet')
lovernet = lovernetlib.new{type=lovernetlib.mode.server}

local storage = lovernet:getStorage()

function love.update(dt)
  storage.data = {}
  for i = 1,100 do
    table.insert(storage.data,math.random())
  end
  lovernet:update(dt)
end
```