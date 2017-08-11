* This is the next step to simple shape rendering. **Object-oriented shape rendering** lets you use classes and properties to render your shapes. These classes let you do more advanced stuff with your shapes, like setting a texture to it!

* The code for rendering a circle at 100, 100 with radius 20 and using red color in simple shape rendering would look like this:
```lua
function setup()
    size(1280, 720, "My first Luna app!")
end

function render()
    clear()

    color(colors.red)
    circ(100, 100, 20)
end
```

* Changing the code to use object-oriented shape rendering would look like this:
```lua
local myCircle1

function setup()
    size(1280, 720, "My first Luna app!")

    myCircle1 = circle:new{ x = 100, y = 100, radius = 20, color = colors.red }
end

function render()
    clear()

    myCircle1:render()
end
```
* The result will be exactly the same:
![OOSR_1](https://raw.githubusercontent.com/XyronLabs/xyronlabs.github.io/master/img/Luna/Luna_OOSR_1.png)

***

* As you can see, you now have a variable holding your shape, and you can add certain properties to it. Right now it may seem more difficult, but it will become really useful when you want to change or add any new properties to your shape!

***

* **Great!** You now have a basic understanding of how **object-oriented shape rendering** works!

***

# Next step:
### [Object oriented shape rendering: Properties](https://github.com/XyronLabs/Luna/wiki/Object-oriented-shape-rendering:-Properties)