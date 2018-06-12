## Teclado

* Ahora mismo deberías saber que hay dos funciones principales en Luna: `setup` y `render`. Hay una función más que puedes usar llamada `input`. La función `render` es llamada cuando se recibe un evento, pero no es obligatorio usarla en todas las aplicaciones

* El objetivo de la función `input` es controlar la entrada por teclado o ratón, un ejemplo:
```lua
function input(event)
  -- Primero comprobar que el evento es la pulsación de una tecla
  if event.type == events.key.pressed then

    -- Después comprobar qué tecla ha sido pulsada
    if keys[event.key] == 'Left' then
    -- Hacer algo cuando se pulsa la tecla de dirección izquierda
    end

    if keys[event.key] == 'A' then
    -- Hacer algo cuando la tecla 'A' se pulsa
    end

  end
end
```

* La lista de todas las teclas que Luna controla está [aquí](https://github.com/XyronLabs/Luna/blob/master/resources/luna/lua/luna/core/keys.lua)

## Ratón

* Puedes obtener información sobre dónde está el cursor, si un botón del ratón ha sido presionado y mucho más

* Aquí tienes un simple ejemplo de como puedes usarlo:
```lua
local myCircle

... -- Setup e inicialización de tu círculo


function render()
  ... -- Otro código podría estar aquí
  myCircle:render()
end

function input()
  -- Primero se comprueba que el evento es un movimiento del ratón
  if event.type == events.mouse.moved then
    -- Después se obtienen las posiciones 'x' e 'y' del evento
    myCircle:setPos(event.x, event.y)
  end
end
```

* Los botones del ratón se controlan de la misma manera que el teclado, debes usar la tabla `mousekeys`.
* Puedes encontrar todos los botones que puedes usar en Luna [aquí](https://github.com/XyronLabs/Luna/blob/master/resources/luna/lua/luna/core/mouse.lua)

***

* **Buen trabajo!** Ya sabes como controlar la entrada en Luna!

# Siguiente paso:
### [Eventos](https://github.com/XyronLabs/Luna/wiki/Eventos)