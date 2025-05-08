Las variables es un método de almacenar datos 

* Información en [video cómo usar las variables de Godot](https://godot.land/godot-gdscript-variables/) 
* Video explicativo de [tipos de datos en godot](https://godot.land/godot-gdscript-tipos-de-datos/) 

Ejemplos: 
```
var numero = 1    # numero se comporta como un dato de tipo numérico entero 
var nombre = "juan" # nombre es una variable que almacena un texto (definido entre comillas)

# acciones que se pueden hacer dentro del script de godot


numero = numero + 3  
print(numero)               # el resultado es 4
print (nombre + " ruiz")    # el resultado es "juan ruiz"

```

## Sandbox para hacer pruebas 

En https://gdscript-online.github.io/  tenemos un espacio de "juego" para probar cómo funcionan los tipos y el resultado que se produce
 




Algunas acciones importantes son: 

## Exportar variables 


Para exportar variables (que se puedan manejar desde desde el **inspector**) se deben declarar usando el prefijo **@export**

`` @export var nombre="jugador" ``

sintaxis: https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/gdscript_exports.html

* video explicativo de [variables export](https://godot.land/godot-gdscript-variables-export/)


## Variables globales 

Las variables globales que queremos usarlas entre diferentes escenas, se hace creando un fichero gdscript con su definición (sin métodos) y a continuación se carga en **propiedades de configuración del proyecto** como **fichero global**


![](https://docs.godotengine.org/en/latest/_images/autoload_example.webp)

> Video explicativo de [cómo crear variables globales](https://www.youtube.com/watch?v=sc-tEPdLZhk)


## Escenas globales 

Se pueden incluir tanto variables globales (en ficheros .gd) como escenas (.tscn) para tener **componentes globales** que se pueden usar desde cualquier escena. Un ejemplo de uso de escenas globales es crear **sonido de fondo global**, guardando una escena que contenga el ``AudioStreamPlayer`` con los audios y funciones para activar (play, pause, volumen...) que se puedan llamar desde cualquier sitio. 

En el siguiente ejemplo se puede ver en detalle de cómo hacerlo -> [sonido global](https://github.com/mgea/godot/tree/main/sonido)  
![](https://github.com/mgea/godot/blob/main/sonido/sonido_global2.png)



