Al inicio de la clase se preguntó que se hizo la clase pasada.

* Declarar un array usando una expresiòn como int vec[5]: es asignar un bloque continuo en memoria.
* La variable vec es un puntero al primer elemento del array.

Se realizó una actividad para realizar un método que imprime cada uno de los miembros de un array.

Se realizó una actividad relacionada con manejo de memoria, shallow coppy y deep copy.

## Referencias

* El término referencia significa casi lo mismo quela palabra "puntero"
* Algunas veces la palabra puntero es usada más en un contexto de C/C++ y referencia para otros lenguajes
* A su vez referencia es mas usada en un contexto de pasar parametros.

C++ también soporta el tipo de data de referencia.
Ejm:

int temp = 25;
int& reference = temp; -> Hace implicitamente la operación &.

printf(reference);

void swap(int& first, int& second){
     int temp = first;
     first = second;
     second = temp;
}


## Paso de parámetros

Hay dos:
* Paso de parámetros por valor (The caller will not see changes made by the callee to the parameter passed)
* Paso de parametro por referencia (The callee will receive an independent copy of the parameter)

### Paso de parámetros por valor:

void setVar(int x){
      x = 8;
}

void test(){
     int x = 10;
     setVar(x);
     cout<< x <<endl;
}

### Paso de parámetros por referencia:

 void setVar(int *xp){
     *x = 8;
 }

 void test(){
     int x = 10;
     setVar(&x);
     cout<< x <<endl;
 }

## Uso del heap en C/C++

* En C las funciones para hacer uso del heap malloc y free
* En C++ las funciones para hacer uso del heap son new y delete

Tarea moral: ¿Para qué se utiliza el operador ->?

* Java tiene punteros pero no son manejados con operadores como * o &.
* Tipos de datos simples como int, double, char y otros son los mismos que en C.

La gestión de memoria en java tiene dos funciones principales:
* Menos errores, esto porque maneja la memoria por el programador.
* Pero es más lento

### Recolector de basura

* Algunos lenguajes como Java tiene reclamación automática de almacenamiento.
* El recolector de basura mantiene un mapeo de todas las referencias al heap.

Usualmente trabaja en dos fases:

* Fase de marcado: Marca cuando una celda está siendo utilizada o no.
* Fase de reclamación: Todas las celdas que no se marcaron se vuelven disponibles y haciendo un proceso de compactación.