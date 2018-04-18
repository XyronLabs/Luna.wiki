## Keyboard input

* Right now you should know that there are two main functions in Luna: `setup` and `render`. There is one more function you can use called `input`. The use of this function is optional, as the `input` function gets called right after the `render` function each frame, but you can use it if you want to have cleaner code.

* The objective of the `input` function is to handle keyboard input, it works like this:
```lua
function input()
  if keys['Left'] then
    -- Do something when the left arrow is pressed
  end

    if keys['A'] then
    -- Do something when the 'a' key is pressed
  end
end
```

* You can see all the keys that you can use in Luna [here](https://github.com/XyronLabs/Luna/blob/master/resources/luna/lua/luna/core/keys.lua)

## Mouse input

* Mouse movement input is handled with two variables: `mouseX` and `mouseY`, which you can use anywhere in your code.

* This is an example on how you can use it:
```lua
local myCircle

...


function render()
  ...
  myCircle:setPos(mouseX, mouseY)
  myCircle:render()
end
```

* Mouse keys are handled the same way as the keyboard, you just need to use the `mousekeys` table.
* You can see all the mouse keys that you can use in Luna [here](https://github.com/XyronLabs/Luna/blob/master/resources/luna/lua/luna/core/mouse.lua)

***

* **Awesome job!** You now know how to handle input in Luna!