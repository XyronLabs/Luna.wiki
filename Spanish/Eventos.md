# Eventos
- Todos los eventos se pasan a la función `input` como una tabla, con diferentes propiedades dependiendo del evento
- Siempre está la propiedad `type` para comprobar el tipo de evento, que puede ser uno de los siguientes:

## Teclado

- `key.pressed`: Se ejecuta cada vez que se pulsa una tecla
  + `key`: El código de la tecla pulsada en forma de número, puedes usar string.char() para convertirlo a un carácter

- `key.released`: Se ejecuta cada vez que se deja de pulsar una tecla
  + `key`: El código de la tecla pulsada en forma de número, puedes usar string.char() para convertirlo a un carácter

- `text_entered`: Se ejecuta cuando se introduce un carácter, no se debe confundir con `key.pressed` o `key.typed`, si se pulsa Mayúscula + 1, se reciben dos eventos `key.pressed`, pero solo uno `text_entered` con el carácter '!'
  + `character`: El carácter que se ha introducido

## Ratón

- `mouse.button.pressed`: Se ejecuta al pulsar un botón del ratón
  + `button`: El botón que se ha pulsado

- `mouse.button.released`: Se ejecuta al dejar de pulsar un botón del ratón
  + `button`: El botón que se ha dejado de pulsar

- `mouse.moved`: Se ejecuta al mover el cursor dentro de la ventana
  + `x`: Posición X del cursor
  + `y`: Posición Y del cursor

- `mouse.scrolled`: Se ejecuta cuando se gira una rueda del ratón (vertical or horizontal)
  + `direction`: `vertical` o `horizontal`, la mayoría de ratones solo tienen rueda vertical
  + `delta`: Número de ticks que se ha movido la rueda (positivo es hacia arriba, negativo es hacia abajo)

- `mouse.left`: Se ejecuta cuando el cursor sale de la ventana
- `mouse.entered`: Se ejecuta cuando el cursor entra en la ventana

## Mando/Joystick

- `joystick.button.pressed`:
  + `id`: Identificador del joystick
  + `button`: El botón que se ha pulsado

- `joystick.button.released`:
  + `id`: Identificador del joystick
  + `button`: El botón que se ha dejado de pulsar

- `joystick.moved`:
  + `id`: Identificador del joystick
  + `axis`: Eje en el que se ha movido el joystick
  + `position`: Posición en el eje, desde -100 hasta 100

- `joystick.connected`:
  + `id`: Identificador del joystick

- `joystick.disconnected`:
  + `id`: Identificador del joystick

## Otros

- `focus.lost`: Se ejecuta cuando la ventana pasa a estar inactiva

- `focus.gained`: Se ejecuta cuando la ventana pasa a estar activa

- `resized`: Se ejecuta al redimensionar o maximizar la ventana
  + `width`: Nuevo ancho de la ventana
  + `height`: Nueva altura de la ventana