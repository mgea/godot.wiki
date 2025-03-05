
Las escenas son una agrupación jerárquica de nodos. Cuando se guarda, tiene extensión .tscn 
Una vez guardadas, las escenas funcionan como nuevos tipos de nodos en el editor que se pueden agregar como si fuese una instancia de un nodo complejo. En la escena aparece como un solo nodo con sus partes internas ocultas.
https://docs.godotengine.org/es/4.x/getting_started/step_by_step/nodes_and_scenes.html


## Cambiar de escena manualmente 


Usar la función: 

``get_tree.change_scene_to_file(res://)``



Si lo vamos a hacer varias veces, se puede exportar la variable (de la siguiente escena) para editarla desde el editor

``@export var escena_next:PackedScene``

Se puede asocia a un botón 






Ejemplo: https://www.youtube.com/watch?v=RMdf60IAxY0

https://docs.godotengine.org/en/latest/tutorials/scripting/change_scenes_manually.html






## Uso de Vistas 

[[Viewports]]