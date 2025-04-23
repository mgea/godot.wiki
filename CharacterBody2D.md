Un nodo de tipo CharacterBody2D permite crear un personaje con propiedades de colisión y movimiento. Normalmente se usa para crear el player. 


* ``Node2D > CollisioIbject2D> PhysicsBody2D>CharacterBody2D``

Otro objeto similar pero para objetos estáticos o NPC (non playable characters) es: 

* ``Node2D > CollisioIbject2D> PhysicsBody2D>StaticBody2D``


Normalmente puede contener:
*  una sola imagen, [Ejemplo](https://github.com/mgea/godot/tree/main/moveSprite)

![](https://camo.githubusercontent.com/53d4e49d57bc710dd0a0ab882a1e83fc0fad98c1426505e2922af0032e1b3d38/68747470733a2f2f646f63732e676f646f742e636f6d6d756e6974792f5f696d616765732f6b627363656e652e77656270)

* o bien un nodo con animaciones (de sprite) [Ejemplo](https://github.com/mgea/godot/blob/main/moveanimatedSprite/)

![](https://github.com/mgea/godot/raw/main/moveanimatedSprite/animatedPlayer.png)


### Forma de colisión (ColisionShape)

Además, habrá que incluir una zona (rectabgular, ovalada, o forma libre) que defina la zona de colisión


### Camara2D 

Se puede asociar un nodo ``Camera2D`` para que la escena siga al personaje. 

Video explicativo: https://www.youtube.com/watch?v=9q7sd1aBBBY



## Movimiento 

Se deben **activar** las siguientes combinaciones de teclado para mover sprite, em ``Proyecto>Configuración>Mapa de Entrada`` (activar buit-in actions)

Por último, en el script asociado al ``CharacterBody2D`` habrá que definir el movimiento en función de la velocidad y teclas pulsadas (4 direcciones). 

```
extends CharacterBody2D

@export var speed = 400

func get_input():
	var input_direction = Input.get_vector("left", "right", "up", "down")
	velocity = input_direction * speed

func _physics_process(delta):
	get_input()
	move_and_slide()

```


* move_and_slide() es una función de un ``CharacterBody2D`` que permite mover el objeto teniendo en cuenta las colisiones (zonas prohibidas) 

