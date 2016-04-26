To use a different SerDes, monkey patch `lovernet._encode`, `lovernet._decode` and `lovernet._serdes`.

For example to use `json` instead of `bitser`:

_Note: it will behove you to use a serializer that supports sparse arrays_

```lua
lovernetlib = require "lovernet"
local lovernet = lovernetlib.new()

-- an example using json4lua
lovernet._serdes = require "json"

lovernet._encode = function(self,input)
  return self._serdes.encode(input)
end

lovernet._decode = function(self,input)
  local success,errmsg self._serdes.decode(input)
  return success,errmsg
end
```