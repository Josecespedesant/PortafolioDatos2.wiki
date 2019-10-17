Se realizó el primer quiz, a su vez se revisó la tarea moral respecto a qué pasaba con el stack con las llamadas recursivas y la diferencia entre malloc y calloc.

... continuación.

¿Para qué especificar el tipo de puntero?

-> Da una ayuda para saber el dato al que apunta.

* Para manejo de errores.
* Para saber cuàntos bytes se leerán.

-> Normalmente se utilizan para gestionar variables en el heap pero algunas veces pueden ser usados en el stack.

- Para asignar un valor a un puntero se utiliza el operador & (de referencia).
- Para obtener el valor apuntado por el puntero se utiliza el operador *.

### ¿Cuál es el valor default de un puntero?

-> Se inicializa con un "valor malo", random access.
-> Siempre inicializa tus punteros.
-> Un puntero cuando referencia a NULL apunta a "nada", NULL != 0.
-> Desreferenciar a un puntero devuelve el valor al que apunta un puntero. (Desreferenciar a NULL da un error llamado "runtime error").

Hay diferentes maneras para asignar un valor a un puntero. La más común es usar el operador &.

Ejemplo:

![](https://i.imgur.com/K7YkgPD.png) ![](https://i.imgur.com/bjwj3eB.png)

### ¿Cómo obtengo la data apuntada por el puntero?

* Usando el operador * para desreferenciar un puntero.

## Punteros: Sharing

### ¿Qué es sharing?

Tener más de un puntero apuntando a la misma data.

![](https://i.imgur.com/O3oUOyx.png)

* Shallow copy: Copia de la referencia, no de la data.

![](https://i.imgur.com/9c0ninv.png)

* Deep copy: Copia la data.

![](https://i.imgur.com/xmZ3MZM.png)

* Para hacer deep copy se deben de usar memcpy/strcpy.

![](https://i.imgur.com/JskP3Pq.png)