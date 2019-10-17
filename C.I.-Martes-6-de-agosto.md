Al inicio de la clase se dio un repaso de las ultimas dos clases. A su vez el profesor realizó una pregunta a dos estudiantes (¿Qué es un heap? y ¿qué es un stack?). Seguidamente se realizó la aclaración de que un programa en ejecución no se llama programa, sino proceso.

# El memory layout (C)

* El memory layout puede variar, nosotros vemos el de C.

![](https://cdncontribute.geeksforgeeks.org/wp-content/uploads/memoryLayoutC.jpg)

* Hay un problema si el heap y el stack chocan.

## Stack
* Compuesto por stack frames.
* Cada frame corresponde a una llamada de una función.
* Cuando una función retorna, se libera un stack frame.


***

## ¿Qué pasa en el stack cuando hay llamadas recursivas?

"Cada vez que una función recursiva se llama a sí misma, se utiliza un nuevo stack frame, por lo que un conjunto de variables no interfiere con las variables de otra instancia de la función".

(Referencia: https://www.geeksforgeeks.org/memory-layout-of-c-program/#google_vignette)

***

### Los stack frames almacenan:
* Espacio de almacenamiento para todas las variables automáticas.
* Numero de la linea de retorno de la función que llama.
* Parámetros de la función llamada.

El stack es tú amigo, maneja la memoria por el programador.

* Cuando se libera un stack frame el espacio es liberado completamente.
* Hay un límite en el tamaño de las variables.
* Variable scoping puede ayudar a entender el stack.

## Heap

* Sección de un proceso de memory layout.
* No es manejado automáticamente. (DANGER)
* El programador debe interactuar directamente con el heap:
1. Asignar memoria
2. Liberar memoria
3. Reajustar memoria

### ¿Cómo hace el programador para hablar con el heap?
El lenguaje de programación provee un API (C).
1. malloc():
Utilizado para asignar dinámicamente un único y largo bloque de memoria con un tamaño específico.
2. calloc():
Utilizado para asignar dinámicamente un número especificado previamente de bloques de memoria del tipo especificado.
3. free():
Uitilzado para desasignar dinámicamente memoria.
4. realloc():
Utilizado para cambiar dinámicamente la localización en memoria de una memoria previamente asignada.

***

## ¿Cuál es la diferencia entre _malloc y calloc_?

"Hay dos diferencias entre estas funciones. En primer lugar, malloc() toma un único argumento (la cantidad de memoria para asignar en bytes), mientras calloc() necesita dos argumentos (el número de variables para asignar en la memoria y el tamaño en bytes de una sola variable)".

"En segundo lugar, malloc() no inicializa la memoria asignada, mientras calloc() inicializa todos los bytes del bloque de memoria asignada a cero".

(Referencia: https://es.wikipedia.org/wiki/Malloc)

***

### _¿Puedo evitar usar el heap?_

Sí, algunos programas no permiten interactuar con el heap.

Ojo:
* No hay estructuras de datos interesantes.
* Estarás muy limitado en las cosas que puedes hacer.

(Memory leak se da cuando la memoria que ya no se necesita no es liberada)

> El sistema operativo compacta la memoria si se necesitan bloques continuos de memoria (Desfragmentación)

## ¿Cuándo utilizar el heap o el stack?

Se utiliza heap si:
* Se debe asignar largos bloques de memoria (arrays).
* Se necesita mantener las variables durante mucho tiempo.
* Se necesita crear una estructura que crezca dinámicamente.

Se utiliza stack si:
* Se desea asginar variables de tamaño pequeño.
* Se necesita que las variables existan durante un método.
* No crecerá dinámicamente.

![](https://i.imgur.com/yulVuab.png)

## ¿Qué es un puntero?

* Muchas cosas solo se pueden hacer con punteros.
* La característica más poderosa de C, pero a su vez una de las más temidas.
* Permite manipular memoria.

Cuando se declara una variable se le asigna memoria.

![](https://i.imgur.com/OAqBD35.png)

"Un puntero almacena la dirección en memoria de un valor".

Un puntero en C es un tipo especial de dato, ejemplos:
* char*
* int*
* void*

* Un puntero almacena un espacio en memoria del tamaño de un _int_

¿Cuántos bytes se necesitan para almacenar un puntero?
R/: Depende del lenguaje de programación. (1, 4, 8 bytes)

Continúa...