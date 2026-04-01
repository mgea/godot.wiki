El CheckButton es un nodo de Control (para el interfaz de usuario) que funciona como un interruptor de "Encendido/Apagado" (ON/OFF).

Hay dos tipos: 

* CheckBox: Se usa normalmente en formularios o listas donde marcas una casilla con una "X" o un "v".

* CheckButton: Se usa para acciones binarias inmediatas o estados de configuración. Es un "interruptor" deslizante.

![](https://user-images.githubusercontent.com/4701338/41123879-75541590-6aa0-11e8-92a2-b5177368a9df.png)

Una forma sencilla de saber el estado del botón de conmutación (tanto CheckBox como CheckButton) es **mediante una señal** llamada ``_on_check_button_toggled``, y cuyo código sería: 



```
func _on_check_button_toggled(toggled_on: bool) -> void:
	if toggled_on:
		print("CheckButton cambiado a ON")
	else: 
		print("CheckButton cambiado a OFF")  
```