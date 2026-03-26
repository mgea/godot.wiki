
Un ``Panel`` es un nodo de **Control** que actúa como contenedor visual o "caja" para agrupar elementos del UI y darles un fondo sólido o decorado. TAmbién hay una versión responsive  que es ``PanelContainer`` (se adapta al tamaño de elementos que contiene)

Si queremos que sea una capa independiente del resto (que se superpone al contenido 2D) debemos usar un nodo **CanvasLayer**, 

``CanvasLayer`` crea capas de renderizado independientes. Tiene las propiedades: 

* ``void hide()`` # Oculta Capa de canvas.

* ``void show()`` # Muestra Capa de Canvas


La forma habitual de crear el panel de UI es así: 

![HUD con CanvasLayer](https://github.com/mgea/godot/raw/main/HUD/HUD.png)


Ejemplo: Creación de HUD -> https://github.com/mgea/godot/tree/main/HUD





