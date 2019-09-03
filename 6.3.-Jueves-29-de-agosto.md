Al inicio de la clase se recordó lo que se vio en las dos clases del martes. A su vez se hizo la revisión de las dos tareas morales.

### Pathfinding

* Busca la ruta más corta entre dos puntos.
* Usado para solucionar laberintos.
* Basado en Dijkstra.
* Abstrae funcionalidad haciendo que explore los nodos adyacentes y encontrando el más cercano.
* Implementado en una matriz (usualmente).

### Forma más simple

No hay obstáculos, solo comparar eje "x" y el eje "y".

### Random bouncing

* Forma más simple con obstáculos.
* No se debería usar.
* Comportamiento random.

### Object tracing

* Seguir la pared por la izquierda o la derecha.
* Basado en búsqueda de grafos.
* Problema tiene celda inicial y celda objetivo.
* Calcula todas las celdas alrededor de él.

### Búsqueda en anchura

* Eficaz pero ineficiente.
* Permite movimientos horizontales, verticales y diagonales.

### Búsqueda en lejanía

* En la búsqueda en anchura se asume la misma distancia diagonal, horizontal y vertical.
* En este la diagonal tiene un mayor costo.

## Mejor búsqueda heurística de caminos

* Basado en la distancia más corta al objetivo.
* El algoritmo va a tomar una mejor decisión, procesará menos celdas, toma menos tiempo en hacer el cálculo y se tendrá una ruta más inteligente.
* Este algoritmo puede no encontrar el camino más óptimo.

# Características de A*

* Preciso.
* Rápido.
* Uno de los más usados en programación de juegos.
* Muy configurable respecto al contexto.

## ¿Cómo funciona?

> F = G + H

Donde F es el **costo total**, G el **costo de moverse desde el punto inicial a un punto dado del laberinto** y H es el **costo de una posición cualquiera al objetivo final**.

* Añade el punto de inicio a una lista abierta de elementos.
* Comprueba las celdas adyacentes por las cuales se pueda mover, añade estas celdas a la lista abierta.
* Se guarda el punto de inicio como el padre de estas celdas.
* Remueve el punto de inicio de la lista abierta a la lista cerrada.
* Se escoge el que tenga menor F que se encuentre en la lista abierta y se repite el proceso.

* Se debe asignar un costo asociado a moverse horizontal, vertical y diagonalmente (En laberintos se pone un costo elevado al movimiento diagonal, en cuanto al horizontal y vertical tienen costos iguales).

## ¿Cómo calcular H?

Solo se calcula una vez.

Hay dos maneras:

* Distancia Euclideana

dx = targetX - currentX;
dy = targetY - currentY;
h = sqrt((dx*dx)+(dy*dy));

* Distancia Manhattan

dx = abs(targetX-currentX);
dy = abs(targetY-currentY);
h = dx + dy;

## ¿Cómo calcular G?

Se define una fórmula consistente.

* Costo de movimientos verticales y horizontales: 10
* Costo de movimientos diagonales: 14

En clase se realizó una dinámica en grupo fuera del enfoque del curso con el fin de descansar un momento.

Seguidamente se realizó otra dinámica donde se indicó realizar un laberinto y resolverlo mediante el método de A*.

Este es el resultado:

![](https://i.imgur.com/Ubwj67a.png)