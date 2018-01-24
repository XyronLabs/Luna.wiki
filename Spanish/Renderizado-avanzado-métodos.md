* Métodos comunes
  - render(): Renderiza el objeto en pantalla
  - setPos(x, y): Setter para las propiedades 'x' e 'y', puedes poner `nil` si solo quieres cambiar una.
  - setOrigin(x, y): Definir el punto de origen de las transformaciones.
  - setRotation(angle): Rotar el objeto desde el punto de origen. angle = [0-360)
  - setColor(color): Setter para la propiedad 'color'.

* Rectángulo
  - setSize(width, height): Setter para las propiedades 'width' y 'height', puedes poner `nil` si solo quieres cambiar una.
  - setTexture(texture_path): Setter para la propiedad 'texture'.
  - collide(other_rectangle): Devuelve true si los rectangulos colisionan, sino devuelve false.

* Elipse
  - setRadius(xradius, yradius): Setter para las propiedades 'xradius' y 'yradius', si solamente pasas xradius cambiará ambos.
  - setTexture(texture_path): Setter para la propiedad 'texture'.
  - dist(other_circle): Devuelve la distancia entre los centros de las elipses.
  - collide(other_circle): Devuelve true si los circulos colisionan, sino devuelve false.

* Textbox
  - setText(some_text): Setter para la propiedad 'txt'.
  - setSize(text_size): Setter para la propiedad 'size'.