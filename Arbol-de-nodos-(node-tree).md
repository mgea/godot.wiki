

Godot crear las escenas como un árbol de nodos con estructura jerárquica. 

Por ejemplo, en este árbol: 

![](https://docs.godotengine.org/es/4.x/_images/nodes_and_scene_instances_sprite_node.webp)

Podemos acceder/recuperar la información de sus nodos individuales: 


```gdscript 
var img
var cam

func _ready():
	img = get_node("Sprite2D")
	cam = get_node("Camera2D")
```

Recursos: 

* https://docs.godotengine.org/es/4.x/tutorials/scripting/nodes_and_scene_instances.html