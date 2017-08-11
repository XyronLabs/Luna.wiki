* Descarga la última versión de Luna desde [aquí](https://github.com/XyronLabs/Luna/releases)
* Si utilizas Linux, puedes ejecutar `luna` desde tu terminal en cualquier directorio, en Windows deberás usar `DIRECTORIO_DE_LUNA\luna` para ejecutarlo (o incluirlo al PATH de tu sistema Windows).

***

* Hay dos funciones principales en Luna: **`setup`**, que se ejecuta una sola vez, y **`render`**, que se ejecuta una vez cada frame.

* La primera función de Luna que debes conocer es **`size`**. Tiene tres parámetros: El ancho de la ventana, su altura y finalmente su título. Solo puedes llamar a esta función una vez.

* La segunda función que necesitas conocer es **`clear`**. Esta función es muy simple, se limita a limpiar la pantalla. Debes usarla cada vez que quieras dibujar un nuevo frame.

***

* Crea un archivo llamado `main.lua` con el siguiente código:
```lua
function setup()
    size(1280, 720, "My first Luna app!")
end

function render()
    clear()
end
```

* Guarda el archivo, abre un terminal en el directorio donde has guardado el archivo y ejecuta Luna.
* Deberías ver una ventana negra con las dimensiones y el título escritos en el código: ![Getting started](https://raw.githubusercontent.com/XyronLabs/xyronlabs.github.io/master/img/Luna/Luna_GettingStarted.png)

***

* **Bien hecho!** Has creado tu primera aplicación con Luna!

***

# Siguiente paso:
### [Simple shape rendering](https://github.com/XyronLabs/Luna/wiki/Simple-shape-rendering)