

## Animation Player 

https://docs.godotengine.org/en/latest/tutorials/animation/introduction.html


![](https://docs.godotengine.org/en/latest/_images/animation_create_animationplayer.webp) 



Control de animación con el panel en el que se maneja con keyframes

![](https://docs.godotengine.org/en/latest/_images/animation_animation_panel_overview.webp) 


En ``animationPlayer`` es un nodo 

https://www.youtube.com/watch?v=V9kshvtj6s0



Si se quiere **usar la animación creada**, se puede asociar a un nodo a través de un script (gdscript).

* En el caso del nodo ``AnimationPlayer``, se puede poner directamente la función ``play()``
* Se puede usar desde otros nodos llamando al objeto de animación ``$AnimationPlayer.play()```

Funciones disponibles para control de animación (https://docs.godotengine.org/en/stable/classes/class_animationplayer.html) 

```godotscript

pause()
play()
stop()
```


[stop](https://docs.godotengine.org/en/stable/classes/class_animationplayer.html#class-animationplayer-method-stop)(keep_state: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) = false)


[pause](https://docs.godotengine.org/en/stable/classes/class_animationplayer.html#class-animationplayer-method-pause)()


```





### Animaciones anidadas con animationPlayer (tips)

Cuando se usa animationPlayer con nodos en jerarquía, se guarda toda la animación con posiciones absolutas. Simplifica su manejo pero no permite reutilizarlas. 

Para ello, un consejo es sacar de la jerarquía los nodos que se van a animar (y de este modo se hacen con posicionamiento relativo) 

 ![](https://github.com/mgea/godot/blob/main/img/logo_animation.png)

[más info](https://www.reddit.com/r/godot/comments/zlgy4o/how_can_i_make_the_position_in_the_animation/?rdt=57757)



### Ejemplos

* [BBAAteaser](https://github.com/mgea/godot/blob/main/bbaateaser) 

## 2D sprite animation 

https://docs.godotengine.org/en/latest/tutorials/2d/2d_sprite_animation.html