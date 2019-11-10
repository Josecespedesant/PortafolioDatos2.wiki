Al inicio de la clase se realizaron grupos para plantear una exposición dinámica acerca de los RAID.

* Redundancia: Capacidad de tolerar fallos y reponerse ante ellos.
* Data strpinig: Es una técnica para dividir lógicamente datos secuenciales (como un archivo).
* Miroring: Una forma de obtener redundancia.

## RAID 0

* Striping a nivel de bloque.
* Divide el bloque del archivo entre los dos archivos.
* No tiene paridad.
* No tiene miroring.
* No tiene redundancia.
* Mínimo 2 discos duros.
* Más eficiente en espacio y en tiempo de acceso.

![](https://upload.wikimedia.org/wikipedia/commons/thumb/1/19/Raid0.png/220px-Raid0.png)

## RAID 1 (Espejo)

* No tiene striping.
* Tiene miroring.
* Tiene redundancia.
* Mínimo 2 discos duros.
* Resulta útil cuando queremos tener más seguridad desaprovechando capacidad.

![](https://www.microgamma.com/tecnologia/i/461px-Raid1.png)

## RAID 3

* Striping a nivel de bytes.
* No es muy utilizado.
* Tiene redundancia.
* Permite transferencia de datos, videos e imágenes.
* Mínimo 3 discos duros.
* Uno de los discos duros para datos de paridad.

![](https://upload.wikimedia.org/wikipedia/commons/thumb/c/cd/Raid3.png/220px-Raid3.png)

## RAID 4

* Striping a nivel de bloque.
* Disco duro exclusivo para la paridad.
* Efectivo para almacenar archivos de gran tamaño y tener control de errores.
* Tiene redundancia.
* Acceso independiente.
* Mínimo 3 discos duros donde 2 son para control de errores y 1 para paridad.
* Se almacena en volúmenes dinámicos.
* Los volúmenes trabajan de forma independiente.
* Los procesos de escritura se hacen muy lentos por efecto cuello de botella.

![](https://upload.wikimedia.org/wikipedia/commons/d/d4/Raid4.png)

## RAID 5

* También llamado partición de paridad.
* Striping a nivel de bloque.
* Distribuye la información de paridad entre todos los discos.
* Mínimo 3 discos duros.
* Lectura rápida, escritura lenta porque la paridad tiene que seer calculada.
* Es el más usado.

![](https://sites.google.com/site/servidores153uteq/_/rsrc/1441383421491/raid-de-discos/arreglo-5-y-6/raid%205.png?height=236&width=320)