
El **Input** es la forma de manejar los eventos que suceden en los dispositivos de entrada (Mouse, teclado...). Lo que hacemos es decir cosas del estilo:
> "cuando pulses la tecla "A" el personaje debe moverse a la izquierda"

Como puede haber más de una entrada para mover un personaje (por ejemplo las 4 flechas de movimiento de teclado), podemos agruparlas todas con un nombre y consultar su estado (*polling*) en cualquier momento con un objeto especial llamada **``Input``** https://docs.godotengine.org/es/4.x/classes/class_input.html#class-input 

Pasos. 

## 1 Configuración del Mapa de Inputs

El Mapa de Inputs (``Input Map``) de Godot es la **herramienta de configuración** que selecciona las acciones físicas (qué teclas y movimientos son a los que se escucha) en acciones lógicas y se le ponen un nombres para usarlo en el código. 

Esta herramienta está disponible en: 

> Menú: Proyecto > Configuración de Proyecto > Ventana de configuración: Mapa de Entrada

* En la ventana de configuración, seleccionamos la pestaña ``Mapa de entrada``

![InputMap](https://github.com/mgea/godot/blob/main/GUI-MoveSprite-Inputs/input-0.png)

* Paso 1: Nombre de la acción

> Las entradas las vamos a organizar en "acciones" con un nombre 

* Paso 2: Añadir dispositivo de entrada 

> Pulsamos en ``+``. y a continuación ya seleccionamos el tipo de evento que puede ser de Teclado/Mouse/Joystick 

* Paso 3: Añadir acciones de inputs seleccionada (teclas necesarias)  
> Al seleccionar p.e. de teclado, seleccionamos las teclas concretas (y si queremos que tengan algún tipo de combinacion() 
> El nombre de las teclas relacionadas con los cursores del teclado son ``Up``, ``Down``, ``Left``y ``Right``


Lo habitual es tener varias teclas asociadas a una "acción" de Input. El resultado quedaría así: 

![mapa inputs](https://github.com/mgea/godot/blob/main/GUI-MoveSprite-Inputs/input-01.png)

Eso es lo que se denomina **Mapa de Inputs** 

En este ejemplo, lo que tenemos son dos acciones diferentes:
> ``mover_sprite`` que tiene cuatro teclas asociadas 

> ``open_gui`` para abrir/cerrar un cuadro de diálogo con la barra espaciadora 










## Recursos 


* Inputs: Documentación de Godot Engine 4.6 https://docs.godotengine.org/es/4.x/tutorials/inputs/input_examples.html
* Video de Inputs personalizados/acciones (Godot3.5) https://www.youtube.com/watch?v=52aG2CLgOck