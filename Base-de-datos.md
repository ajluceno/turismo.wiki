**Aquí podemos ver nuestra base de datos de firebase, tendrá 3 colecciones: **
***

* ### vuelos: con 5 documentos, cada uno con 7 campos (aerolinea, destino, destinoMa, hora_llegada, hora_salida, origen y precio). 
***

* ###  hoteles: con 5 documentos, cada uno con 7 campos (destino, destinoMa, estrellas, foto, nombre, precioDia y puntuacion).
***
 
* ### moneda: con 6 documentos, cada uno con 4 campos (destino, moneda, simbolo y valorEuro).

***


El campo destino es el que referencia cada una de las tablas, esto es necesario para poder buscar información en diferentes tablas, este campo no suele mostrarse en la aplicación, por seguridad y evitar posibles errores, por lo cual hemos creado otro campo llamado destinoMa que nos mostrará el nombre de los destinos en diferentes idiomas.


![](https://raw.githubusercontent.com/ajluceno/turismo/master/fotosTurismoApp/database.png)