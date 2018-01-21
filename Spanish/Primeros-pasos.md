# Instalación

* Descarga Visual Studio Code desde [aquí](https://code.visualstudio.com/)
* Instala la extension de Luna desde el buscador de VS Code o desde [aquí](https://marketplace.visualstudio.com/items?itemName=ACharLuk.luna-vscode)
* Abre una carpeta, pulsa F1 y selecciona `Create a Luna project`

# Introducción

* Hay dos funciones principales en Luna: **`setup`**, que se ejecuta una sola vez, y **`render`**, que se ejecuta una vez cada frame.

* La primera función de Luna que debes conocer es **`size`**. Tiene tres parámetros: El ancho de la ventana, su altura y finalmente su título. Solo puedes llamar a esta función una vez.

* La segunda función que necesitas conocer es **`clear`**. Esta función es muy simple, se limita a limpiar la pantalla. Debes usarla cada vez que quieras dibujar un nuevo frame.

# A programar!

* Crea un archivo llamado `main.lua` con el siguiente código:
```lua
function setup()
    size(1280, 720, "My first Luna app!")
end

function render()
    clear()
end
```

* Pulsa F12 (Cmd+R en MacOS si F12 no funciona), esto guardará el archivo y ejecutará Luna con el archivo que tienes abierto
* Deberías ver una ventana negra con las dimensiones y el título escritos en el código: ![Getting started](https://raw.githubusercontent.com/XyronLabs/xyronlabs.github.io/master/img/Luna/Luna_GettingStarted.png)

Nota (Windows): Si ves un mensaje que dice que falta MSVCP140.dll, debes instalar esta librería: [Visual C++ Redistributable for Visual Studio 2015 (x86)](https://www.microsoft.com/en-gb/download/details.aspx?id=48145)

***

* **Bien hecho!** Has creado tu primera aplicación con Luna!

***

# Siguiente paso:
### [Simple shape rendering](https://github.com/XyronLabs/Luna/wiki/Simple-shape-rendering)