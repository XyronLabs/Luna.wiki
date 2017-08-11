* The easiest way to start drawing shapes in Luna is using **simple shape rendering** with these functions: `line`, `circ`, `rect`, `text` and `color`
* Each function need different parameters:
  + line( start_x, start_y, end_x, end_y )
  + circ( position_x, position_y, radius )
  + rect( position_x, position_y, width, height )
  + text( string, text_size, position_x, position_y )
  + color( rgba_color )
    - You can set colors like this: `color(colors.red)` or `color(0xFF0000FF)`
    - Some colors are already defined [here](https://github.com/XyronLabs/Luna/blob/master/res/lua/colors.lua)

***

* Here's an example of what you can do:
```lua
function setup()
    size(1280, 720, "My first Luna app!")
end

function render()
    clear()

    line(0, 0, 100, 250)

    color(colors.red)
    circ(400, 200, 50)

    color(colors.green)
    rect(800, 50, 160, 90)

    text("Hello!", 32, 800, 600)
end
```

* The result looks like this:
![Simple shape rendering](https://raw.githubusercontent.com/XyronLabs/xyronlabs.github.io/master/img/Luna/Luna_SimpleShapeRendering_1.png)

***

* **Congratulations!** You now know how to use simple shape rendering in Luna!

***

# Next steps:
### [Object oriented shape rendering](https://github.com/XyronLabs/Luna/wiki/Object-oriented-shape-rendering)  
### [Input](https://github.com/XyronLabs/Luna/wiki/Input)