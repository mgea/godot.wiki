




**Editor de Godot:** Contiene todo lo necesario para el desarrollo mediante **paneles**

![../../_images/editor_intro_editor_empty.webp](https://docs.godotengine.org/es/4.x/_images/editor_intro_editor_empty.webp)




## Paneles

**Editor de Godot:** Contiene todo lo necesario para el desarrollo

- **Viewport:** This is where you’ll see the parts of your game as you’re working on them.
- **Main Menu:** Here you can save and load files, edit project settings, and search for help.
- **Workspaces:** At the center-top, you can switch between working in the 2D, 3D, or Script workspaces. You start in 3D.
- **Playtest Buttons:** These buttons let you launch and control your game when testing.
- **Docks:** On both sides are a number of docks where you can view game items and set their properties.
- **Bottom Panel** Contiene varias herramientas de apoyo al proyecto: output, debugger, audio, animation, shader editor...

![paneles](https://kidscancode.org/godot_recipes/3.x/img/g101_01_03.png?width=500)

Los Docks más importantes son: 

- **Scene:** En esta Jerarquía de componentes


- **FileSystem:** Carpeta con recursos
- **Inspect:** Propiedades objeto actual
    






Ref: [kidscancode.org g101 start](https://kidscancode.org/godot_recipes/3.x/g101/start/101_02/index.html)


--

By default, along the window's top edge, it features **main menu** on the left, **workspace** switching buttons in the center (active workspace is highlighted), and **playtest** buttons and the **Movie Maker Mode** toggle on the right:

![../../_images/editor_intro_top_menus.webp](https://docs.godotengine.org/es/4.x/_images/editor_intro_top_menus.webp)

Ref. https://docs.godotengine.org/es/4.x/getting_started/introduction/first_look_at_the_editor.html


This toolbar changes based on the context and selected node. Here is the 2D toolbar:
![../../_images/editor_intro_toolbar_2d.webp](https://docs.godotengine.org/es/4.x/_images/editor_intro_toolbar_2d.webp)


A los lados del viewport, se encuentran los **paneles empotrables**. En la parte inferior se encuentra el **panel inferior**.

### Filesystem

Let's look at the docks. The **FileSystem** dock lists your project files, including scripts, images, audio samples, and more:

![../../_images/editor_intro_filesystem_dock.webp](https://docs.godotengine.org/es/4.x/_images/editor_intro_filesystem_dock.webp)



The **Scene** dock lists the active scene's nodes:

![../../_images/editor_intro_scene_dock.webp](https://docs.godotengine.org/es/4.x/_images/editor_intro_scene_dock.webp)


The **Inspector** allows you to edit the properties of a selected node:
![../../_images/editor_intro_inspector_dock.webp](https://docs.godotengine.org/es/4.x/_images/editor_intro_inspector_dock.webp)


<br>


## Bottom Panel 

### Output panel

Muestra los errores y las salidas directas a consola con la función para escribir mensaje ``print ("hola mundo)`` 

![](https://docs.godotengine.org/en/latest/_images/overview_output.webp)


### Debugger panel 

### Audio panel 

### Animation panel 

Panel para crear animaciones con línea de tiempo 

![](https://docs.godotengine.org/en/latest/_images/animation_animation_panel_overview.webp)

### Shader Editor panel 

## Workspaces 

La ventana central se alternan diferentes entornos de diseño (2D/3D) y de comportamiento (Scripts)

### 2D Workspace 

Use the 2D workspace for all types of games and to build interfaces. Press F1 to access it.


![](https://docs.godotengine.org/en/3.1/_images/editor_ui_intro_editor_04_2d_workspace.png)

### 3D Workspace 


3D workspace, you can work with meshes, lights, and design levels for 3D games. Press F2 to access it.
![](https://docs.godotengine.org/en/3.1/_images/editor_ui_intro_editor_05_3d_workspace.png)

### Script Workspace

The Script workspace is a complete code editor with a debugger, rich auto-completion, and built-in code reference. Press F3 to access it, and F4 to search the reference.

![](https://docs.godotengine.org/en/3.1/_images/editor_ui_intro_editor_06_script_workspace_expanded.png)



## Recursos

* [Kids can code 101](https://kidscancode.org/godot_recipes/3.x/g101/start/101_01/index.html)
* Godot docs. https://docs.godotengine.org/en/3.1/getting_started/step_by_step/intro_to_the_editor_interface.html


