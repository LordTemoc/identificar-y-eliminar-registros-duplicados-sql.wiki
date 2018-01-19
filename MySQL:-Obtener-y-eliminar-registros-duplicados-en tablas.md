### Puntos importantes:
* Dejará un row de todos los repetidos.
* Se utilizan dos queries una de select y otra de delete de manera separada porque el script de ambos queries resulta muy pesado para la base de datos.


Para obtener los id de los rows repetidos de las tablas se debe correr la siguiente consulta:


Primera query

`select DISTINCT a1.id as id `
`from {table_name} a1`
`inner join {table_name} a2`
`on a1.{propiedad_repetida} = a2.{propiedad_repetida}`
`and a1.id > a2.id`

`resultado: [1, 2, 3]`


Después de esto lo que necesitamos es eliminar los elementos que contengan la lista.


Segunda query

`delete from {table_name} where id in (1,2,3)`