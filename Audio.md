
Los archivos de audio se incorporan directamente como recursos (assets) en el proyecto de Godot. Los formatos soportados son: 

* Ogg Vorbis (.ogg): Audio comprimido. Ocupa poco espacio pero requiere algo de CPU para descomprimirlo. Soporta bucles (loops) Uso: Música y ambientes largos.

* MP3 (.mp3): Similar al Ogg, muy compatible, pero  es tan bueno para bucles. 

Godot importa los archivos de audio y se pueden reproducir con un objeto de tipo **``AudioStreamPlayer``**. Cada sonido se puede asignar a un Bus (canal de audio). Las operaciones más frecuentes son: 


```
extends Node

@onready var reproductor = $AudioStreamPlayer

func _ready():
    # 1. Reproducir
    reproductor.play()
    
    # 2. Reproducir desde un segundo exacto (ej. desde el segundo 5)
    reproductor.play(5.0)

func pausar_musica():
    # 3. Pausar (mantiene el punto exacto de la canción)
    reproductor.stream_paused = true

func detener_musica():
    # 4. Detener por completo (vuelve al inicio)
    reproductor.stop()
```
 
Propiedades: 

* Volume Db: Controla la intensidad. Importante: Usa decibelios. 0 es el volumen original; -10 es más bajo; -80 es silencio total. Evita subir de +6 para no distorsionar.


```
$AudioStreamPlayer.volume_db = -10.0 # el máximo es 6Db
```



* Pitch Scale: Cambia la velocidad y el tono.

```
# 1.0 es el valor original
$AudioStreamPlayer.pitch_scale = 0.8  # Sonará más grave y lento
```
Valores: 
* 1.0: Normal.
* 0.5: Lento y grave (efecto cámara lenta).
* 2.0: Rápido y agudo (efecto ardilla).

Autoplay: Si lo marcas, el sonido empieza solo en cuanto la escena se carga.


Señales Útiles

El nodo emite señales a las que puedes conectarte para automatizar lógica:

``finished()`` Se activa cuando el sonido termina
