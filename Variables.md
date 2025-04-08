Las variables es un método de almacenar datos 


Algunas acciones importantes son: 

## Exportar variables 


Para exportar variables (que se puedan manejar desde desde el **inspector**) se deben declarar usando el prefijo **@export**

`` @export var nombre="jugador" ``

sintaxis: https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/gdscript_exports.html



## Variables globales 

Las variables globales que queremos usarlas entre diferentes escenas, se hace creando un fichero gdscript con su definición (sin métodos) y a continuación se carga en **propiedades de configuración del proyecto** como **fichero global **


![](https://docs.godotengine.org/en/latest/_images/autoload_example.webp)


