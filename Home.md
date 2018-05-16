# LNSCompFE #
LNSCompFE es un interfaz para facilitar la realización de intentos para las competiciones de [Las Noches Skyperas](http://nochesskyperas.1foro.com/). Aunque nada impide su utilización para un uso personal de grabación de partidas con (Wolf)MAME.

## Características ##
El realizar sucesivos intentos de grabación a los juegos puede ser algo tedioso, sobre todo si a estos juegos les afecta la NVRAM existente en el momento de la grabación. Por ello esta utilidad ofrece las siguientes ventajas:

* **Borrado de la NVRAM** y otros factores que afectan a la grabación y reproducción de la partida. Realmente no borra como tal, sino que realiza una copia de seguridad antes de comenzar y lo restaura al finalizar. **ATENCIÓN: Los DIP Switches no son borrados** para restablecer los valores por defecto, por dos razones:
  * Se guardan junto a la configuración de los botones, y se perdería esta configuración.
  * Al reproducir la partida, dichos interruptores son puestos de forma temporal en la posición en la que estaban cuando se grabó.
* En el momento de **grabar la partida** este programa permite:
  * **Decidir si conservar la partida tras jugarla**, mientras que lo habitual sería 
  * **Generar estadísticas** muy básicas para poder conocer el número de intentos realizados, la duración y puntuación obtenida (aunque esto último hay que ponerlo manualmente).
* Permite **reproducir las partida grabadas**
* Se puede **crear un vídeo AVI** a partis de una partida grabada, aunque esto es haciendo uso de la propia exportación de MAME pudiendo llegar a ocupar bastante gigabytes.

Como información adicional, varios archivos .bat para hacer una tarea similar (inclusive `record.bat` y `playback.bat` del propio WolfMAME) realmente realizan las copias de seguridad mal y funcionan porque asignan el directorio NVRAM al directorio `nul`

## Posibles ampliaciones ##
Cosas que puede que implemente adicionales, aunque por el momento no tengan uso en los Campeonatos de Las Noches Skyperas:

* **Poder definir una NVRAM inicial**
  * Esto puede ser útil si se quiere comenzar una partida dadas unas condiciones o cuando por ejemplo, [una recreativa puede tardar hasta 30 minutos en encenderse la primera vez o requiere una serie de acciones como reiniciarla en su primer arranque](http://wiki.mamedev.org/index.php/FAQ:Games).  
  * Será usada antes de iniciar un intento; y que será guardada si se conserva la partida
  * Y a su vez, el poder reproducir dicha partida restaurando el estado inicial guardado junto la partida.

# ¿LNSCompFE o LNSJugar? #
Bueno, realmente hacen lo mismo pero distintos por dentro y por fuera. Y se incluyen ambos en el paquete.

* LNSJugar es un archivo por lotes de la línea de comando sin florituras; posiblemente más *productivo* y cómodo de usar con el teclado. 
* LNSCompFE es un entorno gráfico más amigable para no iniciados que incluye cosas como poder previsualizar imágenes del juego, no esta restrigido a 3 juegos y otras cosas que pueden ser imposible o muy complicadas de hacer en un archivo bat.