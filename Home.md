### More examples

If you use the cursor API to create something cool, open an issue and I will put it here for others to use.

## sticky cursor
credit: [drowning-cat](https://github.com/drowning-cat)

https://private-user-images.githubusercontent.com/119845045/442514439-c4365419-fa13-4488-93a2-9530b14e33e5.mp4

```lua
--- @param dir -1|1 Direction
local lineAddCursor = function(dir)
  local mc = require 'multicursor-nvim'
  local top, bot
  mc.action(function(ctx)
    local query = { enabledCursors = true }
    top = ctx:mainCursor() == ctx:firstCursor(query)
    bot = ctx:mainCursor() == ctx:lastCursor(query)
  end)
  if top == bot or (top and dir == -1) or (bot and dir == 1) then
    mc.lineAddCursor(dir)
  else
    mc.deleteCursor()
  end
end
```