## Qué es:

![dialogic](https://avatars.githubusercontent.com/u/90567816?s=200&v=4)


Dialogic 2 es un **plugin de Godot para crear Sistemas de diálogo**. 



## Instalación 

Se instala el fichero ZIP como un **plugin**, para ello: 
La ubicación del fichero de Dialogic que hay que descargar se encuentra en: https://github.com/dialogic-godot/dialogic/releases 
* se descomprime y aparecerá una carpeta llamada ``addons`` que se arrastra al sistema de archivos del proyecto nuevo (en ``res://``)
* se activa en opción de menú: ``Proyecto > Configuración del proyecto > Plugins``

Video paso a paso: https://www.youtube.com/watch?v=7PuPU0Mrl_g


## Diálogos  (timeline)

Los diálogos son secuencias de narración donde podemos incrustar en nuestro juego. Se pueden incluir con el editor visual o con editor de texto (https://docs.dialogic.pro/getting-started.html) 
Esta es la ventana principal.

![](https://docs.dialogic.pro/media/timeline_editor.png)


TIPS: 

* **Comenzar diálogo**
  Para comenzar un diálogo (que se llame por ejemplo "dialogo1.dtl"), hay que usar la función: 

  ```
   Dialogic.start("dialogo1")
  ```

  > No se puede poner ni extensión ni path para acceder al fichero 


* **Señales**
  Si queremos conectar con acciones fuera de Dialogic, lo más sencillo es **emitir señales**
  ref: https://docs.dialogic.pro/dialogic-signals.html
  
  Habría que hacer lo siguiente: 
  * Conectar señal (en código gdscript) 

```
func _ready():
     Dialogic.signal_event.connect(_on_dialogic_signal)

func _on_dialogic_signal(argument:String):
    if argument == "pasar_escena3":
        print("Fin del diálogo, hay que saltar a escena 3")
```




## Character 

Son los personajes que hablan. Tienen un nombre, un color, pueden tener diferentes expresiones (y cada una de ellas puede tener asociada una imagen) 

![](https://docs.dialogic.pro/media/character_editor.png)

Las imágenes (**Portraits**) del personaje, idealmente lo mejor es **tener todas las imágenes de un personaje en una carpeta** para que se pueda subir más fácilmente y asignarlas a diferentes expresiones. 
 
Información de cómo usar: https://docs.dialogic.pro/getting-started.html





## Variables 

Hay un panel específico para gestionar variables en Dialogic

![alt](https://github.com/mgea/godot/raw/main/Dialogic_example/Dialogic_var.png)



Se pueden crear variables dentro del diálogo (para tomar decisiones, o recordar datos como nombres) del siguietne modo: 

```gdscript
set {variable_name} = 20
```

Se pueden usar desde fuera (script) con ``Dialogic.VAR``

```gdscript
Dialogic.VAR.my_variable = 20
print(Dialogic.VAR.Group.other_variable)
````


Info: https://docs.dialogic.pro/variables.html



## Eventos   

Los eventos son los  elementos con los que se construye el diálogo

Los eventos más importantes son: 

![alt](https://camo.githubusercontent.com/375051483e0e485cd2d9be816a1a503af94f46da87f39f2bc8aea3760a73c862/68747470733a2f2f646f63732e6469616c6f6769632e70726f2f6d656469612f696e74726f64756374696f6e2f6576656e74732e706e67)



- ``Character`` lo que hace es hacer que aparezca ("join") un personaje (imagen) a la escena. La imagen por defecto aparece en tamaño medio detrás de la zona de diálogo
 
- ``Text`` añadir narración (texto)

- ``Choices`` se pueden crear alternativas en el diálogo (elecciones). Se puede escribir dentro de cada elección o pegar un salto con ``jump`` a una ``label``

- ``Signal`` para emitir una señal que se puede "manejar" desde algún script de Godot 

- ``input_text`` para que el jugador pueda introducir contenido (un valor que puede ser su nombre, etc.)


## Estilo/Layout 

Se refiere a la caja contenedora del diálogo. Por defecto es simplemente una línea sin imágenes. 
 
![](https://github.com/mgea/godot/blob/main/Dialogic_example/estilos_dialogic.png)




Ejemplos: https://github.com/mgea/godot/tree/main/Dialogic_example




-----


### Dialog Manager - alternativa 

![DM](https://raw.githubusercontent.com/nathanhoad/godot_dialogue_manager/v1.x/docs/icon.png)

Existen otras alternativas como Dialog Manager (Nathan Hoad) es un un sistema de diálogo que se incorpora a Godot como plugin (https://godotengine.org/asset-library/asset/3654) 

La instalación: 
* descargar desde aquí versión 3.5 para Godot 4.4.X: https://github.com/nathanhoad/godot_dialogue_manager/releases 

* Información github: https://github.com/nathanhoad/godot_dialogue_manager
* Página del creador: https://dialogue.nathanhoad.net/
 
Comparativa entre Dialog Manger y Dialogic -> Dialogue Manager vs Dialogic: Godot 4 Addons https://www.youtube.com/watch?v=gic0lwYvieQ
