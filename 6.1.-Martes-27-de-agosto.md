Al inicio de la clase se leyó el proyecto del curso y el profesor entregó el segundo quiz del semestre.

¿Qué es tiempo?
- Reloj en la pared
- Tiempo del CPU
- Cantidad de instrucciones

### Clock speed

Velocidad a la que corre un CPU (Hz/GHz)

> A mayor frecuencia mayor ratio del reloj

¿Cuántas instrucciones puedo ejecutar por ciclo?

## CPU Performance

- Ciclos por instrucción
- Instrucciones por ciclo
- Instrucciones por segundo
- Instrucciones elementales vs instrucciones complejas

## Instrucciones elementales

Instrucciones que siempre toman la misma cantidad de tiempo, independiente del tamaño del input.

T denota el tiempo requerido para ejecutar la instrucción elemental (depende del hardware y arquitectura)

Ejemplos:

* Operadores básicos de aritmética (+, -, /, %, ^)
* Operador a nivel de bit (<<, >>)
* Operadores lógicos (==, !=, and, or, ~ ...)
* Jumps (valores de retorno, llamadas a métodos...)
* Acceso a estructuras indexadas

Ejemplos:

> boolean flag = true;

* 1 declaración + 1 asignación = 2T

> for(int i=0; i<n; i++)
* 1 Declaraciòn + 1 Asignación = 2T
* 1 Comparación = 1T
* 1 Incremento = 1T


***

### Tarea moral

¿Por qué i++ equivale a 1T y en cambio i = i+1 a 2T?

La respuesta está relacionada con las antiguas instrucciones de la CPU CISC y la forma en que C se compila en código binario.

En casi todas las CPU CISC hay una instrucción especial "agregar" que se denomina INC (o DEC) y esa instrucción incrementa (o disminuye) en 1 el valor de un registro (o memoria). Si se usa otra instrucción para la suma se tiene que añadir los operandos que se desea sumar. Eso hace que INC/DEC sean más eficientes: Ocupan menos espacio y en el CISC se ejecutan más rápido.

Referencia: https://www.quora.com/Why-is-n++-faster-than-n-n+1

***

Los T se suman de manera algebráica.

En este caso:

![](https://i.imgur.com/wI7Tou0.png)

A la complejidad de la condición se le suma la complejidad del bloque de código que tenga mayor complejidad.

En el caso de un bucle:

![](https://i.imgur.com/1BMQw4L.png)

> int i = 0;

Está compuesto por una asignación y una declaración (2T).

> i++;

Viene dado por un incremento, pero este incremento se realiza n veces. Entonces el tiempo viene dado por n*T a este se le puede añadir la cantidad de tiempo del bloque de código dentro del ciclo, lo cual nos dejaría con la fórmula: n(StatementsT + T) Donde StatementsT es la cantidad de tiempo ocupado dentro del ciclo.

> i<n;

Esta comparación se realiza (n+1) veces, por lo que nos quedaría (n+1)T

Lo cual nos deja con: 2T + n(Statements + T) + (n+1)T