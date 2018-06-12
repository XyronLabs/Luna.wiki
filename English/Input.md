## Keyboard input

* Right now you should know that there are two main functions in Luna: `setup` and `render`. There is one more function you can use called `input`. The `input` function gets called when an event is received and handles it, but it is not required for every application

* The objective of the `input` function is to handle keyboard, mouse, joysticks and other inputs, here is an example:
```lua
function input(event)
  -- First check if the event is a keypress
  if event.type == events.key.pressed then

    -- Then check what key was pressed
    if keys[event.key] == 'Left' then
      -- Do something when the left arrow is pressed
    end

    if keys[event.key] == 'A' then
      -- Do something when the 'a' key is pressed
    end

  end
end
```

* You can see all the avaliable keys in Luna [here](https://github.com/XyronLabs/Luna/blob/master/resources/luna/lua/luna/core/keys.lua)

## Mouse input

* You can get information about where the cursor is located, if a mouse button was pressed/released and much more

* This is an example on how you can use it:
```lua
local myCircle

... -- Setup and initialize your circle


function render()
  ... -- Other rendering code may be here
  myCircle:render()
end

function input()
  -- First check if the event is a mouse movement
  if event.type == events.mouse.moved then
    -- Then get the 'x' and 'y' locations from the event
    myCircle:setPos(event.x, event.y)
  end
end
```

* Mouse keys are handled the same way as the keyboard, you just need to use the `mousekeys` table.
* You can see all the avaliable mouse keys in Luna [here](https://github.com/XyronLabs/Luna/blob/master/resources/luna/lua/luna/core/mouse.lua)

***

* **Awesome job!** You now know how to handle input in Luna!

# Next step:
### [Events](https://github.com/XyronLabs/Luna/wiki/Events)