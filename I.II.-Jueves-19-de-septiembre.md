# Técnicas de diseño de algorítmos

## Algorítmos genéticos

* En los años 50 y 60, los informáticos estudiaron los sistemas evolutivos con la idea de usarlos como una herramienta para optimizar problemas de ingeniería.

* Desarrollado por John Henry Holland (1970's)

* Inspirado en el proceso de evolución biológica.

Basado en conceptos como:

* Seleccion natural
* Herencia genética
* Mutaciones

* Basado en el trabajo de Charles Darwin (1859)

* Los algoritmos genéticos (AG) son algoritmos de búsqueda heurística adaptativa basados en las ideas evolutivas de la selección natural y la genética.

* Representan una explotación inteligente de una búsqueda aleatoria utilizada para resolver problemas de optimización

* No es totalmente aleatorio, explotan información histórica para dirigir la búsqueda

* Esto simula el proceso de selección natural

* Utilice técnicas inspiradas en la biología evolutiva, como la herencia, la mutación, la selección y la recombinación.

### ¿Qué debe ser definido?

* Representación genética del dominio de la solución.
* Función de aptitud para evaluar el dominio de la solución.

### Evolución, algunas definiciones:

* Célula: contiene cromosomas (cadena de ADN)
* Cromosoma: conjunto de genes (bloque de ADN)
* Genotipo: colección de genes de un responsable de un rasgo particular
* Reproducción: combinación de genes de padres
* Mutación: errores durante la reproducción
* Fitness: cuánto puede reproducirse antes de morir
* Supervivencia del más apto

### ¿Cómo funciona?

* La evolución comienza con una población aleatoria, esto se llama primera generación
* En cada generación, se calcula la aptitud de cada individuo
* Se seleccionan varios individuos de la población actual en función de su estado físico
* Estos individuos se combinan para obtener nuevos individuos.
* Algunas personas son descartadas de la nueva población (condición física más baja)
* Tenemos una nueva población, la próxima generación, esta generación se usa en la próxima iteración del algoritmo

### ¿Cuándo ha terminado?

* Alcanzar un número máximo de generaciones
* No hay cambios en el material genético de la población.
* Una solución adecuada puede o no haber alcanzado

### Más definiciones

* Individual: cualquier solución posible
* Población: grupo de todos los individuos.
* Espacio de búsqueda: todas las soluciones posibles para un problema
* Cromosoma: esquema / plan para un individuo
* Rasgo: Aspecto de un individuo
* Genoma: colección de cromosomas para un individuo
Representation of the solution:

* La representación típica de una solución es una matriz de bits
* Intente utilizar una representación de longitud fija, esto facilitará el cruce
* Por ejemplo, en el problema, podemos representar la solución de nuestro problema como una matriz de 16 bits

Vectores de bits

* Tipo especializado para trabajar con matrices de bits (valores booleanos)
* Sin desperdicio de espacio
* No hay un tipo "bit" en algunos lenguajes de programación, trabajamos con tipos más grandes para representar una matriz de bits (bytes)
* Ahorre espacio cuando vamos a transferir datos a través de la red
* Uso eficiente de los recursos.
* Utilizado para comprimir datos y algoritmos de encriptación
* Puede representar un vector de bits de la siguiente manera:

int bit_vector = 0;

esto te da un vector de bits de 32 posiciones (4 bytes)

Función de la aptitud

* Definido sobre la representación genética
* Mide la calidad de una solución dada
* Define qué soluciones tienen muchas más probabilidades de sobrevivir y reproducirse
* Queremos maximizar la sensación de plenitud dada la restricción de una cantidad de calorías.

* En nuestro ejemplo:

fitness(solution) = fullness(solution)+calories(solution)

fullnes(solution) = sum(fullness of each item in the solution)/sum(fullness all the possible items)

calories(solution) = x = abs(sum(calories of each item in the solution)-2000)

if(x==0){
x=1
x = 2000/x
}

Flujo de un algorítmo genético
1) Crear población inicial
2) Calcular el fitness
3) Proceso de selección
4) Cruce entre los individuos
5) Algunos de los individuos resultantes se les pueden aplicar mutación o inversión
6) Esos individuos son introducidos en la población
7) ¿Terminó? Sí, fin. No, volver al paso 1.

## Población inicial

* Generado aleatoriamente, cubriendo todo el espacio de búsqueda.
* El tamaño de la población depende del problema (generalmente tiene varios cientos o miles).
* La solución se puede sembrar en áreas donde se pueden encontrar soluciones óptimas.
* Una población pequeña puede darle un máximo local, una población enorme requiere demasiados recursos computacionales.

## Selección

* Durante cada generación, selecciona una parte de la población para crear una nueva generación.
* Las personas se seleccionan en función de su estado físico (proporcional al estado físico).
* Existen otros métodos para seleccionar individuos, por ejemplo, al azar.

## Reproducción

* Crossover, mutación e inversión.
* Para cada nueva solución, seleccione un par de padres (proporcional a su estado físico).

## Mutación e inversión

* Mutación (baja probabilidad) e inversión (muy baja probabilidad).
* En la mutación seleccionamos un bit aleatorio y agregamos 1, descartamos el desbordamiento.
* En la inversión, seleccione una cadena aleatoria de bits y aplique el complemento a esta cadena.