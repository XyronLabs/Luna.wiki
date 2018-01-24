#### Puedes añadir nuevas propiedades a tus objetos, pero las siguientes son básicas:

* Rectángulo (rectangleShape)
  - x: posición X del objeto, predeterminado = 0
  - y: posición Y del objeto, predeterminado = 0
  - width: Ancho del rectángulo, predeterminado = 0
  - height: Altura del rectángulo, predeterminado = 0

* Elipse (ellipseShape)
  - x: posición X del objeto, predeterminado = 0
  - y: posición Y del objeto, predeterminado = 0
  - Puedes asignar el radio de dos maneras:
    + radius: Radio de la elipse, predeterminado = 0, asignará `xradius` y `yradius` al valor de `radius`, útil para círculos
    + xradius and yradius: Asignar manualmente el tamaño de la elipse

* Caja de texto (textbox)
  - x: posición X del objeto, predeterminado = 0
  - y: posición Y del objeto, predeterminado = 0
  - text: El texto que quieres mostrar, predeterminado = ""

***

#### Hay algunas propiedades opcionales que puedes utilizar:

* Rectangle and Ellipse
  - color: Color del objecto, predeterminado = colors.white
  - texture Dirección de la textura que deseas usar, predeterminado = nil

* Textbox
  - color: Color del texto, predeterminado = colors.white
  - size: Tamaño del texto, predeterminado = 12

***

# Siguiente paso:
### [Object oriented rendering: Methods](https://github.com/XyronLabs/Luna/wiki/Renderizado-avanzado-métodos)