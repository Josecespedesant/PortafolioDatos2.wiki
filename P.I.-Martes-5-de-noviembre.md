Se continuó el taller sobre fundamentos de bases de datos.

## Para insertar en una tabla

INSERT INTO < table >

( campo1, campo2, campo3, ..., campoN )

VALUES

(' ', ' ', ' ', ' ', ... , ' '),

('','','','',...,''),

('','','','',...,''),

('','','','',...,'')


En la ultima fila no se pone ,

## Para borrar de una tabla

DELETE FROM < table >
WHERE nombreColumna = valor

Donde valor tiene que estar entre '' si es un varchar o fecha, si es un entero o un booleano no se ponen ''

## Para actualizar una tabla

UPDATE < table >
Set < campo1 > = ' '
WHERE < campo > = < valor >

## Para obtener de una tabla

Para obtener todas las filas de una tabla:

SELECT * FROM < table >

### Para obtener todas las filas dada una columna específica

SELECT * FROM < table > WHERE columna = ' '

### Para obtener campos específicos de una tabla dada por una columna en específico

SELECT campo1, campo2 FROM < table > WHERE columna = ' '

### Para darle un alias a una tabla

SELECT *

FROM < table > A

WHERE A.columna = ' '


### Para obtener todos los datos entre dos valores

SELECT * 

FROM < table > A

WHERE A.columna BETWEEN X AND Y

### Para obtener todos los datos que comiencen con una letra o cadena de caracteres

SELECT * 

FROM < table > A

WHERE A.columna LIKE '%cadena'

### Para obtener columnas específicas

SELECT E.carnet, N.idCurso, N.nota

FROM Estudiante E

INNER JOIN Notas N ON E.carnet = N.carnet

WHERE E.carnet IN ('2017080238','2017097147')


***

## Segunda actividad

### Instrucciones

A cada grupo se le entregarán una serie de conceptos asociados al tema asignado y deben realizar un
agrupamiento lógico de los conceptos. Una vez que el profesor brinde el visto bueno del agrupamiento
deben elaborar un mapa conceptual que refleje el agrupamiento y que permita describir el contenido del
tema asignado, a través de los conceptos y sus relaciones.


### Respuesta

![](https://i.imgur.com/beRMeke.png)