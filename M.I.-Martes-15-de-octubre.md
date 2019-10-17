Se repasó lo que se vio la clase pasada.

Raid 10:

* A menudo se refiere a RAID 1 + 0.
* Mirroring y striping
* Los datos se escriben en stripes en los discos primarios.
* Los discos primarios se les hace mirroring en los discos secundarios.

* Minimo 4 discos. (Complejo de implementar)
* Excelente redundancia.
* Excelenet rendimiento.
* La mejor opción para aplicaciones de misión crítica.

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

Existen dos formas de acceder a la información de los archivos:

* Sequential Access:
- Provided in early operating systems.
- A process could only read all the bytes or records in a file in order, starting at the beginning, but couldn't skip around and read as often as needed.
- Used when the storage was magnetic tape.
* Random Access File:
- Introduced with the usage of disks.
- Allow to read bytes or records of a file out of order or to access records by key rather than by position.
- Essential for many applications, for example database systems.

## File metadata

![](https://d2vlcm61l7u1fs.cloudfront.net/media%2F8b0%2F8b0f2e5f-5aa7-466d-b758-f8f228281138%2FphprrO2Bm.png)

## Directories

* Special files used to keep track of files.
* The simplest form of directory system is having one directory containing all files.
* Having all files in a single directory was not useful for general applications.
* A hierarchical directory system (tree of directories) allowed to have as many directories as needed grouped in a suitable way.

![](https://www.webopedia.com/FIG/DIRECTOR.gif)

## Layout

* File systems are stored on disks.
* Sector 0 of the disk is called Master Boot Record (MBR) and is used to boot the computer.
* At the end of the MBR is the partition table.

![](https://gcallah.github.io/OperatingSystems/graphics/FileSystemLayout.PNG)

* Boot block:
* Super block:
* I-node: Almacena la metadata de cada archivo

* How to keep track of which block go with which file?

- Contiguous allocation: All blocks of a file are physically next one of each other.

![](https://images.slideplayer.com/27/9072630/slides/slide_2.jpg)

> Principal problema: La desfragmentación, es extremadamente caro en memoria secundaria.

- Linked-List allocation: Keep each file as a linked list of disk blocks.

![](https://gcallah.github.io/OperatingSystems/graphics/Linkedlist.png)

> Random access is painful (Ya no hay Random access)
> These pointers are on the disk not on memory

- i-Nodes (index-node): Associate each file with a data structure which lists the attributes and disk addresses of the file's block.

![](https://miro.medium.com/max/2682/1*u6kVsD_Yl3DY43IJAixDqw.png)

* 15 pointers, 12 pointers to data blocks, 13th indirect block, block containing pointers to data blocks, 14th doubly indirect data blocks (128 pointers), 15th triply indirect data blocks.

> Maximum File Size: 2113676 data blocks * 512 kB = 1032 GB
> The main advantage of this scheme is that the i-node need to be in memory only when the corresponding file is opened. (Less overhead)

### Tarea moral
Revisar que es un i-node.