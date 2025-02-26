

Godot dispone de una funciones "virtuales" que inicialmente no hacen nada por defecto y se pueden redefinir. 

Las más importantes son:


* ``_ready():``     Called when the node is added to the scene tree

* ``_init():``     Called when the node is added to the scene tree


* ``_process(delta):`` Called every frame.

* ``_physics_process(delta):`` Called every physics frame. Physics runs at a fixed frame rate to ensure consistency in the simulation.

* ``_input(event):`` Called for every input event.

* ``_unhandled_input(event):`` Called for every input event not consumed by _input().

* ``_enter_tree():`` Called when the node enters the scene tree, before _ready().


Solo existen para sobreescribirse por el diseñador. Inicialmente aparecen así 

 
```
func _init():
    pass
```




##  Referencia

* [Godot Notifications](https://docs.godotengine.org/en/stable/tutorials/best_practices/godot_notifications.html#godot-notifications)
* [Virtual functions ](https://docs.godotengine.org/en/latest/tutorials/scripting/overridable_functions.html)
