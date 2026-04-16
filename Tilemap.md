Un **TileMap** es un sistema potente y eficiente para diseñar niveles en 2D utilizando una rejilla (grid). En lugar de colocar cada imagen (como el suelo, una pared o un árbol) como un objeto individual, usas un "pincel" para pintar pequeños bloques reutilizables llamados Tiles (teselas o azulejos).


Los dos componentes principales son: 

* **TileMap** (El Nodo): Es el lienzo donde "pintas" el nivel. Define el tamaño de la rejilla y organiza las capas.

* **TileSet** (El Recurso): Es la paleta de colores o el "estuche" de piezas. Aquí es donde importas tu imagen (spritesheet) y le dices a Godot qué partes son sólidas, cuáles tienen animaciones o cuáles emiten partículas.



Las capas en Godot 4 se organizan como capas con información diferente: 


* **Terrenos** (`Terrain` / Autotiling): Es una de las mejores funciones. Si pintas un camino, el sistema elige automáticamente las esquinas y los bordes correctos para que el dibujo encaje perfectamente.

* Capas de Datos (`Custom Data Layers`): Información de datos  (por ejemplo: "tile es de fuego" o "este tile es resbaladizo") y leerlo desde tu código de personaje (avanzado)

* **Y-Sort**: Orden (delante / detrás) 


Ref: Video [TileMaps en Godot 4](https://forum.godotengine.org/t/tilemaps-en-godot-4/69204) 

Recursos-Diseño : https://cainos.itch.io/ 


![cainos resources](https://img.itch.zone/aW1nLzU5MDY2MTIucG5n/315x250%23c/NEN0HY.png)
Link: https://cainos.itch.io/pixel-art-platformer-village-props




