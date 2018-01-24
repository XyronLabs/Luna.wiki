* La manera más fácil de empezar a dibujar formas en Luna es usando **renderizado simple&** con estas funciones: `line`, `ellipse`, `rect`, `text` y `color`
* Cada función necesita distintos parámetros:
  + line( start_x, start_y, end_x, end_y )
  + ellipse( position_x, position_y, x_radius, y_radius )
  + rect( position_x, position_y, width, height )
  + text( string, text_size, position_x, position_y )
  + color( rgba_color )
    - Puedes escoger colores así: `color(colors.red)` o `color(0xFF0000FF)`
    - Algunos colores ya están definidos [aquí](https://github.com/XyronLabs/Luna/blob/master/res/lua/luna/core/colors.lua)

***

* Aquí tienes un ejemplo de lo que puedes hacer:
```lua
function setup()
    size(1280, 720, "My first Luna app!")
end

function render()
    clear()

    line(0, 0, 100, 250)

    color(colors.red)
    ellipse(400, 200, 50, 50)

    color(colors.green)
    rect(800, 50, 160, 90)

    text("Hello!", 32, 800, 600)
end
```

* El resultado es este:
![Renderizado simple](https://raw.githubusercontent.com/XyronLabs/xyronlabs.github.io/master/img/Luna/Luna_SimpleShapeRendering_1.png)

***

* **Felicidades!** Ya sabes como usar renderizado simple en Luna!

***

# Siguiente paso:
### [Renderizado avanzado (orientación a objetos)](https://github.com/XyronLabs/Luna/wiki/Renderizado-avanzado)