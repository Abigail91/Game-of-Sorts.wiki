## Descripción del problema
Se desea implementar un juego Side Scroller en el que el jugador maneja un caballero montado en un grifo que tiene que atacar y evitar ataque de dragones. El grifo se puede mover en cualquier dirección sin embargo el juego va avanzando hacia la derecha. Cada dragón debe tener atributos como: nombre, velocidad, edad, resistencia, clase y padre(a excepción del primero); si un padre muere se le debe buscar un reemplazo. Tanto los dragones como el caballero pueden lanzar fuego para atacar al enemigo. Si 3 dragones logran pasar al caballero el juego termina.
 Los dragones aparecerán por oleadas, cada oleada sera un 20% mayor a la anterior; cada vez que el caballero ataque a un dragón la oleada va a cambiar su alineación de acuerdo a la siguiente secuencia:
* Según su edad usando selection sort.
* Según su velocidad utilizando insertion sort.
* Según su edad usando quick sort.
* Árbol binario por familias.
* Árbol AVL por edades.

 El juego debe tener un server con la unica tarea de generar las oleadas, el cual se implementara con REST API que se ejecutara en WebSphere Application Server Liberty.
 Tanto el server como el cliente deberán tener un log de eventos.

## Planificación y administración del proyecto
[Historias de usuario y su descomposición.](https://github.com/Abigail91/Game-of-Sorts/issues)

### Distribución de historias de usuario por criticalidad y secuencia
![](https://github.com/Abigail91/Game-of-Sorts/blob/Break/Sample/Criticalidad.png)

### Asignación de tareas a cada miembro del equipo. 
![](https://github.com/Abigail91/Game-of-Sorts/blob/Break/Sample/Distribuci%C3%B3n.png)
