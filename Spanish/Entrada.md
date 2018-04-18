## Teclado

* Ahora mismo deberías saber que hay dos funciones principales en Luna: `setup` y `render`. Hay una función más que puedes usar llamada `input`. El uso de esta función es opcional, ya que es llamada justamente despues que la funcion `render` cada frame, pero puedes utilizarla para mantener tu código ordenado.

* El objetivo de la función `input` es controlar la entrada por teclado o ratón, un ejemplo:
```lua
function input()
  if keys['Left'] then
    -- Hacer algo cuando se pulsa la tecla de dirección izquierda
  end

  if keys['A'] then
    -- Hacer algo cuando la tecla 'A' se pulsa
  end
end
```

* La lista de todas las teclas que Luna controla está [aquí](https://github.com/XyronLabs/Luna/blob/master/resources/luna/lua/luna/core/keys.lua)

## Ratón

* El movimiento del ratón se controla con dos variables: `mouseX` y `mouseY`, las puedes usar en cualquier sitio de tu código.

* Aquí tienes un simple ejemplo de como puedes usarlo:
```lua
local myCircle

...


function render()
  ...
  myCircle:setPos(mouseX, mouseY)
  myCircle:render()
end
```

* Los botones del ratón se controlan de la misma manera que el teclado, debes usar la tabla `mousekeys`.
* Puedes encontrar todos los botones que puedes usar en Luna [aquí](https://github.com/XyronLabs/Luna/blob/master/resources/luna/lua/luna/core/mouse.lua)

***

* **Buen trabajo!** Ya sabes como controlar la entrada en Luna!