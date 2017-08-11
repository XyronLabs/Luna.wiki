* Get the latest release of Luna from the [Download Page](https://github.com/XyronLabs/Luna/releases)
* If you use Linux, you can run the `luna` command from anywhere in your terminal, in Windows you have to use `PATH_TO_LUNA_DIR\luna` to run it (or include it in the PATH variable of your Windows system).

***

* There are two main functions in Luna: **`setup`**, which runs only once, and **`render`**, which runs every frame until you close the window.

* The first Luna function you need to know is **`size`**. It has three parameters: The width of the window, the height of the window and finally its title. You can only run this function once.

* The second function you must know is **`clear`**. This is a really simple function with no parameters that clears the screen. You should use it every time you want to render a new frame.

***

* Create a file called `main.lua` with this code:
```lua
function setup()
    size(1280, 720, "My first Luna app!")
end

function render()
    clear()
end
```

* Save it, open a terminal in the same folder you saved the file and run Luna
* You should see a black window with the dimensions and the title you have set: ![Getting started](https://raw.githubusercontent.com/XyronLabs/xyronlabs.github.io/master/img/Luna/Luna_GettingStarted.png)

***

* **Well done!** You created your very first Luna application!

***

# Next step:
### [Simple shape rendering](https://github.com/XyronLabs/Luna/wiki/Simple-shape-rendering)