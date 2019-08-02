Al principio de la clase se realizó una actividad donde se hicieron subgrupos para leer tres conceptos distintos relacionados con la gestión de memoria: "Sin abstracción de memoria", "Espacios de direcciones" y "Memoria digital". Una vez leído y comentado se reorganizaron los grupos para que se pudieran hablar de los distintos temas, al final un integrante de cada grupo pasó a hablar acerca de un tema en específico. Más adelante el profesor retomó estos temas.

# Gestión de memoria

* **Sistema operativo:** Software. Capa de Software que existe justo encima del hardware. (Cerebro)

Nos brinda dos funciones principales (A grandes rasgos):
1. Nos provee un API para los desarrolladores para abstraer los recursos. (Librerías)
2. Maneja todos los recursos de la máquina.

## Principales funciones:

* Manejo de memoria
* Manejo de procesos
* Manejo de archivos y discos
* Manejo de Inputs/Outputs

### Enfoque del curso: gestión de memoria desde la escritura de código. (Variables y sus comportamientos, gestionar espacio y memoria RAM)

Hay tres esquemas diferentes o acercamientos en como manejar la memoria de manera apropiada. (Tiene que ver con lo escrito en el encabezado de esta página)

* Multiprogramación: Permitir la ejecución de varios programas a la vez. (Desde memoria física hasta memoria digital)

(Aunque la memoria sea cada vez más barata y hay más memoria disponible, esta no es infinita, por lo que siempre es necesario manejarla de la manera correcta)

* Gestor de memoria: Gestiona la memoria.

## No separación de la memoria física

Ejecución de multiples programas sin una abstracción de memoria.

![](https://codescracker.com/operating-system/images/monoprogramming.jpg)

### Características:
1. No hay abstracción ni transparencia.
2. Se recurren a formas ingeniosas de hacer multiprogramación.

Entre ellas:
- Hilos. (Solamente que las PC no estaban preparadas para utilizarles)
- Intercambio. (Quitar un programa y poner otro)
- Reubicación estática. (La reubicación es realizada antes de la carga del proceso en memoria).

## Espacios de direcciones

Cada programa tiene una sección de la memoria asignado a si mismo y a nadie más.

![](http://1.bp.blogspot.com/-qrX8BWCHyw8/VmUuBvVOICI/AAAAAAAAADI/MQA2B7qBetY/s1600/espacio%2Bde%2Bdirecciones.jpg)

- Registros base y límite.
- Reubicación dinámica. (La reubicación se efectúa en tiempo de ejecución)
- Se da un cambio hacia la multiprogramación.
- **Todo el programa debe estar cargado en memoria.**

## Memoria virtual

Cada programa tiene su propio espacio separado en páginas de un tamaño fijo.

![](http://myfpschool.com/wp-content/uploads/2014/09/mmu.jpg)

- Se da una abstracción de la memoria física.
- Cada página es un pequeño rango de direcciones de memoria.

Si al buscar una página esta no se encuentra devuelve un page fault, que **no** es un error, se debe buscar esta en el disco duro. Si no hay espacio hay que guardar el estado de alguna de las páginas que se encuentran cargadas en memoria virutal y cambiarla por la página que se estaba buscando.