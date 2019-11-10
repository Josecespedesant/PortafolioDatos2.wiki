El diseño es un plan o dibujo producido para mostrar el aspecto y las funciones de un objeto antes de su construcción.

Pensar antes de actuar.

Veremos algunas técnicas importantes utilizadas en el diseño de algoritmos eficientes:

* Divide y conquistaras
* Retroceso
* Programación dinámica
* Algoritmos codiciosos
* Algoritmos genéticos
* Algoritmos probabilísticos

## Divide y conquistaras

![](https://cosasdelorca.com/wp-content/uploads/2019/04/divide-y-venceras.jpg)

* Divida la instancia del problema dado en subproblemas.

* Conquista los subproblemas resolviéndolos recursivamente.

* Combine las soluciones para los subproblemas a una solución para el problema original.

* Cuando los subproblemas son lo suficientemente grandes como para resolver de forma recursiva, estamos en el caso recursivo.

* Una vez que el problema se vuelve lo suficientemente pequeño como para que ya no recurramos, estamos en el caso base.

### Características:

* Recursivo: resolver el problema se basa en llamadas sucesivas a sí mismo, cada una con un subproblema.

* Muy eficiente.

* Se puede paralelizar naturalmente.

Ejemplos:

* Búsqueda binaria
* Merge Sort

## Backtracking

![](https://static.javatpoint.com/tutorial/daa/images/backtracking-introduction.png)

* Es una forma metódica de probar varias secuencias de decisiones, hasta que encuentre una que funcione.

* Probar y eliminar sistemáticamente las posibilidades.

* Encuentra todas o algunas soluciones.

* Utilizado ampliamente por idiomas como Prolog.

* Puedes ver las posibles soluciones como un árbol.

* Naturalmente, el retroceso es un algoritmo recursivo.

* El espacio del problema consta de estados (nodos) y acciones (ruta que conduce a nuevos estados). Cuando está en un nodo solo puede ver rutas a los nodos conectados.

* Si un nodo solo conduce a una falla, regrese a su nodo "padre". Prueba otras alternativas. Si todo esto conduce al fracaso, entonces puede ser necesario retroceder más.

Ejemplo:

* Problema de las 8 reinas

## Programación dinámica