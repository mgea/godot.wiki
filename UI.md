
UI (Interfaz de Usuario) / GUI (INterfaz gráfico de Usuario) 

<br>  

##  Control Nodes

Godot tiene nodos específicos de tipo ``Control``  que permiten construir el Interfaz de Usuario (UI) https://docs.godotengine.org/en/stable/classes/class_control.html#class-control

Los nodos se pueden clasificar en dos tipos: 

* Nodos de **contenido** 

  * [Buttons](https://docs.godotengine.org/en/stable/classes/class_button.html#class-button) de diferentes estilos

    * [[Button]]
    * [[CheckButton]]
  * [Labels](https://docs.godotengine.org/en/stable/classes/class_label.html#class-label)

  * [LineEdits](https://docs.godotengine.org/en/stable/classes/class_lineedit.html#class-lineedit) and [TextEdits](https://docs.godotengine.org/en/stable/classes/class_textedit.html#class-textedit)


* Nodos de **layout** 
  * [BoxContainers](https://docs.godotengine.org/en/stable/classes/class_boxcontainer.html#class-boxcontainer)
  * [Popups](https://docs.godotengine.org/en/stable/classes/class_popup.html#class-popup)

<br> 

## GUI skinning and themes

https://docs.godotengine.org/en/stable/tutorials/ui/gui_skinning.html

GUI skinning (or theming), which allows you to customize the look of every control in your user interface, including your custom controls.

The skinning system is driven by the [Theme](https://docs.godotengine.org/en/stable/classes/class_theme.html#class-theme) resource. Every Godot project has an inherent default theme that contains the settings used by the built-in control nodes.

### Themes

Items que se pueden definir en un tema:

* **Color**  
> A [color](https://docs.godotengine.org/en/stable/classes/class_color.html#class-color) value, which is often used for fonts and backgrounds. Colors can also be used for modulation of controls and icons.

* **Constant**. 
> An integer value, which can be used either for numeric properties of controls (such as the item separation in a [BoxContainer](https://docs.godotengine.org/en/stable/classes/class_boxcontainer.html#class-boxcontainer)), or for boolean flags (such as the drawing of relationship lines in a [Tree](https://docs.godotengine.org/en/stable/classes/class_tree.html#class-tree)).

* **Font** 
> A [font](https://docs.godotengine.org/en/stable/classes/class_font.html#class-font) resource, which is used by controls that display text. Fonts contain most text rendering settings, except for its size and color. On top of that, alignment and text direction are controlled by individual controls.

Font size

An integer value, which is used alongside a font to determine the size at which the text should be displayed.

Icon

A [texture](https://docs.godotengine.org/en/stable/classes/class_texture2d.html#class-texture2d) resource, which is normally used to display an icon (on a [Button](https://docs.godotengine.org/en/stable/classes/class_button.html#class-button), for example).

StyleBox

A [StyleBox](https://docs.godotengine.org/en/stable/classes/class_stylebox.html#class-stylebox) resource, a collection of configuration options which define the way a UI panel should be displayed. This is not limited to the [Panel](https://docs.godotengine.org/en/stable/classes/class_panel.html#class-panel) control, as styleboxes are used by many controls for their backgrounds and overlays.

Different controls will apply StyleBoxes in a different manner. Most notably, focus styleboxes are drawn as an overlay to other styleboxes (such as normal or pressed) to allow the base stylebox to remain visible. This means the focus stylebox should be designed as an outline or translucent box, so that its background can remain visible.


----
Referencias:


Ref: https://docs.godotengine.org/en/stable/tutorials/ui/index.html