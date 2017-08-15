#### You can add any property to your object, but these are needed for each of them:

* Rectangle (rectangleShape)
  - x: X position of the object, default = 0
  - y: Y position of the object, default = 0
  - width: Width of the rectangle, default = 0
  - height: Height of the rectangle, default = 0

* Ellipse (ellipseShape)
  - x: X position of the object, default = 0
  - y: Y position of the object, default = 0
  - You can set the radius in two different ways:
    + radius: Radius of the ellipse, default = 0, will set `xradius` and `yradius` to the value of `radius`, useful for circles
    + xradius and yradius: Manually set the size of the ellipse

* Textbox (textbox)
  - x: X position of the object, default = 0
  - y: Y position of the object, default = 0
  - text: The string of text you want to display, default = ""

***

#### There are some optional properties you can use:

* Rectangle and Ellipse
  - color: Color of the object, default = colors.white
  - texture Path to the texture you want to use, default = nil

* Textbox
  - color: Color of the text, default = colors.white
  - size: Size of the text, default = 12

***

# Next step:
### [Object oriented rendering: Methods](https://github.com/XyronLabs/Luna/wiki/Object-oriented-rendering:-Methods)