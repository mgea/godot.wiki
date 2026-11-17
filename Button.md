### Contenido

* `Text` : El texto que muestra el botón.
* `Icon` : La imagen (textura) que acompaña al texto.


Botón de interacción que contiene texto e icono. Su apariencia se define mediante [[Themes]]


``Control-> BaseButton -> Button``

![](https://docs.godotengine.org/es/4.x/_images/signals_05_add_button.webp)




Un botón tiene muchas señales a las que puede responder: 

![](https://docs.godotengine.org/es/4.x/_images/signals_11_pressed_signals.webp)

### Comportamiento: 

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

* se elimina ``pass``y se debe poner el código que se debe ejecutar al pulsar (press) el botón  


### Apariencia (themes)

Todas las características de apariencia se pueden definir con un [[Theme]] con el ``Inspector > Control > Themes``


![](https://docs.godotengine.org/en/stable/_images/new_theme.webp)

Se puede re-definir todas las propiedades de apariencia del botón, tales como: 
- color de texto y fondo en estados ``normal``, ``disabled``, ``focus``, ``hover``
- font y tamaño de letra


Esos ajustes del tema se pueden guardar (con extensión ``.tres``) y aplicar a otros elementos 
  



### ToggleButton

Para crear un botón con dos estados (Toggle Button) se puede hacer directamnete con la propiedad ``Toggle Mode``

1) Ir Inspector > sección BaseButton > Activar la casilla `Toggle Mode`

![modo](https://github.com/mgea/godot/blob/main/sonido/toggle_mode.png)

2) Bebemos conectar la señal `toggled(...)` para controlar el estado del botón

![señal](https://github.com/mgea/godot/blob/main/sonido/toggle_signal.png)

```
extends Button

# Precarga las dos imágenes que vas a usar
var icono_on = preload("res://icon_on.png")
var icono_off = preload("res://icon_off.png")


func _on_boton_audio_estado_toggled(toggled_on: bool) -> void:
	if toggled_on:
		$Boton_audio_estado.icon = icono_on  # Cambia al icono de "activado"
		$audio.play().  # reproduce musica
	else:
		$Boton_audio_estado.icon = icono_off # Vuelve al icono original
		$audio.stop() # para musica

```


Ref:
* https://www.youtube.com/watch?v=TRmKCdjh-DE
* https://docs.godotengine.org/en/stable/tutorials/ui/gui_using_theme_editor.html


---
Referencias: 

* https://docs.godotengine.org/en/stable/classes/class_button.html