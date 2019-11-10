¿Planear o programar?

* Ambos son igual de importantes
* Debe haber un balance

## Conceptos básicos de POO

* Objeto: Entidad abstracta que permite separar los diferentes componentes de un programa, simplificando así su elaboración, depuración y posteriores mejoras.
* Interfaz de un objeto: Metodos públicos.
* Firma de un objeto: Nombre, tipo de entrada y tipo de salida.
* Clase: Define los atributos y la interfaz de un objeto. (Es un molde)
* Herencia: Crear una clase hija basándose en una padre.
* Clase abstracta: Interfaz común para subclases concretas, las clases abstractas no se instancian.
* Override: Dar funcionalidad a atributos de la clase padre
* Overload: Mismo nombre, distintos parametros.
* Polimorfismo: Tratar a las clases hijas como sus clases padres.
* Composición: Reutilizar funcionalidad.
* Acoplamiento: Grado de dependencia entre dos clases.
* Cohesión: Elementos de la clase relacionados entre si.

## Primera actividad

### Instrucciones

1. Deben elaborar un mapa conceptual que incluye los principales conceptos de los diferentes
esquemas de gestión de memoria vistos en clases. Pueden utilizar cualquier herramienta para la
elaboración del mapa conceptual; no puede ser elaborado a mano.
2. Describa una estrategia que utilizarían para validar que la complejidad teórica de los algoritmos de búsqueda, vistos en clases, se cumple en la práctica cuando se ejecutan los algoritmos.
3. Debe describir, mediante código en Java, cómo podría implementarse un hash utilizando el lenguaje de programación Java. La implementación debe incluir todos los conceptos, vistos en clases, asociados a las tablas Hash.

### Respuestas

1. 

![](https://i.imgur.com/Uvnhjcn.png)

2. 

A la hora de verificar la complejidad de un algoritmo de búsqueda se podría realizar la prueba de forma simulacional, esto realizando casos de prueba con data simulada. Se utilizaría la misma estructura de datos en la que se desee realizar la búsqueda para cada algoritmo puesto a prueba. Al final se comprobaría si sus complejidades corresponden con el tiempo ocupado y si tienen sentido con el valor obtenido mediante la teoría

3. 

`package hash;`

`import java.util.*;`

`public class HashTable {`

        `private Hashtable<Integer, String> hm;`
	
	`public HashTable() {`
		`hm = new Hashtable<Integer, String>(); `
	`}`
	
	`public int aritmeticaModular(int llave) {`
		`//Elegimos un número primo para definir los buckets`
		`int primo = 2;`
		`return llave%primo;`
	`}`
	
	`public int midSquare(int llave) {`
		`//Tomar la llave y elevarla al cuadrado`
		`int llaveCuadrado = llave^2;`
		`//Tomar los r digitos de en medio del resultado`
		`int r = llaveCuadrado = llaveCuadrado/10;`
		`return (2^r)-1;`
	`}`
	
	`public int truncacion(int llave) {`
		`//Ignorar parte de la llave y usar el resto como el indice del array`
		`return llave%10;`
	`}`
	
	`public int folding(int llave) {`
		`//Dividir la llave en partes`
		`int primeraParte = llave/10;`
		`int segundaParte = llave/100;`
		
		`return primeraParte + segundaParte;`
	`}`
	
	`//Colisiones se pueden evitar examinando la tabla de hash y tratando`
	`//de encontrar otra ranura abierta para contener el elemento que causa la colisión.`
	
	
	
	
	

`}`