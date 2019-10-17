Esta clase se realizó de igual manera el martes 27 de agosto solamente que a partir de las 7:00 p.m hasta las 9:00 p.m

Se inició con una actividad en parejas con el código donde se tenía que encontrar el tiempo formado por operaciones fundamentales:

![](https://i.imgur.com/ZYoGdFf.png)

### Un ejemplo difícil

Algunas veces no es sencillo encontrar la función de un algorítmo.

Se analizan los casos "best, worst and average".

* En el mejor de los casos: Menor uso de recursos.
* En el peor de los casos: Mayor uso de recursos.
* En un caso promedio: Uso promedio de los recursos.

![](https://i.imgur.com/eWekc8v.png)

## Notación asimptótica

- Analizar la función en el límite (Taza de crecimiento)
- Cómo el tiempo de ejecución crece.

## Big O

Cota superior asintótica

![](https://upload.wikimedia.org/wikipedia/commons/3/39/CotaSuperiorAsintotica.png)

# Algorítmoso de búsqueda

## Búsqueda secuencial

Complejidad O(n) -> en el peor de los casos (No encontrar el elemento en el array).

Código:

![](https://i.imgur.com/lTBlM2A.png)

## Búsqueda binaria

Complejidad O(log(n))

- Encuentra un número en un array ordenado.
- Compara el elemento de input con el medio del array.
- Si el input del elemento es igual, retorna el índice a ese elemento.
- De oitra manera, corre el algorítmo con la derecha o la izquierda.

## Búsqueda por interpolación

- Modificación de la búsqueda binaria
- Mejora a la hora de encontrar el número de en medio para estar más cerca del número buscado.

Código para encontrar el medio:

> middle = low + ((number-array[low])*(high-low))/(array[high]-array[low]);

## Hashing

![](https://media.geeksforgeeks.org/wp-content/uploads/Screenshot_2017-12-15-11-40-27-852_com.miui_.gallery.png)

- Permite mapear largos sets de data a unos más cortos.
- Rápido
- Puede ser que varias llaves estén mapeadas al mismo índice.
- Cada slot es llamado bucket.
- Cada slot en la tabla de hash tiene asignado un conjunto de datos.
- Transforma llaves en índices.
- Función identidad no es usada (1:1)

Por esto último, se usan otras funciones:

### Restas sucesivas

Esta función se emplea con claves numéricas entre las que existen huecos de tamaño conocido, obteniéndose direcciones consecutivas.

![](https://i.imgur.com/kgDqsxp.png)

### Aritmmética modular

- Usar números primos
- El índice es el residuo de dividir la llave por un este número primo

> h(x) = x % m

### Método mid-square

- Tomar la llave y elevarla al cuadrado
- Tomar los r digitos de en medio del resultado
- Da un valor entre y (2^r)-1

![](https://upload.wikimedia.org/wikipedia/commons/thumb/9/92/Middle-square_method.svg/250px-Middle-square_method.svg.png)

### Método de truncación

- Ignorar parte de la llave y usar el resto como el indice del array.
- No tienen que ser sucesivos.

![](https://i.imgur.com/1KYMNL5.png)

### Método de plegado

- Dividir la llave en partes
- Combinar las partes (/, *, +, -)

![](http://images.myshared.ru/17/1175502/slide_25.jpg)

¿Cuál es el problema de los hash tables?

## Colisiones
- Práticamente inevitables.
- Dos o mas llaves con el mismo índice.
- Mala escogencia de la función hash.
- Casi todas las ranuras de hash restantes están vacias mientras que unas pocas están llenas y presentan un montón de colisiones.


***
### Tarea moral

¿Cómo lidiar con las colisiones?

Un método para resolver colisiones examina la tabla de hash y trata de encontrar otra ranura abierta para contener el elemento que causa la colisión. Una manera sencilla de hacer esto es comenzar en la posición inicial del valor hash original y luego moverse de manera secuencial a través de las ranuras hasta que se encuentre la primera ranura que esté vacía. Hay que tener en cuenta que es posible que se tenga que volver a la primera ranura (de manera circular) para cubrir toda la tabla de hash. Este proceso de resolución de colisión se conoce como direccionamiento abierto en el sentido de que intenta encontrar la siguiente ranura o dirección abierta en la tabla de hash.

Referencia: https://runestone.academy/runestone/books/published/pythonds/SortSearch/Hashing.html

***
