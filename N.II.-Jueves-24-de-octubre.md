Se realizaron las exposiciones de los algoritmos de compresión.

## LZ77


## LZZ8

Fue la base para el algoritmo LZW.

Se logra la compresión al reemplazar las ocurrencias repetidas de datos con referenciass a un diccionario que se basa en el flujo de datos de entrada.

## LZW

Es un algoritmo de compresión sin perdida desarrollado Terry Welch como una versión mejorada del algoritmo LZ78 desarrollado por Abraham Lempel y Jacob Ziv. La mayoría de los métodos de compresión se basan en un análisis inicial del texto para identificar cadenas repetidas para armar un diccionario de equivalencias, asignando códigos breves a estas cadenas. En una segunda etapa, se convierte el texto utilizando los códigos equivalentes para las cadenas repetidas. Esto requiere dos etapas, una de análisis y una segunda de conversión y también requiere que el diccionario se encuentre junto con el texto codificado, incrementando el tamaño del archivo de salida. En textos largos se comprime aproximadamente la mitad del texto original. "Pasado, presente y futuro".