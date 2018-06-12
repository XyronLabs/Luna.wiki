# This page is still being written, thank you for your patience :)

# Events
- All events are passed to the `input` function as a table, with different properties according to the event
- You always have the `type` property to check the event type, it can be one of the following: ``

## Keyboard

- `key.pressed`: Triggers every time a keyboard key is pressed
  + `key`: The keycode of the key pressed as a number, you can use string.char() to convert it to a character

- `key.released`: Triggers every time a keyboard key is released
  + `key`: The keycode of the key released as a number, you can use string.char() to convert it to a character

- `text_entered`: Triggers when a character is typed, do not confuse with `key.pressed` or `key.typed`, if you press Shift + 1, you will get two key pressed events, but only one text entered event returning the character '!'
  + `character`: The character that was typed

## Mouse
- `mouse.button.pressed`: Triggers when a mouse button is pressed
  + `button`: Which button was pressed

- `mouse.button.released`: Triggers when a mouse button is released
  + `button`: Which button was released

- `mouse.moved`: Triggers when you move the mouse while it is in the window
  + `x`: X location of the mouse pointer
  + `y`: Y location of the mouse pointer

- `mouse.scrolled`: Triggers when the mouse wheel (vertical or horizontal) is scrolled
  + `direction`: `vertical` or `horizontal`, most mice only have vertical scroll wheel
  + `delta`: Number of ticks the wheel has moved (positive is up, negative is down)

- `mouse.left`: Triggers when the mouse leaves the window
- `mouse.entered`: Triggers when the mouse enters the window

## Joystick
- `joystick.button.pressed`:
  + `id`: Identifier of the joystick
  + `button`: Which button was pressed

- `joystick.button.released`:
  + `id`: Identifier of the joystick
  + `button`: Which button was released

- `joystick.moved`:
  + `id`: Identifier of the joystick
  + `axis`: Axis on which the joystick moved
  + `position`: Position on the axis, from -100 to 100

- `joystick.connected`:
  + `id`: Identifier of the joystick

- `joystick.disconnected`:
  + `id`: Identifier of the joystick

## Other
- `focus.lost`: Triggers when the window becomes inactive

- `focus.gained`: Triggers when the window becomes active

- `resized`: Triggers when the window is resized or maximized
  + `width`: New width of the window
  + `height`: New height of the window