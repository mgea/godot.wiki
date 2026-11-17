## 


Hay dos tipos de nodos para texto: 

* [Label](https://docs.godotengine.org/es/4.x/classes/class_label.html)
  Hereda de:  ``Control < CanvasItem < Node < Object``
  
* [RichTextLabel](https://docs.godotengine.org/en/stable/classes/class_richtextlabel.html#richtextlabel) Hereda de  ``Control < CanvasItem < Node < Object ``


El texto **se asocia al UI del proyecto**


Ref: https://docs.godotengine.org/en/stable/tutorials/ui/gui_skinning.html

![](https://docs.godotengine.org/en/stable/_images/tank-kings-by-winterpixel-games.png)


Se proporciona un "GUI skinning" (**theme**), que permite personalizar el look & feel de cada componente en el IU 

El tema se configura con los siguientes elementos: 

* Color EL color [color](https://docs.godotengine.org/en/stable/classes/class_color.html#class-color) se usa para texto (fuentes) y backgrounds. Colors can also be used for modulation of controls and icons.

* Font A [font](https://docs.godotengine.org/en/stable/classes/class_font.html#class-font) resource, which is used by controls that display text. Fonts contain most text rendering settings, except for its size and color. On top of that, alignment and text direction are controlled by individual controls.

* Font size. An integer value, which is used alongside a font to determine the size at which the text should be displayed.

Icon

A [texture](https://docs.godotengine.org/en/stable/classes/class_texture2d.html#class-texture2d) resource, which is normally used to display an icon (on a [Button](https://docs.godotengine.org/en/stable/classes/class_button.html#class-button), for example).


## Métodos para manipular una etiqueta: 


El texto a mostrar en la pantalla.

```
void set_text(value: String)

String get_text()

```


Ejemplos: 

```
extends Label

var etiqueta="Hola Mundo"
var x
# Called when the node enters the scene tree for the first time.
func _ready() -> void:
	text = etiqueta

func _process(delta: float) -> void:
	x = get_text() 
	print (x)

```

Si se quiere usar un texto largo con salto de líneas, se puede insertar el carácter especial **/n** o bien se usan las triples comillas: 

```
$Label.text = """Esta es la primera línea.
Esta es la segunda linea
Y esta es la tercera."""
```





## RichTextLabel

Permite crear texto enriquecido con elementos como **BBCode** (abreviatura de Bulletin Board Code) es un lenguaje de marcado ligero que utiliza etiquetas encerradas en corchetes [ ] para dar formato al texto, y se usa en foros antiguos, Discord o incluso Steam. 
Se debe tener activado el BBCode Enabled = true

Algunos códigos interesantes son: 

```
[b]Este texto es negrita[/b]

[i]Este es cursiva[/i]

[color=red]¡Peligro![/color]

[wave] El texto hace una ola [/wave]

```
[wave]: El texto sube y baja.

[shake]: El texto vibra (ideal para diálogos de personajes nerviosos).

[tornado]: Las letras giran en círculos.

[rainbow]: El texto cambia de color constantemente.

https://docs.godotengine.org/es/3.x/tutorials/ui/bbcode_in_richtextlabel.html

## Tipos de Fuentes 

* **Dynamic fonts** (https://docs.godotengine.org/en/stable/tutorials/ui/gui_using_fonts.html#dynamic-fonts)
Godot supports the following dynamic font formats:

  * TrueType Font or Collection (.ttf, .ttc)
  * OpenType Font or Collection (.otf, .otc)
  * Web Open Font Format 1 (.woff)



* **Bitmap fonts** (https://docs.godotengine.org/en/stable/tutorials/ui/gui_using_fonts.html#bitmap-fonts)
Godot supports the BMFont (.fnt) bitmap font format. This is a format created by the [BMFont](https://www.angelcode.com/products/bmfont/) program. Many BMFont-compatible programs also exist, like [BMGlyph](https://www.bmglyph.com/) or web-based [fontcutter](https://github.com/fabienbk/fontcutter).

https://docs.godotengine.org/en/stable/tutorials/ui/gui_using_fonts.html

