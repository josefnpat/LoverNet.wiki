By updating a server less frequently, you can prioritize data that needs to be sent to the server.

For tips on optimizing for speed, see [[Example: Updating A Server Frequently]].

_In this example, we will inform the server of our mouse position every second_

For the server:

```lua
lovernetlib = require('lovernet')
lovernet = lovernetlib.new{type=lovernetlib.mode.server}
lovernet:addOp('mouse')
lovernet:addValidateOnServer('p',{x='number',y='number'})
lovernet:addProcessOnServer('p',function(self,peer,arg,storage)
  local user = self:getUser(peer)
  user.x, user.y = arg.x, arg.y
end)

function love.update(dt)
  lovernet:update(dt)
end
```

For the client:

```lua
mouse_update = 0

function love.update(dt)
  mouse_update = mouse_update + dt
  if mouse_update >= 1 then
    mouse_update = 0
    lovernet:pushData('mouse',{
      x=love.mouse.getX(),
      y=love.mouse.getY(),
    })
  end
  lovernet:update(dt)
end
```