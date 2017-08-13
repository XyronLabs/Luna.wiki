* Rectangle
  - render(): Renders the object on screen
  - setPos(x, y): Setter for 'x' and 'y' properties, you can use `nil` if you only want to change one.
  - setSize(width, height): Setter for 'width' and 'height' properties, you can use `nil` if you only want to change one.
  - setColor(color): Setter for 'color' property.
  - setTexture(texture_path): Setter for 'texture' property.
  - collide(other_rectangle): Return true if the two rectangles are colliding, otherwise it returns false.

* Circle
  - render(): Renders the object on screen
  - setPos(x, y): Setter for 'x' and 'y' properties, you can use `nil` if you only want to change one.
  - setRadius(width, height): Setter for 'radius' property.
  - setColor(color): Setter for 'color' property.
  - setTexture(texture_path): Setter for 'texture' property.
  - dist(other_circle): Returns the distance between the centers of the circles.
  - collide(other_circle): Return true if the two circles are colliding, otherwise it returns false.

* Textbox
  - render(): Renders the object on screen
  - setPos(x, y): Setter for 'x' and 'y' properties, you can use `nil` if you only want to change one.
  - setText(some_text): Setter for 'txt' property.
  - setColor(color): Setter for 'color' property.
  - setSize(text_size): Setter for 'size' property.