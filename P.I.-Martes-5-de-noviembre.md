Se continuó el taller sobre fundamentos de bases de datos.

Para insertar en una tabla

INSERT INTO <table>
(campo1, campo2, campo3, ..., campoN)
VALUES
('','','','',...,''),
('','','','',...,''),
('','','','',...,''),
('','','','',...,'')

En la ultima fila no se pone ,

Para borrar de una tabla
DELETE FROM <table>
WHERE nombreColumna = valor

Donde valor tiene que estar entre '' si es un varchar o fecha, si es un entero o un booleano no se ponen ''