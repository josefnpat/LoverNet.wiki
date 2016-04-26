_Todo: test code samples._

## Sending Data To The Client Once

To send data to the client once, we request the server to do this. We send an empty request, and the server will respond appropriately.

_In this example, we will ask the server what version it is running._

For the server:

```lua
lovernetlib = require('lovernet')
lovernet = lovernetlib.new{type=lovernetlib.mode.server}
lovernet:addOp('version')
lovernet:addProcessOnServer('version',function(self,peer,arg,storage)
  return '1.0'
end)

function love.update(dt)
  lovernet:update(dt)
end
```

For the client:

```lua
lovernetlib = require('lovernet')
lovernet = lovernetlib.new()
lovernet:addOp('version')

lovernet:pushData('version')

function love.update(dt)
  if lovernet:getCache('version') then
    assert( lovernet:getCache('version') == '1.0', 'Version Mismatch!' )
  end
  lovernet:update(dt)
end
```
## Sending Data To The Server Once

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

## Queuing Data To Server

LoverNet decides when data should be sent and received over the network, but as a user this is transparent. To queue data, you will treat the sent data as a stack.

_In this example, we will inform the server of every mouse press._

For the server:

```lua
lovernetlib = require('lovernet')
lovernet = lovernetlib.new{type=lovernetlib.mode.server}
lovernet:addOp('c') -- (c)lick .. use single character to reduce bandwidth
lovernet:addValidateOnServer('c',{x='number',y='number',b='number'})
lovernet:addProcessOnServer('c',function(self,peer,arg,storage)
  local user = self:getUser(peer)
  user.clicks = user.clicks or {}
  table.insert(user.clicks,{
    x=arg.x,
    y=arg.y,
    button=arg.b,
  })
end)

function love.update(dt)
  lovernet:update(dt)
end
```

For the client:

```lua
lovernetlib = require('lovernet')
lovernet = lovernetlib.new()
lovernet:addOp('c')

function love.mousepressed(x,y,button)
  lovernet:pushData('c',{x=x,y=y,b=button})
end

function love.update(dt)
  lovernet:update(dt)
end
```

## Queuing Data To Client


Chat example

## Sending Latest Data To Server

To send the server the latest data that is available from a user, we clear the data stack before pushing data so that only the latest entry is sent when lovernet updates.

_In this example, we will inform the server of the current mouse position._

For the server:

```lua
lovernetlib = require('lovernet')
lovernet = lovernetlib.new{type=lovernetlib.mode.server}
lovernet:addOp('p') -- (p)oint .. use single character to reduce bandwidth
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
lovernetlib = require('lovernet')
lovernet = lovernetlib.new()
lovernet:addOp('p')

function love.update(dt)
  lovernet:clearData('p')
  lovernet:pushData('p',{
    x=love.mouse.getX(),
    y=love.mouse.getY(),
  })
  lovernet:update(dt)
end
```

## Sending Latest Data To Client

Telling folks about other users

## Syncing Data To Clients

To keep data updated with the client, we use revision ids on entity objects. We do this by adding and comparing revision ids to content.

_In this example, we will inform the server of the current mouse position._

For the server:

```lua
lovernetlib = require('lovernet')
lovernet = lovernetlib.new{type=lovernetlib.mode.server}
lovernet:addOp('p') -- (p)oint .. use single character to reduce bandwidth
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
lovernetlib = require('lovernet')
lovernet = lovernetlib.new()
lovernet:addOp('p')

function love.update(dt)
  lovernet:clearData('p')
  lovernet:pushData('p',{
    x=love.mouse.getX(),
    y=love.mouse.getY(),
  })
  lovernet:update(dt)
end
```

## Sending Latest Data To Clients



## Updating A Server Infrequently

Checking for new chat messages

## Updating A Server Frequently

Checking the movement and rotation of a player

## Server Side Processing

Adding confetti

## Client Side Processing

Show all the available

## Process users ?