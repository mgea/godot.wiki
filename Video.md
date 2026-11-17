Godot supports video playback with the [VideoStreamPlayer](https://docs.godotengine.org/en/latest/classes/class_videostreamplayer.html#class-videostreamplayer) node.



## Formato de video soportado en Godot


Godot es capaz de reproducir vídeos, pero con un número limitado de formatos:  

* Soporta formato **OGG Theora** (videos con extensión .ogv) que es un estándar abierto. [Wikipedia](https://es.wikipedia.org/wiki/Ogg) 

* WebM (.webm): Soportado en versiones modernas de Godot (4.x), ideal para videos con transparencia (canal alfa).

* Godot no reproduce .mp4 o .mov de forma nativa por defecto debido a patentes de software. Debes convertir a otros formatos 

OGG Theora todavía es un formato no habitual, por lo que se necesitará de algún convertidor para pasar del formato MPEG (.mp4) a OGG (.ogv). Se puede hacer con:

- utilidades online en internet, como [convertio](https://convertio.co/es/)
- web online: https://video.online-convert.com/es/convertir-a-ogv
- utilidad ffmpeg para convertir entre formatos. https://www.ffmpeg.org/ 





### VideoStreamPlayer 

Godot permite manejar video con el nodo ``VideoStreamPlayer``.  Es el equivalente al AudioStreamPlayer pero para archivos visuales.
 
- info: https://docs.godotengine.org/en/stable/classes/class_videostreamplayer.html
- video tutorial: https://www.youtube.com/watch?v=RGfFYEk9Ps0


Propiedades principales:

* Stream: Aquí cargas el archivo de video.

```
$Video.set_stream(load("video.ogv"))
```

* Autoplay: El video empieza en cuanto aparece la escena.

* Loop: El video se repite infinitamente.

* Volume DB: Controla el audio integrado del video.

* Expand: Si está activo, puedes estirar el video para que ocupe el tamaño del nodo.


Funciones más habituales: 

* ``play()``: Inicia la reproducción desde el principio o desde donde se pausó.

* ``stop()``: Detiene el video y reinicia la posición al segundo 0.

* ``is_playing()``: Devuelve un booleano (true/false) para saber si el video se está moviendo.

* stream_position: (Propiedad) Permite leer o establecer el segundo exacto del video.

Ejemplo: 

```
$Video.stream_position = 10.5 # salta al segundo 10 y medio.
```



