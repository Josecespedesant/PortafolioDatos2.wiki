Se entregó el examen y dos quices.

Se retomó levemente el tema de los inodos.

# Algorítmos de compresión

* La reducción del bit-rate implica codificar información utilizando menos bits que la representación original.
* La compresión puede ser con o sin pérdidas.
- La compresión sin pérdida reduce los bits al identificar y eliminar la redundancia estadística, no se pierde información.
- La compresión con pérdida reduce bits al identificar información innecesaria y eliminarla.
* El proceso de reducción del tamaño del archivo de datos se conoce como compresión de datos.
* La compresión es útil porque:
- Ayuda a reducir el uso de recursos, como el espacio de almacenamiento de datos o la capacidad de transmisión.

## Compresión con pérdida

* La compresión con pérdida es la compresión en la que se pierde parte de la información de la secuencia del mensaje original.
* Esto significa que las secuencias originales no pueden regenerarse a partir de la secuencia comprimida.
* La compresión con pérdida es la clase de métodos de codificación de datos que utiliza aproximaciones inexactas para representar el contenido.
* La tecnología de compresión con pérdida bien diseñada a menudo reduce los tamaños de archivo significativamente antes de que el usuario final note la degradación.
* La compresión con pérdida se usa principalmente para comprimir datos multimedia (audio, video e imágenes), especialmente en aplicaciones como transmisión de medios.

## Compresión sin perdidas

* Estos algoritmos permiten que los datos originales se reconstruyan perfectamente a partir de los datos comprimidos.

## Código Huffman

* David Huffman desarrolló el algoritmo como estudiante en una clase de teoría de la información en el MIT en 1950.
* El algoritmo ahora es probablemente el componente más utilizado del algoritmo de compresión, utilizado como el back-end de GZIP, JPEG y muchas otras utilidades.

### Compresión

* La idea detrás de la codificación de Huffman es asignar códigos binarios lo más cortos posible a los símbolos que aparecen con mayor frecuencia en los datos.
* Los símbolos con poca frecuencia se asignarán a códigos binarios de mayor longitud.
* El algoritmo Huffman construye un árbol binario, este árbol se usa para asignar códigos a los símbolos de entrada.
* Se realiza un primer paso en los datos comprimidos para obtener las estadísticas de los símbolos.
* Los símbolos están ordenados en una lista de acuerdo con su probabilidad. Los símbolos de esta lista ordenada son el nodo inicial de la construcción del árbol.

1. Si la lista contiene solo un nodo, finalice.
2. Seleccione los dos nodos (L y R) de la lista con las probabilidades más pequeñas.
3. Se crea un nuevo nodo (F) y se crea un subárbol siendo F el padre de L y R los hijos izquierdo y derecho respectivamente. El arco entre los nodos F y L está etiquetado como 0 y el arco entre los nodos F y R está etiquetado como uno.
4. F se agrega a la lista ordenada, con el valor de probabilidad igual a la suma de L y R.

![](http://homes.sice.indiana.edu/yye/lab/teaching/spring2014-C343/images/Huffman-tree-Fig5.24.png)

### Descompresión

El proceso de descompresión es simplemente una cuestión de traducir el flujo de códigos de prefijo a un valor de byte individual, generalmente atravesando el árbol de Huffman nodo por nodo a medida que cada bit se lee del flujo de entrada. Alcanzar un nodo hoja necesariamente termina la búsqueda de ese valor de byte particular. El valor de la hoja representa el carácter deseado. Por lo general, el Árbol Huffman se construye utilizando datos ajustados estadísticamente en cada ciclo de compresión, por lo tanto, la reconstrucción es bastante simple. De lo contrario, la información para reconstruir el árbol debe enviarse por separado.