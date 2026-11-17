Las señales (signals) en Godot es un sistema de gestión de los eventos. Su funcionamiento es como un _sistema de notificaciones_ o una alarma. Los nodos emiten señales cuando un evento ocurre. Esta característica te permite hacer que nodos se comuniquen sin dificultarte escribiéndolos en el código. Eso te da un montón de flexibilidad en como estructuras tu escena.

Cada Nodo de Godot ya vienen con señales incorporadas.

* Button: tiene la señal ``pressed``.

* Timer: tiene la señal ``timeout``.

* Area2D: tiene la señal ``body_entered``.

Las señales que se pueden emitir por cada Nodo están en el panel ``Señales``

![alt](https://docs.godotengine.org/es/4.3/_images/signals_11_pressed_signals.webp)






## Señales personalizadas 


Se pueden crear nuevas señales siguiendo esa lógica (conectar "eventos" generados en un nodo con "acciones" que los reciben en otro lugar)


```gdscript
extends Node2D

signal terminado_juego  # Señal simple

signal signal_dialogar (personaje) # Señal con datos
```

Para crear señales personalizadas, hay que seguir tres pasos: **Definir**, **Conectar** y **Emitir**.


### 1 Definir 

Consiste en declarar la señal al inicio del script (como si fuese una variable más) `` signal mi_signal``


```gdscript
extends Node2D

# crear una señal con argumento: nombre de personaje: string
signal signal_dialogar (personaje)

```



### 2 Conectar	

Se indica qué función se debe ejecutar cuando se recibe la señal. ``nodo.mi_signal.connect(_on_evento)```

```gdscript
extends Node2D

# Called when the node enters the scene tree for the first time.
# Conectamos con una función
func _ready() -> void:
	# conectamos las señales de los dialogables
	$dialogable_oso.signal_dialogar.connect(_on_personaje_hablando)
	$dialogable_pingu .signal_dialogar.connect(_on_personaje_hablando)

# definimos la función lo que tiene que hacer 
func _on_personaje_hablando(nombre):
	print("El personaje " + nombre + " ha empezado a hablar.")
	if (nombre=="oso"):
		Dialogic.start("dialogo_oso")
	if (nombre=="pingu"):
		Dialogic.start("dialogo_pingu")

```

### 3 Emitir	

Lanzar la señal cuando pase algo con ``mi_signal.emit()``

```gdscript
extends Node2D

# comprueba "siempre" si se ha hecho click con el ratón para lanzar dialogo
func _process(delta: float) -> void:
	# comprueba si pulsa ESPACIO 
	if Input.is_action_just_pressed("ui_accept") and player_inside:
		# comenzar diálogo al pulsar espacio-> se emite una señal con el nombre del personaje
		signal_dialogar.emit(nombre_objeto)

```


EJEMPLOS: 

* [Dialog Open](https://github.com/mgea/godot/tree/main/Dialogic_open) Movemos personaje y abrimos diálogo al estar junto a un objeto. Hace uso de señales personalizable para abrir diferentes diálogos a partir de un objeto genérico ``dialogable`` cada instancia es un objeto con personaje y diálogo distinto.  


(ref: https://docs.godotengine.org/es/stable/getting_started/introduction/key_concepts_overview.html)

(ref. https://docs.godotengine.org/es/stable/getting_started/step_by_step/nodes_and_scenes.html)




Ref: 
https://docs.godotengine.org/es/stable/getting_started/introduction/key_concepts_overview.html#signals


