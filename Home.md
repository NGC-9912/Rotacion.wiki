**Rotación**
* Nataly Gómez Carrillo

1. Creamos un repositorio donde se guardara nuestra práctica
2. Hacemos la carpeta donde guardaremos el código de Godot
3. Abrimos Godot, primero seleccione los sprites que utilizaría en mi caso fue una mesa de casino y una ruleta 
4. Acomodamos los nodos y guardamos la escena para comenzar con el código
5. Primero definimos nuestras variables de velocidad y rotación 
6. Usamos func _ready() -> void:
           * set_physics_process(true)
Esto para activar las físicas.
7. Finalmente usamos la función "func _physics_process(delta::float) -> void:" donde meteremos la ecuación de rotación, con esto nuestro código estaría listo.