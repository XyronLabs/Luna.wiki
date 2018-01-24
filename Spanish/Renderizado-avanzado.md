* Este es el siguiente paso al renderizado simple. **Renderizado avanzado** te permite usar clases y propiedades para renderizar tus objetos. Estas clases te permiten utilizar métodos más avanzados, como asignarle una textura a tu objeto!

* El código para renderizar una elipse en 100, 100 con radio 20 y usando el color rojo en renderizado simple sería así:
```lua
function setup()
    size(1280, 720, "My first Luna app!")
end

function render()
    clear()

    color(colors.red)
    ellipse(100, 100, 20, 20)
end
```

* Si adaptamos el codigo para usar renderizado avanzado quedaría así:
```lua
local myCircle1

function setup()
    size(1280, 720, "My first Luna app!")

    myCircle1 = ellipseShape:new{ x = 100, y = 100, radius = 20, color = colors.red }
end

function render()
    clear()

    myCircle1:render()
end
```
* El resultado será exactamente el mismo:
![OOSR_1](https://raw.githubusercontent.com/XyronLabs/xyronlabs.github.io/master/img/Luna/Luna_OOSR_1.png)

***

* Como puedes ver, ahora tienes una variable con tu objeto, y puedes asignarle ciertas propiedades. Ahora mismo parecerá más comlpicado, pero será realmente útil cuando tengas muchos objetos con propiedades distintas o quieras añadir alguna propiedad nueva!
***

* **Genial!** Ahora ya tienes un conocimiento básico de como funciona el **renderizado avanzado**!

***

# Siguiente paso:
### [Renderizado avanzado: propiedades](https://github.com/XyronLabs/Luna/wiki/Object-oriented-rendering-Properties)