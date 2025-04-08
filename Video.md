Godot supports video playback with the [VideoStreamPlayer](https://docs.godotengine.org/en/latest/classes/class_videostreamplayer.html#class-videostreamplayer) node.



## Formato de video soportado en Godot


Godot es capaz de reproducir vídeos con formato **OGG Theora** (videos con extensión .ogv) que es un estándar abierto. [Wikipedia](https://es.wikipedia.org/wiki/Ogg) 

Otros formatos:
* H.264 and H.265 cannot be supported in core Godot, as they are both encumbered by software patents. 
* AV1 is royalty-free, but it remains slow to decode on the CPU and hardware decoding support isn't readily available on all GPUs in use yet.

OGG Theora todavía es un formato no habitual, por lo que se necesitará de algún convertidor para pasar del formato MPEG (.mp4) a OGG (.ogv). Se puede hacer con:

- utilidades online en internet, como [convertio](https://convertio.co/es/)
- web online: https://video.online-convert.com/es/convertir-a-ogv
- utilidad ffmpeg para convertir entre formatos. https://www.ffmpeg.org/ 



## VideoStream

Godot permite manejar video con el nodo ``VideoStreamPlayer`` 

- info: https://docs.godotengine.org/en/stable/classes/class_videostreamplayer.html
- video tutorial: https://www.youtube.com/watch?v=RGfFYEk9Ps0






