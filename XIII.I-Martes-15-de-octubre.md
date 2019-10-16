Se repasó lo que se vio la clase pasada.

Raid 10:

* Often referred to RAID 1+0.
* Mirroring and Striping.
* Data is written in stripes across primary disks.
* The primary disks have been mirrored to the secondary disks.

* Minimum 4 disks. (Complejo de implementar)
* Excellent redundancy.
* Excellent performance.
* Best option to mission critical applications.

* Si se tiene una aplicación que es crítica se recomienda tener este RAID.

## File Systems

* We have learned about external storage from a hardware point of view.
* From now on, we will think of disks as linear sequence of blocks and supporting two operations:
- Read block k
- Write block k

* But, if all we have are these two operations:
- How do we find information?
- How do keep one user from reading another's user data?
- How do you know which blocks are free?

* Just like any other resources of the computer, the operating system provides an abstract representation: Files.
* Files are logical units of information created by processes.
* A disk may contain thousands of them, each one independent from the other.

* Information in files must be persistent: not affected by process creation or termination.
* The part of the operating system dealing with files is known as the **file system**.

There are many types of file systems:

* Ext2, Ext3
* NTFS
* FAT, FAT32
* CDFS
* Many other

* Programmers use an API to interact with the file system.

### Requirements:

* Persistance
* Speed
* Size
* Sharing (Compartir información de archivos con otros usuarios)
* Protection
* Easy of use
* Random Access

* Disk: permanent storage
* Block/Sector: The smallest writable unit by a disk or File System. The File System Block is always the same size as or larger than disk block size.
* Partition: Subset of blocks.
* Volume: Name of collection of blocks. Disk or partition initialized with the File System.
* Superblock: Where the File System stores its critical information (Size, name, etc of the Volume).

## File

A file is an abstraction mechanism.

* Provides a way to store information on a disk and read it back later.
* Shields the user from the details of how and where the information is stored and how the disks actually work.

### File structure

There are three common possibilites to structure a file
* Bytes de secuencia:

- El sistema operativo no sabe o le importa qué está en el archivo. Solamente ve bytes.
- Este tipo de archivos son llamados archivos planos.
- Cualquier significado de estos bytes lo debe definir los programas a nivel de usuario.
- UNIX y Windows 98 tenían este acercamiento.

* Fixed length records:

- Los records pueden tener como un tamaño fijo como un tamaño variado, en este caso son de tamaño fijo.
- El conjunto de record son llamados archivos.
- Todos los records que conforman el archivo deben tener el mismo archivo.
- A la hora de borrar registros es complicado, puesto que al borrarse deja un espacio libre y se debe de mover el resto para ajustar ese espacio vacío.
- Se usa en sistemas operativos mainframe/midrange (Super computadoras).

* Arbol de récord de secuencia

- Implementa su estructura como un árbol B+.
- En el arbol se tiene una serie de keys para accesar a cada uno de los nodos del arbol.
- Los bloques o record no necesariamente tienen el mismo tamaño.
- La operación básica no es obtener el siguiente record, sino más bien, obtener el record con una llave específica.

## File types

* **Regular files** Contain user information.
* **Directories** are system files for maintaining the structure of the file system.
* **Character special files** are related to I/O and used to model devices such as printers, terminals, and networks.
* **Archivos binarios** are executable programs.

