En Godot Engine, un **Theme** (Tema) es un recurso que define la apariencia visual de toda tu **interfaz de usuario (UI) de forma centralizada**.

Un Theme permite modificar cuatro propiedades principales de los nodos de control (Control nodes):

* Iconos: Las imágenes que usan los checkboxes, flechas de menús desplegables, etc.

* Estilos (StyleBox): Define si un botón tiene bordes redondeados, sombras, texturas o colores planos para diferentes estados (presionado, encima, deshabilitado).

* Fuentes: El tipo de letra (.ttf o .otf) y su tamaño.

* Colores: El color del texto en etiquetas, botones o campos de entrada.

Si se diseña con Temas, se garantiza: 

* Consistencia: Aseguras que todos tus elementos del menús se vean iguales sin esfuerzo.
* Eficiencia: Los cambios se aplican a TODOS los elementos aunque estén en diferentes escenas 
* Jerarquía: Los temas se heredan. Si aplicas un Theme al nodo raíz de tu UI, todos los nodos hijos lo usarán automáticamente a menos que les asignes uno específico (lo que se llama **Theme Override**).


También existe la opción de modificar individualmente propiedades con **Theme Override** 

![](https://forum.godotengine.org/uploads/default/original/2X/6/64ad74b93e27111a98c9fdea8d4f698715f1ca19.png)



## Crear Tema 



## Editor de Tema 


![](https://docs.godotengine.org/en/stable/_images/theme_editor.webp)


##  Temas UI, ejemplos 
 

Ejemplos de temas ya diseñados: https://www.gameart2d.com/freebies.html

![](https://www.gameart2d.com/uploads/3/0/9/1/30917885/freecandybutton_2.jpg)


### Temas: tipografías 

La tipografías también son recursos en Godot. Se añaden directamente en la carpeta de recursos. Los formatos que admite son: 

* ``.ttf`` (TrueType Font): El estándar más compatible y utilizado.
* ``.otf`` (OpenType Font): Similar al TTF, pero suele incluir funciones tipográficas avanzadas (ligaduras, glifos alternativos).
* ``.woff`` y ``.woff2`` (Web Open Font Format): Formatos optimizados para la web que Godot también puede importar perfectamente.
* ``.res`` / ``.tres`` (FontFile de Godot): Puedes importar una imagen de "Sprite Sheet" con letras y configurar un recurso de tipo FontFile manualmente dentro del motor.

Sitios de donde se pueden descargar fuentes: 

* https://www.dafont.com/es/
* https://fonts.google.com/


## Referencias

- Godot Land - Godot Themes (video) https://www.youtube.com/watch?v=TRmKCdjh-DE
- Godot Land - Godo Themes (stylebox, avanzado) https://www.youtube.com/watch?v=0wsdK0jQeic
- Godot Docs (eng) https://docs.godotengine.org/es/4.x/classes/class_stylebox.html 





 