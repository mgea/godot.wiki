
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


GUI skinning (or theming), es el método de personalizar la apariencia de los controles. Esas características se almacenan en un recurso [Theme](https://docs.godotengine.org/en/stable/classes/class_theme.html#class-theme) resource. Un proyecto Godot tiene un tema por defecto que se puede personalizar.

Se puede crear un nuevo tema (new theme) o sobreescribir algunas propiedades del existente (Override)

* Editor de tema 

![](https://docs.godotengine.org/en/stable/_images/theme_editor.webp)

Algunas de las propiedades más habituales son: 

* Color  
* Font
* Font size


Se pueden guardar en un fichero con extensión ``.tres`` y aplicarlo a otros componentes. 



----
Referencias:


Ref: https://docs.godotengine.org/en/stable/tutorials/ui/index.html


