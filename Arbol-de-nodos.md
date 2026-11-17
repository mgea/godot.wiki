

Godot crea las escenas como un árbol de nodos con estructura jerárquica. 

Por ejemplo, en este árbol: 

![](https://docs.godotengine.org/es/4.x/_images/nodes_and_scene_instances_sprite_node.webp)

Podemos acceder/recuperar la información de sus nodos individuales: 


## Acceder a Nodos padres 

Puede ser útil si se almacena un contador, variable, etc. 

```

# Padre.gd 
extend Node2D
var speed=100

# Clild.gd 
extend Sprite2D

func _ready():
   var y = get_parent().speed

```

Otra opción es crear una señal en nodo hijo a una función del padre.


## Get Nodes 

```gdscript 
var img
var cam

func _ready():
	img = get_node("Sprite2D")
	cam = get_node("Camera2D")
```


También podemos hacer referencia a contenido de esos nodos (hijos) usando el nombre del nodo con un **$** delante. Por ejemplo, para establecer la posición del Sprite2D, se podría hacer así (desde un script asociado a Node2D):

```gdscript
func _ready():
    $Sprite2D.position.x = 100
    $Sprite2D.position.y = 50

```  

## UniqueName

Por ejemplo, si no es un nodo hijo (está en otra parte del árbol de nodos), queremos acceder a ``redButton`` desde Script en ``Control``:

![alt](https://docs.godotengine.org/en/latest/_images/percent.webp)


Si no son nodos "hijos" podemos hacer uso de la propiedad ``%UniqueName`` (Nombres Únicos). Hay que PREVIAMENTE seleccionar el nodo y con el mebú de botón derecho poner activo: ``%Acceso como nombre único`` 

Y se puede acceder desde cualquiera de estos dos formas:

```gdscript
get_node("%RedButton").text = "Hello"
%RedButton.text = "Hello" # Shorter syntax
```


Más info: https://docs.godotengine.org/en/latest/tutorials/scripting/scene_unique_nodes.html




Recursos: 

* https://docs.godotengine.org/es/4.x/tutorials/scripting/nodes_and_scene_instances.html