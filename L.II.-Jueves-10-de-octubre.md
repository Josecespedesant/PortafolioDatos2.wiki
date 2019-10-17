Se realizó quiz.

Se compararon los distintos tipos de RAID. 

## RAID 2

* No es muy común.
* Los discos giran de forma sincronizada.
* Se utiliza el bit de paridad.
* Tiene discos para datos y discos para paridad.

## RAID 5

* Striping a nivel de bloque.
* Paridad distribuida.
* Los datos se distribuyen por todos los discos.
* Tiene tolerancia a fallas.
* Tiene buen rendimiento.
* Tiene buena redundancia.
* Tiene lectura rápida pero escritura lenta.
* El espacio disponible es igual a (cantidad de discos - 1)
* A mayor cantidad de discos en uso, más eficiente será el sistema de almacenamiento.
* XOR.

![](http://hyperphysics.phy-astr.gsu.edu/hbase/Electronic/ietron/xor.gif)

## RAID 6

* Doble paridad
* Resistencia a fallas
* Striping a nivel de bloques