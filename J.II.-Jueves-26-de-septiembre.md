# Programación dinámica

![](https://upload.wikimedia.org/wikipedia/en/thumb/7/7a/Richard_Ernest_Bellman.jpg/220px-Richard_Ernest_Bellman.jpg)

* Es un método para resolver problemas de optimización dividiéndolos en problemas más simples (como divide y conquistaras).
* Después de resolver los problemas más simples, DP combina los problemas más simples, DP combina las soluciones más simples para formar una solución al problema.
* Richard E. Bellman inventó la programación dinámica en 1957.

Características que deben presentar un problema a resolver utilizando DP:

* Subestructura óptima: la solución de un problema de optimización dado se puede encontrar mediante la combinación de una solución óptima a sus subproblemas.

* Subproblemas superpuestos: el espacio de los subproblemas debe ser pequeño, debe resolver el mismo subproblema una y otra vez.

En el caso de los números de Fibonacci tenemos:

* Subestructura óptima: cada solución a un subproblema es óptima, tenemos dos casos base que son óptimos (exactos) fib (0) y fib (1).

* Subproblemas superpuestos: debe calcular el mismo problema una y otra vez, por ejemplo, en el caso de fib (10), debe calcular fib (7) tres veces.

La diferencia entre divide y vencerás y programación dinámica es que en divide y vencerás resolver un caso base no ayuda a solucionar otro, lo cual es lo contrario a lo que ocurre en la programación dinámica, donde un caso base si sirve para resolver otros casos base.

"Acercamiento button-up"

## Memorización

* Después de calcular una solución a un subproblema, guárdelo en una tabla.
* Calculando la solución, de manera ascendente, intente resolver los subproblemas primero y use su solución para resolver problemas mayores.

* Encuentra la subcadena común más larga:
- "tofoodie" y "toody"
- La respuesta debería ser "ood"

### Tarea moral
investigar knapsack problem con programación dinámica y algorítmos genéticos

## Greedy Algorithms (Algoritmos voraces)

* Los algoritmos para problemas de optimización generalmente pasan por una secuencia de pasos con un conjunto de opciones en cada paso
* Un algoritmo codicioso siempre hace la elección que se ve mejor en este momento.
* Hace una elección óptima localmente con la esperanza de que esta opción conduzca a una solución óptima global.
* En algunos casos no proporciona una solución óptima.
* Puede aproximarse a una solución óptima.
* La solución óptima depende de una función heurística.

* Algoritmo de Dijkstra

Partes de un algoritmo voraz:

* Un conjunto de candidatos a partir del cual se crea una solución.
* Una función de selección, que elige el mejor candidato para ser agregado a la solución.
* Una función de viabilidad, que se utiliza para determinar si un candidato puede ser utilizado para contribuir a una solución.
* Una función objetivo que asigna un valor a una solución o una solución parcial.
* Una función de solución que indicará cuándo hemos descubierto una solución completa.

### Find largest sum

### Find the fewest coins (Cashier's algorithm)

## Probabilistic algorithms

### Encuentra la suma más grande

### Encuentra la menor cantidad de monedas (algoritmo del cajero)

## Algoritmos probabilísticos

* Cuando un algoritmo se enfrenta a una decisión, a veces puede ser preferible tomar un curso de acción aleatorio en lugar de averiguar qué alternativa es la mejor.
* Por ejemplo, encontrar la solución óptima requiere demasiado tiempo o recursos.

* Incluso con la misma entrada, el comportamiento del algoritmo variará en cada ejecución.
* El tiempo de ejecución y el resultado también pueden variar.
* En comparación con los algoritmos deterministas, podría fallar o nunca terminar de ejecutarse siempre que la probabilidad de esos eventos sea demasiado baja.
* Un algoritmo probabilístico puede encontrar diferentes soluciones para la misma entrada.

### Incluso si un algoritmo es determinista, eso no garantiza que la solución sea precisa, ¿por qué?

R/ Por un fallo en el hardware.

### Categories:

### Categorías:

* Algoritmos numéricos:
- Solución aproximada
- Con una probabilidad del 90% de dar una solución precisa.
- Mayor tiempo de ejecución significa mejores resultados.

* Algoritmos de Las Vegas:
- Elecciones aleatorias
- Si no puede encontrar la solución, el algoritmo lo hará saber.
- Es posible volver a intentar con los mismos datos hasta que se logre la solución correcta.

* Algoritmos de Monte Carlo:
- Calcular la solución correcta con un alto grado de probabilidad.
- Un tiempo de ejecución más prolongado aumenta la probabilidad de una respuesta correcta.

# Algunas reflexiones sobre el desarrollo web:

* Una página web es cualquier documento que sea adecuado para www y navegador web
* Una página web está escrita en algún tipo de código (HTML, XML, JS) que el navegador puede analizar y representar al usuario.
* Puede hablar con páginas estáticas cuyo contenido es estático y no puede cambiar a menos que edite la página real.
* Las páginas dinámicas pueden cambiar el contenido dependiendo de alguna lógica. Estos son generados por el servidor.

Una aplicación web es software. Software que puede ejecutarse en un navegador web.

Como cualquier otra aplicación de software bien escrita, una aplicación web se compone de capas:
- Presentación o capa de interfaz de usuario
- Capa empresarial o lógica
- Capa de datos

Para ejecutar la aplicación completa, se necesitan muchos componentes:
- Broswer
- Servidor de base de datos
- Servidor de aplicaciones

* Si va a crear una aplicación web, debe elegir diferentes tecnologías para cada componente.
* En la Web 1.0, se generaron páginas completas en el lado del servidor y se enviaron al navegador que las presentará al usuario.
* La Web 2.0 se pudo agregar lógica del lado del cliente.

* En la Web 2.0 hay más funcionalidades en el lado del cliente. Usando Javascript, la interfaz de usuario es más rica e interactiva.
* Las aplicaciones web usan AJAX con mayor intensidad para mejorar la experiencia de usuario.
* El servidor expone su funcionalidad a través de las API web (nombre elegante para REST WebServices)
* AJAX significa Javascript asíncrono y XML. Permite traer secciones de páginas en segundo plano.
* Hay muchos marcos / juegos de herramientas / idiomas para construir aplicaciones web. Cuando esté a punto de crear una nueva aplicación, se recomienda utilizar estas herramientas.
* Algunas de estas herramientas son del lado del servidor y otras son del lado del cliente. Ten eso en mente.
* Por ejemplo, AngularJS es un lado del cliente. Node.js es del lado del servidor.