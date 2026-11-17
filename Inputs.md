
El **Input** es la forma de manejar los eventos que suceden en los dispositivos de entrada (Mouse, teclado...). Lo que hacemos es decir cosas del estilo:
> "cuando pulses la tecla "A" el personaje debe moverse a la izquierda"

POdemos asignar  más de una entrada para la misma acción  (por ejemplo la tecla "A" y "K" sirven para mover el objeto ala izquierdas), podemos agruparlas todas con un nombre y consultar su estado (*polling*) en cualquier momento con un objeto especial llamada **``Input``** https://docs.godotengine.org/es/4.x/classes/class_input.html#class-input 

Pasos. 

## 1 Configuración del Mapa de Inputs

El Mapa de Inputs (``Input Map``) de Godot es la **herramienta de configuración** que selecciona las acciones físicas (qué teclas y movimientos son a los que se escucha) en acciones lógicas y se le ponen un nombres para usarlo en el código. 

Esta herramienta está disponible en: 

> Menú: Proyecto > Configuración de Proyecto > Ventana de configuración: Mapa de Entrada

* En la ventana de configuración, seleccionamos la pestaña ``Mapa de entrada``

![InputMap](https://github.com/mgea/godot/blob/main/GUI-MoveSprite-Inputs/input-0.png)

* Paso 1: Nombre de la acción

> Las entradas las vamos a organizar en "acciones" con un nombre 

* Paso 2: Añadir dispositivo de entrada 

> Pulsamos en ``+``. y a continuación ya seleccionamos el tipo de evento que puede ser de Teclado/Mouse/Joystick 

* Paso 3: Añadir acciones de inputs seleccionada (teclas necesarias)  
> Al seleccionar p.e. de teclado, seleccionamos las teclas concretas (y si queremos que tengan algún tipo de combinacion() 
> El nombre de las teclas relacionadas con los cursores del teclado son ``Up``, ``Down``, ``Left``y ``Right``


Lo habitual es tener varias teclas asociadas a una "acción" de Input. Podemos 'personalizar la acción' con todas las entradas que van a tener el mismo efecto. El resultado quedaría así: 

![mapa inputs](https://github.com/mgea/godot/blob/main/GUI-MoveSprite-Inputs/input-personalizado.png)

> acción ``open_gui`` para abrir/cerrar un cuadro de diálogo con la barra espaciadora 

> acción ``mover_sprite_izda`` para mover personaje con cualquiera de las teclas definidas.

También podemos usar el **Mapa de Inputs Integrado** que es una configuración habitual que se puede usar directamente con nombres que ya existen por defecto. Por ejemplo si la activamos (opción ``mostrar acciones integradas``) veremos todas las que exiten. Por ejemplo para mover hacia la derecha ya está definido como ``ui_left`` 

![mapa inputs](https://github.com/mgea/godot/blob/main/GUI-MoveSprite-Inputs/input-integradas.png)

## 2 Comportamiento de la acción

En este caso, cuando se escribe el script, las acciones se pondrán en la función ``process`` que se ejecuta contínuamente, y cuando detecte que se ha pulsado esa combinación, realizará la acción deseada (mediante **polling**) 

```
func _process(delta: float) -> void:
	if Input.is_action_pressed("ui_right"):
		sprite2d.position.x = sprite2d.position.x +1 
	if Input.is_action_pressed("ui_left"):
		sprite2d.position.x = sprite2d.position.x -1 
	if Input.is_action_pressed("ui_up"):
		sprite2d.position.y = sprite2d.position.y -1 
	if Input.is_action_pressed("ui_down"):
		sprite2d.position.y = sprite2d.position.y +1 
```





## 3 Otras alternativas para eventos de entrada 

El modo que hemos visto se denomina **polling** y consiste en muestrear cada pocos milisegundos que ese evento ha sucedido. Hay otra altenativa mediante un sistema de  **callbacks** (funciones que el motor llama automáticamente cuando algo sucede).

Para ello, habría que usar la función: 

```
extends Node

func _input(event):
	print(event.as_text())
```

Como por ejemplo: 

```
extends Node

func _input(event):
	if event is InputEventMouseButton:
		print("posición del mouse es: ", event.position)
```

* Más info en: https://docs.godotengine.org/es/4.x/tutorials/inputs/input_examples.html
* Eventos de ratón: https://docs.godotengine.org/en/stable/tutorials/inputs/inputevent.html





## Recursos 


* Inputs: Documentación de Godot Engine 4.6 https://docs.godotengine.org/es/4.x/tutorials/inputs/input_examples.html
* Video de Inputs personalizados/acciones (Godot3.5) https://www.youtube.com/watch?v=52aG2CLgOck