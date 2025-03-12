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



## Tipos de Fuentes 

* **Dynamic fonts** (https://docs.godotengine.org/en/stable/tutorials/ui/gui_using_fonts.html#dynamic-fonts)
Godot supports the following dynamic font formats:

  * TrueType Font or Collection (.ttf, .ttc)
  * OpenType Font or Collection (.otf, .otc)
  * Web Open Font Format 1 (.woff)



* **Bitmap fonts** (https://docs.godotengine.org/en/stable/tutorials/ui/gui_using_fonts.html#bitmap-fonts)
Godot supports the BMFont (.fnt) bitmap font format. This is a format created by the [BMFont](https://www.angelcode.com/products/bmfont/) program. Many BMFont-compatible programs also exist, like [BMGlyph](https://www.bmglyph.com/) or web-based [fontcutter](https://github.com/fabienbk/fontcutter).

https://docs.godotengine.org/en/stable/tutorials/ui/gui_using_fonts.html

