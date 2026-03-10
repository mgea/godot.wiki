
**GDScript** es un lenguaje de programación utilizado para crear videojuegos con el motor de juegos [Godot](https://godot.land/que-es-godot-engine/) Engine, es un lenguaje es muy parecido a **python** o **Javascript** además es muy fácil de aprender y utilizar, ya que se enfoca en la simplicidad y la eficiencia.


Aquí puedes practicar con el GDScript Playground: https://gdscript-online.github.io/


## Sintaxis

https://docs.godotengine.org/es/3.5/tutorials/scripting/gdscript/gdscript_basics.html


GDScript se basa en Python. Esto significa que no usa llaves {} para cerrar bloques de código, sino espacios o tabulaciones.  Aquí (https://ellibrodepython.com/sintaxis-python) se pueden ver algunas de las características principales como por ejemplo:

* Si una línea está dentro de una función, debe llevar un ``Tab``. Esto mantiene el código limpio y legible a la fuerza.
* Los bloques, al igual que en Python, los bloques de código no se definen con llaves { } ni con palabras clave como end. Se definen exclusivamente mediante la indentación (sangría) y los dos puntos ``:``

* Cada línea es una sentencia 

```
var a = 5
var b = 3
var c  = a + b
print(c)
```





### Variables

En Godot (específicamente en GDScript), las variables son contenedores de información que puedes manipular. Hay diferentes tipos de variables dependiendo del tipo de información que almacena 

Para declarar una variable usamos la palabra clave **var**

```Python
var vida = 100          # Entero (int)
var nombre = "Héroe"    # Cadena (String)
var velocidad = 5.5     # Decimal (float)
var vivo = true         # Booleano (bool)
```
 


### Comentarios 

Si empieza la linea con ``# `` es un comentario 

``# mi primer programa``



### Bloques

Aquí tienes las reglas de oro para estructurar tus bloques:

1. La estructura básica
Para abrir un bloque (ya sea una función, un condicional o un bucle), debes terminar la línea superior con dos puntos : y la siguiente línea debe tener un Tab (o 4 espacios) de sangría.

```Python
func _ready():
    # Este es el inicio del bloque de la función
    print("Hola, Godot")
    if true:
        # Este es un bloque dentro de otro bloque (anidado)
        print("Esto está indentado dos veces")
    # Al volver atrás en la sangría, el bloque del 'if' termina
    print("Esto sigue estando dentro de _ready, pero fuera del if")
```


2. Tipos de bloques comunes

Bloques de **Funciones**.  Las funciones son bloques de código que realizan una tarea específica, y pueden ser llamadas o ejecutadas cuando se necesiten. Se escriben con la palabra reservada **func**, con una lista de argumentos entre paréntesis y con la sintaxis de un bloque

```
func hola():
	print('hola mundo')	
```
Define el cuerpo de lo que hará una función.

```Python
func calcular_resultado(puntos):
    var total = puntos * 2
    return total
```

Bloques Condicionales (if, elif, else)
Controlan el flujo lógico. Los **bloques de código** se realizan con **indentación** (4 espacios), recordar poner ":"  

```
if (a>b): 
   print (a)
else:
   print("es mayor b ", b)
 
```

```Python
if vida <= 0:
    morir()
else:
    continuar_peleando()
```

Bloques de Bucles (for, while) para repetir acciones.

```Python
for i in range(3):
    print("Intento número: ", i)
```



### Funciones

Las funciones son bloques de código que realizan una tarea específica, y pueden ser llamadas o ejecutadas cuando se necesiten. Se escriben con la palabra reservada **func**, con una lista de argumentos entre paréntesis y con la sintaxis de un bloque. Se pueden crear nuevas o usar unas predefinidas que tiene un comportamiento (las funciones callbacks)

Las Funciones "Mágicas" (Callbacks) que contiene cada objeto **Nodo**. Godot ya tiene definidas unas funciones básicas para el manejo de cada Nodo. Debes aprender cuándo se ejecuta cada una:

``_ready():``  Se ejecuta una sola vez cuando el nodo entra en la escena (ideal para configurar vida, nombres, etc.).

``_process(delta):`` Se ejecuta en cada frame (unas 60 veces por segundo). Se usa para cosas visuales.

``_physics_process(delta):`` Se ejecuta a un ritmo constante. Es donde debe ir siempre el movimiento y la física para que el juego no vaya más rápido en monitores potentes.












<br> 

## Referencias:

Vamos a seguir el curso básico de GDScript para Godot https://godot.land/curso-de-gdscript-basico-para-godot/ (https://github.com/mgea/godot/wiki/godot.land) 
 
* Qué es GDScript 
  * https://godot.land/curso-de-gdscript-basico-para-godot/
  * https://docs.godotengine.org/es/4.x/tutorials/scripting/gdscript/gdscript_advanced.html  

* GDScript Playground: https://gdscript-online.github.io/
* Referencia lenguaje en Youtube:  https://www.youtube.com/watch?v=BMSbN8to__s&list=PLgI0I_tQQ38LFw7SZX2U3S-eKT-FrC1-Y&index=2
* Canal youtube: https://www.youtube.com/@devmark404
