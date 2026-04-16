Un **TileMap** es un sistema potente y eficiente para diseñar niveles en 2D utilizando una rejilla (grid). En lugar de colocar cada imagen (como el suelo, una pared o un árbol) como un objeto individual, usas un "pincel" para pintar pequeños bloques reutilizables llamados Tiles (teselas o bloques).

  ![cainos resources](https://img.itch.zone/aW1nLzU5MDY2MTIucG5n/315x250%23c/NEN0HY.png)
  - Link: https://cainos.itch.io/pixel-art-platformer-village-props


Los dos componentes principales son: 

* **TileMap** (El Nodo): Es el lienzo donde "pintas" el nivel. Define el tamaño de la rejilla y organiza las capas.

* **TileSet** (El Recurso): Es la paleta de colores o el "estuche" de piezas. Aquí es donde importas tu imagen (spritesheet) y le dices a Godot qué partes son sólidas, cuáles tienen animaciones, colisiones o emiten partículas.


## Creación del mundo con TilemapLayer

###  Tilemap 


- Recursos de Tilemap Sheets: https://itch.io/game-assets/free/tag-tilemap
- Ejemplo:
  

### Configurar TileMapLayer

Creamos un nodo de tipo ``Node2D>TileMapLayer`` y en la propiedad ``TileSet`` indicamos que vamos a crear uno nuevo (1) 


![TilemapConfig](https://github.com/mgea/godot/blob/main/Player-NPC-Tilemap/tilemapLayer-config.png)

Una vez creado, nos **aparece en la ventana inferior dos nuevos paneles**: 

* ``TileMap`` para organizar un archivo grande que contiene todas las imágenes (SpriteSheet) en bloques individuales para crear el mundo. Ahí se pueden añadir:
  
  *  Colisiones (Qué cuadritos son sólidos y cuáles no), para ello hay que activar una capa física (**phiyical layer**) (2)
  *  Terrenos (Auto-tiling),
  *  Animaciones (Tiles que cambian de frame p.e. agua que fluye) y
  *  Capas de datos ( información personalizada,  (p.e. tiles con datos de tipo "peligro" que quita vida).

* ``TileSet`` para "dibujar" el contenido de los bloques en tu escena final (como si fuese un pincel)


### Panel TileSet

En el panel **TileSet** se hace la configuración de las piezas antes de pintar. Los pasos por orden son: 

* **Configuración de Textura (Setup)** Al importar la imagen se define cómo se divide para crear el _Atlas_: Seleccionas la imagen y Godot identifica los cuadros automáticamente. Se puede elegir qué partes de la imagen son tiles usables y cuáles ignorar (como espacios vacíos).

![TilesetPanel](https://github.com/mgea/godot/blob/main/Player-NPC-Tilemap/Tileset_panel.png)


* **Capas de Física** (Physics Layers)

Se pueden añadir capas que definan elementos de cuadros como elementos de colisión (pintando en esa capa). También se pueden asignar máscaras para que ciertos ciertos tiles bloqueen al un personaje (jugador) pero dejen pasar otros, usando las Collision Layers.


* Otros: como Datos Personalizados (Custom Data Layers), Animaciones de Tiles, etc. 



----


Ejemplo en: https://github.com/mgea/godot/tree/main/Player-NPC-Tilemap

Ref: Tutorial Video [TileMaps en Godot 4](https://forum.godotengine.org/t/tilemaps-en-godot-4/69204) 

Recursos-Diseño : https://itch.io/game-assets/free/tag-tilemap








