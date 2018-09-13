Lista de cambios hechos en LNSCompFE.

## Actual ##

Ninguna modificación por el momento.

Sin embargo esta son la cosas que deseo añadir:

* Ya que se guardan las estadísticas... estaría bien mostrar en alguna parte el número de intentos; la mayor y la menos puntuación grabada.
* Mirar lo de poder grabar desde un estado preestablecido.

## LNSCompFE v1.1.0 ##

[Publicada el 29/08/18](https://github.com/Chixpy/LNSCompFE/releases/tag/v1.1.0)

* Arreglado un pequeño bug, cuando se limpiaba la lista de juegos en la configuración la imagen del último juego seleccionado antes de borrarlo se seguía mostrando.
* Añadida en la ayuda que pasa si no se encuentra la clave del juego o hay una línea vacía en la configuración.
* Añadida en la configuración la posibilidad de poder añadir parámetros en la línea de comandos de cada una de las acciones. Algunos parámetros son fijos para el correcto uso del programa en cada opción.
* Se captura la salida por consola de MAME:
  * Al grabar un INP, se muestra en el formulario para grabar el INP tras salir. De esta forma se sabe con más precisión el tiempo que ha durado la grabación y la velocidad que se ha hecho.
  * Al reproducir un INP y grabar un AVI, al salir se muestra en un mensaje del sistema para ver la fecha y hora de grabación, así como la velocidad media a la que fue grabado (y reproducido).
  * Aparte se ha añadido el parámetro ´-inplayout standard´ para que no se muestre un error propio del WolfMAME (en versiones anteriores a la 0.185 o así).
  * Y además, en teoría, si hay algún problema con algún parámetro del usuario se podrá ver el error.

## LNSCompFE v1.0.3 ##

[Publicada el 05/06/18](https://github.com/Chixpy/LNSCompFE/releases/tag/v1.0.3)

* Añadido botón para abrir las carpetas de MAME, imágenes, INP y NVRAM
* Cambiado el orden de tabulación de tal forma que inicialmente esta activa la lista de juegos, en vez de el nick del jugar. De esta forma se puede elegir juego con las flechas directamente y se evita el borrar el nick sin querer.

## LNSCompFE v1.0.2 ##

[Publicada el 02/06/18](https://github.com/Chixpy/LNSCompFE/releases/tag/v1.0.2)

* Añade la cabecera del CSV de estadísticas si se crea un archivo nuevo.
* Cuando se pulsaba ESC en el formulario para introducir la puntuación, la puntuación introducida era ignorada en las estadísticas. Ahora se guarda el contenido de dicho campo de todas formas en dicho fichero.

## LNSCompFE v1.0.1 ##

[Publicada el 28/05/18](https://github.com/Chixpy/LNSCompFE/releases/tag/v1.0.1)

* Arreglado un pequeño errorcillo: En las opciones `Crear AVI` y `Reproducir INP`, si se cancela el seleccionar un archivo .inp entonces la ventana principal se quedaba desactivada y dejaba de funcionar.

## LNSCompFE v1.0.0 ##

[Publicada el 27/05/18](https://github.com/Chixpy/LNSCompFE/releases/tag/v1.0.0)

Versión inicial.