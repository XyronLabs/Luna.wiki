# This page is still being written, thank you for your patience :)

# Events
- All events are passed to the `input` function as a table, with different properties according to the event
- You always have the `type` property to check the event type, it can be one of the following: ``

## Keyboard

- `key.pressed`: Fires every time a keyboard key is pressed
  + `key`: The keycode of the key pressed as a number, you can use string.char() to convert it to a character

- `key.released`: Fires every time a keyboard key is released
  + `key`: The keycode of the key released as a number, you can use string.char() to convert it to a character

- `text_entered`: Fires when a character is typed, do not confuse with `key.pressed` or `key.typed`, if you press Shift + 1, you will get two key pressed events, but only one text entered event returning the character '!'
  + `character`: The character that was typed

## Mouse
- `mouse.button.pressed`:
  + `button`:

- `mouse.button.released`:
  + `button`:

- `mouse.moved`:
  + `x`:
  + `y`:

- `mouse.scrolled`:
  + `direction`:
  + `delta`:

- `mouse.left`:
- `mouse.entered`:

## Joystick
- `joystick.button.pressed`:
  + `id`:
  + `button`:

- `joystick.button.released`:
  + `id`:
  + `button`:

- `joystick.moved`:
  + `id`:
  + `axis`:
  + `position`:

- `joystick.connected`:
  + `id`:

- `joystick.disconnected`:
  + `id`:

## Other
- `focus.lost`:

- `focus.gained`:

- `resized`:
  + `width`:
  + `height`: