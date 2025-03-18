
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

Todas las características de apariencia se pueden definir con un [[Theme]] que se puede definir en las propiedades de control del botón.  

![](https://docs.godotengine.org/en/stable/_images/new_theme.webp)



Ref:
* https://www.youtube.com/watch?v=TRmKCdjh-DE
* https://docs.godotengine.org/en/stable/tutorials/ui/gui_using_theme_editor.html


---
Referencias: 

* https://docs.godotengine.org/en/stable/classes/class_button.html