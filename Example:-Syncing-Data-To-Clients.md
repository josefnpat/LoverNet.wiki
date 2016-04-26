To keep data updated with the client, we use revision ids on entity objects. We do this by adding and comparing revision ids to content.

_In this example, we will synchronize entities with start x/y/time and target x/y._

For the server:

```lua
socket = require "socket"
lovernetlib = require "lovernet"
lovernet = lovernetlib.new{type=lovernetlib.mode.server}

-- Add time sync
lovernet:addOp('t')
lovernet:addProcessOnServer('t',function(self,peer,arg,storage)
  return socket.gettime()
end)

-- Get board updates
lovernet:addOp('u')
lovernet:addValidateOnServer('u',"number")
lovernet:addProcessOnServer('u',function(self,peer,arg,storage)
  local ret = {}
  for _,unit in pairs(storage.units) do
    if unit.i >= arg then
      table.insert(ret,unit)
    end
  end
  return ret
end)

local storage = lovernet:getStorage()
storage.units = {}

storage.unit_index = 1

for i = 1,100 do

  local unit =  {}
  unit.i = storage.unit_index
  unit.id = i
  unit.x = math.random(10,800-10)
  unit.y = math.random(10,600-10)
  unit.tx = math.random(10,790)
  unit.ty = math.random(10,590)
  unit.t = socket.gettime()

  table.insert(storage.units,unit)
end

function love.update(dt)

  local storage = lovernet:getStorage()

  if storage.units then
    for _,unit in pairs(storage.units)

      local time = socket.gettime()

      local difft = time - unit.t
      local distance = math.sqrt(
        (unit.tx-unit.x)^2 +
        (unit.ty-unit.y)^2 )
      local amp = math.min(1,difft * unit.s / distance)

      if amp == 1 then
        storage.unit_index = storage.unit_index + 1
        unit.t = time
        unit.tx = arg.x
        unit.ty = arg.y
        unit.i = storage.unit_index
      end

    end
  end

  lovernet:update(dt)
end
```


For the client:

```lua
lovernetlib = require "lovernet"
lovernet = lovernetlib.new()

lovernet:addOp('t')
lovernet:addOp('u')

units = {}

function love.draw()

  for _,unit in pairs(units) do
    love.graphics.setColor(255,255,255,63)
    if unit.tx and unit.ty then
      love.graphics.line(unit.x,unit.y,unit.tx,unit.ty)
    end
    love.graphics.circle("line",unit.x,unit.y,4)
    love.graphics.setColor(255,255,255)
    love.graphics.circle("line",unit.cx,unit.cy,8)
  end

end

function love.update(dt)

  -- Request updates to the board with the latest board index
  lovernet:sendData('u',unit_index)

  if lovernet:getCache('u') then
    for _,unit in pairs(lovernet:getCache('u')) do
      unit_index = math.max(unit_index,unit.i+1)
      units[unit.id] = unit
    end
    lovernet:clearCache('u')
  end

  -- Todo: sync every five seconds + figure out skew from ping
  lovernet:sendData('t')

  time = lovernet:getCache('t') or time

  if time then

    time = time + dt

    for _,unit in pairs(units) do
      if unit.tx and unit.ty then

        local difft = time - unit.t
        local distance = math.sqrt(
          (unit.tx-unit.x)^2 +
          (unit.ty-unit.y)^2 )
        local amp = math.min(1,difft * 100 / distance)
        unit.cx = unit.x + (unit.tx - unit.x) * amp
        unit.cy = unit.y + (unit.ty - unit.y) * amp

        if amp == 1 then
          lovernet:pushData("m",{
            id=unit.id,
            x=math.random(10,790),
            y=math.random(10,590),
          })
        end

      end
    end

  end

  lovernet:update(dt)

end
```