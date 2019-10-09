Al inicio de la clase se realizaron grupos para plantear una exposición dinámica acerca de los RAID.

## RAID 0

Tiene striping a nivel de bloque, divide el bloque del archivo entre los dos archivos, no tiene paridad, no tiene miroring, no tengo redundancia, es más eficiente en espacio y en tiempo de acceso.

Redundancia: Capacidad de tolerar fallos y reponerse ante ellos.
Miroring: Una forma de obtener redundancia.

## RAID 1

Se crea una copia exacta (o espejo) de un conjunto de datos en dos o más discos. Esto resulta útil cuando queremos tener más seguridad desaprovechando capacidad.

## RAID 3

Divide los datos a nivel de bytes en lugar de bloques, no es muy utilizado, permite la transferencia, de datos, videos e imagenes, se necesitan mínimo 3 discos, uno de ellos para datos de paridad.

## RAID 4

La diferencia entre el raid 4 y 3 es que no se divide en bytes, se divide en bloques, tiene un disco exclusivo para la paridad, efectivo para almacenar archivos de gran tamaño y tener un control de errores. Su acceso es independiente, tiene un mínimo de 3 discos, donde 2 son para datos y 1 para paridad, se almacena en volumenes dinámicos, los volumenes trabajan de forma independiente. Los procesos de escritura se hacen muy lentos por efecto cuello de botella.

## RAID 5

También llamado particion de paridad, es una división de datos a nivel de bloques que distribuye la información de paridad entre todos los discos miembros del conjunto. Es el más usado.