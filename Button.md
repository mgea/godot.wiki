
Botón de interacción que contiene texto e icono. Su apariencia se define mediante [[Themes]]


``Control-> BaseButton -> Button``

![](https://docs.godotengine.org/es/4.x/_images/signals_05_add_button.webp)

Un botón tiene muchas señales a las que puede responder: 

![](https://docs.godotengine.org/es/4.x/_images/signals_11_pressed_signals.webp)


Para usar esas señales a las que puede responder, hay que hacer: 
* En primer lugar, asociar al botón un script (añadir) 
* Una vez añadido, se selecciona la señal ([->pressed) dentro del inspector del botón (pestaña Nodo)

Al conectar "señal" con "script", aparecerá una función del tipo: 

```
extends Button

func _ready():
	print("Hello world!") 

func _on_pressed() -> void:
	pass # Replace with function body.

```

Comportamiento: 
* se elimina ``pass``y se debe poner el código que se debe ejecutar al pulsar (press) el botón  


https://docs.godotengine.org/en/stable/classes/class_button.html