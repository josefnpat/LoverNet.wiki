To send data to the server once, we simply and blindly send information to the server to process.

_In this example, we will inform the server what our name is._

For the server:

```lua
lovernetlib = require('lovernet')
lovernet = lovernetlib.new{type=lovernetlib.mode.server}
lovernet:addOp('whoami')
lovernet:addValidateOnServer('whoami',{name='string'})
lovernet:addProcessOnServer('whoami',function(self,peer,arg,storage)
  local user = self:getUser(peer)
  user.name = arg.name
end)

function love.update(dt)
  lovernet:update(dt)
end
```

For the client:

```lua
lovernetlib = require('lovernet')
lovernet = lovernetlib.new()
lovernet:addOp('whoami')

lovernet:pushData('whomai','Dennis Ritchie')

function love.update(dt)
  lovernet:update(dt)
end
```