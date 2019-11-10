Se repasó lo que se vio la clase pasada.

## Raid 10

* A menudo se refiere a RAID 1 + 0.
* Mirroring y striping
* Los datos se escriben en stripes en los discos primarios.
* Los discos primarios se les hace mirroring en los discos secundarios.

* Minimo 4 discos. (Complejo de implementar)
* Excelente redundancia.
* Excelenet rendimiento.
* La mejor opción para aplicaciones de misión crítica.

* Si se tiene una aplicación que es crítica se recomienda tener este RAID.

## Sistemas de archivos

* Hemos aprendido sobre el almacenamiento externo desde el punto de vista del hardware.
* De ahora en adelante, pensaremos en los discos como una secuencia lineal de bloques y que admitirán dos operaciones:
- Leer bloque k
- Escribir bloque k

* Pero, si todo lo que tenemos son estas dos operaciones:
- ¿Cómo encontramos información?
- ¿Cómo evitar que un usuario lea los datos de otro usuario?
- ¿Cómo sabes qué bloques están libres?

* Al igual que cualquier otro recurso de la computadora, el sistema operativo proporciona una representación abstracta: archivos.
* Los archivos son unidades lógicas de información creadas por procesos.
* Un disco puede contener miles de ellos, cada uno independiente del otro.

* La información en los archivos debe ser persistente: no se ve afectada por la creación o terminación del proceso.
* La parte del sistema operativo que se ocupa de los archivos se conoce como ** sistema de archivos **.

Existen muchos tipos de sistemas de archivos:

* Ext2, Ext3
* NTFS
* FAT, FAT32
* CDFS
* Entre otros

* Los programadores usan una API para interactuar con el sistema de archivos.

### Requisitos:

* Persistencia
* Velocidad
* Talla
* Compartir (Compartir información de archivos con otros usuarios)
* Proteccion
* Fácil de usar
* Acceso aleatorio

* Disco: almacenamiento permanente
* Bloque / Sector: la unidad de escritura más pequeña por un disco o sistema de archivos. El Bloqueo del sistema de archivos es siempre del mismo tamaño o mayor que el tamaño del bloque de disco.
* Partición: subconjunto de bloques.
* Volumen: Nombre de la colección de bloques. Disco o partición inicializada con el Sistema de archivos.
* Superbloque: donde el Sistema de archivos almacena su información crítica (Tamaño, nombre, etc. del Volumen).

## Archivo

Un archivo es un mecanismo de abstracción.

* Proporciona una forma de almacenar información en un disco y leerla más tarde.
* Protege al usuario de los detalles de cómo y dónde se almacena la información y cómo funcionan realmente los discos.

### Estructura de archivo

Hay tres posibilidades comunes para estructurar un archivo
* Bytes de secuencia:

- El sistema operativo no sabe o le importa qué está en el archivo. Solamente ve bytes.
- Este tipo de archivos son llamados archivos planos.
- Cualquier significado de estos bytes lo debe definir los programas a nivel de usuario.
- UNIX y Windows 98 tuvieron este acercamiento.

* Registros de longitud fija:

- Los registros pueden tener un tamaño fijo como un tamaño variado, en este caso son de tamaño fijo.
- El conjunto de discos son llamados archivos.
- Todos los registros que conforman el archivo deben tener el mismo archivo.
- A la hora de borrar registros es complicado, poner que borrarse deja un espacio libre y se debe mover el resto para ajustar ese espacio vacío.
- Se usa en sistemas operativos mainframe / midrange (Super computadoras).

* Arbol de récord de secuencia

- Implementa su estructura como un árbol B+.
- En el arbol se tiene una serie de keys para accesar a cada uno de los nodos del arbol.
- Los bloques o record no necesariamente tienen el mismo tamaño.
- La operación básica no es obtener el siguiente record, sino más bien, obtener el record con una llave específica.

## Tipos de archivo

* ** Archivos regulares ** Contiene información del usuario.
* ** Los directorios ** son archivos del sistema para mantener la estructura del sistema de archivos.
* ** Los archivos especiales de caracteres ** están relacionados con E / S y se utilizan para modelar dispositivos como impresoras, terminales y redes.
* ** Archivos binarios ** son programas ejecutables.

Existen dos formas de acceder a la información de los archivos:

* Acceso secuencial:
- Proporcionado en los primeros sistemas operativos.
- Un proceso solo podía leer todos los bytes o registros en un archivo en orden, comenzando desde el principio, pero no podía omitirlo y leerlo tantas veces como fuera necesario.
- Utilizado cuando el almacenamiento era cinta magnética.
* Archivo de acceso aleatorio:
- Introducido con el uso de discos.
- Permitir leer bytes o registros de un archivo fuera de servicio o acceder a los registros por clave en lugar de por posición.
- Esencial para muchas aplicaciones, por ejemplo, sistemas de bases de datos.

## Metadatos de archivo

![](https://d2vlcm61l7u1fs.cloudfront.net/media%2F8b0%2F8b0f2e5f-5aa7-466d-b758-f8f228281138%2FphprrO2Bm.png)

## Directorios

* Archivos especiales utilizados para realizar un seguimiento de los archivos.
* La forma más simple de sistema de directorio es tener un directorio que contenga todos los archivos.
* Tener todos los archivos en un solo directorio no fue útil para aplicaciones generales.
* Un sistema de directorio jerárquico (árbol de directorios) permitió tener tantos directorios como sea necesario agrupados de manera adecuada.

![](https://www.webopedia.com/FIG/DIRECTOR.gif)

## Layout

* Los sistemas de archivos se almacenan en discos.
* El sector 0 del disco se llama Master Boot Record (MBR) y se usa para iniciar la computadora.
* Al final del MBR está la tabla de particiones.

![](https://gcallah.github.io/OperatingSystems/graphics/FileSystemLayout.PNG)

* Boot block:
* Super block:

* I-node: Almacena la metadata de cada archivo

* ¿Cómo hacer un seguimiento de qué bloque va con qué archivo?

- Asignación contigua: todos los bloques de un archivo están físicamente uno al lado del otro.

![](https://images.slideplayer.com/27/9072630/slides/slide_2.jpg)

> Principal problema: La desfragmentación, es extremadamente caro en memoria secundaria.

- Asignación de lista enlazada: mantenga cada archivo como una lista enlazada de bloques de disco.

![](https://gcallah.github.io/OperatingSystems/graphics/Linkedlist.png)

> El acceso aleatorio es doloroso (Ya no hay acceso aleatorio)
> Estos punteros están en el disco, no en la memoria

- I-Nodes (nodo de índice): asocia cada archivo con una estructura de datos que enumere los atributos y las direcciones de disco del bloque del archivo.

![](https://miro.medium.com/max/2682/1*u6kVsD_Yl3DY43IJAixDqw.png)

* 15 punteros, 12 punteros a bloques de datos, 13 bloque indirecto, bloque que contiene punteros a bloques de datos, 14 bloques de datos doblemente indirectos (128 punteros), 15 bloques de datos indirectos triplicados.

> Tamaño máximo de archivo: 2113676 bloques de datos * 512 kB = 1032 GB
> La principal ventaja de este esquema es que el i-nodo necesita estar en la memoria solo cuando se abre el archivo correspondiente. (Menos gastos generales)

### Tarea moral
Revisar que es un i-node.