Por el momento y hasta que LNSCompFE esté más desarrollada no hay ayuda específica disponible.

Aunque por el momento puedo mostrar alguna imagen...

Una versión muy inicial.
![LNSCompFE Preview 1](img/LNSCompFE/TeaserXD1.png)

Esto ya comienza a hacer algo.
![LNSCompFE Preview 2](img/LNSCompFE/TeaserXD2.png)

¡Ya funciona!. Solo falta depurar unas cosillas...
![LNSCompFE Preview 3](img/LNSCompFE/TeaserXD3.png)

## Diferencias respecto a LNSComp ##

El programa tiene las mismas funciones básicas que [LNSComp](LNSComp) pero más bonito y con ventanas. Aunque con algunos añadidos que no afectarán a ese comportamiento inicial:

* Puede mostrar imágenes del juego.
* No es necesario que el programa se encuentre el mismo directorio que el MAME a utilizar.
* Lee `MAME.INI` para obtener los directorios de NVRAM, DIFF e INP. El directorio HI está definido como constante en el código del plugin de Hiscores, por tanto siempre será el mismo dentro del directorio de MAME a no ser que se edite a mano.
* No está limitado a 3 juegos, puede ser el número que se quiera. Aunque tener muchos hará que se visualice incorrectamente el TRadioGroup (Podría cambiarse a una TListBox, pero es más feo para pocas opciones).

## Instalación ##

Tan solo decomprime [`LNSCompFE_X_X.7z` dónde quieras](https://github.com/Chixpy/LNSCompFE/releases)... 

`LNSCompFE.exe` puede funcionar desde cualquier directorio, aunque es recomendable que esté en el mismo directorio del ejecutable del (Wolf)MAME que se vaya a usar. 

Sin embargo, `LNSComp.bat` se debe copiar **en el mismo directorio del ejecutable del (Wolf)MAME** que se vaya a usar. Además el programa presupone que **no se ha cambiado la configuración de los directorios de NVRAM, HI y DIFF** y además ***fuerza que los INP se guarden en el directorio INP* para que funcione correctamente. [Para más información lee su página correspondiente](LNSComp).

## Configuración ##

Para cambiar la configuración del programa pulsa el botón `Editar configuración` en la ventana principal para que se muestre la ventana de configuración.

![Configuración de LNSCompFE](img/LNSCompFE/Config.png)

### Parámetros: ###

* **Ejecutable de MAME**
  * Ruta al ejecutable de MAME. En caso de dejarse vacío buscará algunos nombres más comunes en el directorio dónde se encuentre el programa. (Preferentemente `mamearcade.exe`)  
* **Directorio de imágenes**
  * Directorio donde se buscarán las imágenes de los juegos. En caso de estar vacío se usará el definido en el archivo `MAME.ini` o el usado por defecto (`snap`).
* **Listado de juegos**
  * Listado de claves de juego, un juego por línea. A diferencia de LNSComp.bat; tan solo es necesaria la clave y no tiene porque ser obligatoriamente 3 juegos. 

----

* **Nota:**
  * LNSComp y LNSCompFE usan distintos archivos de configuración independientes.
  
## Grabar INP [E] ##

Esa opcion se ejecuta pulsando `Grabar INP` en el menú principal.

Con esta opción, se ejecutará MAME grabando un INP con la NVRAM limpia. Tras jugar y salir de MAME, se mostrará otro poco de información y realizará un par de preguntas:

![Opción GrabarINP de LNSCompFE](img/LNSCompFE/GrabarInp.png)

* **Puntuación:** 
  * Básicamente es eso, la puntuación conseguida. Este dato tiene dos funciones:
    * Es usado como diferenciador en caso de que se quiera conservar la partida; puesto que se guardan con el formato `<ClaveJuego> - <usuario> - <puntuación>.inp`
    * Se guarda en el archivo que guarda el registro de los intentos (para poder usarlo para hacer gráficas y tal con una hoja de cálculo)
  * En los juegos que se compita a SpeedRun, aquí se puede poner el tiempo realizado (o una aproximación) ya sean frames o tiempo como tal.
  * Si se ha abortado el intento no hace falta introducir nada.
  * En este campo además puede extenderse para añadir un poco más de información que se quiera registrar (como por ejemplo el número de continuaciones), pero esto se explicará después un poco más.
* **Conservar la partida**
  * Esto es sencillo, pregunta si se desea conservar la partida o deseschar.
  * Si se conserva el archivo será copia a otro con nombre `<ClaveJuego> - <usuario> - <puntuación>.inp` y conservar la copia para cuando se realicen nuevos intentos.
  * Si no se conserva, no hace nada y vuelve al menú.
  * De todas formas el INP original `<ClaveJuego>.inp` se conserva hasta que se comience otra partida, por si se responde mal sin querer.

Tras esto restaurará la NVRAM original, registrará el intento en el archivo `LNSStats\<ClaveJuego>.csv` y volverá al menú principal.

* **Nota**
  * Si la partida ha durado menos de 60 segundos, las anteriores cuastiones no se realizarán ni se registrará el intento. Al igual que pasa en el anterior caso la partida grabada seguirá conservándose en `<ClaveJuego>.inp` hasta que se comience otra partida
  
![Opción GrabarINP cuando se juega durante menos de 60 segundos de LNSCompFE](img/LNSCompFE/NoCont.png)

### Puntuación ###

El dato de la puntuación en sí mismo es sencillo. Tal vez puede presentar algún problema el saber como registrarlo en caso de la competición sea de SpeedRun o si es válido continuar y afecta al cómputo de los puntos/tiempo.

#### SpeedRun ####

Si la competición es de SpeedRun, se tienen varias opciones:

* Calcular el tiempo con un crónometro externo (aka. teléfono) y anotarlo en el dato en forma de `HH:MM:SS,CC` o similar (por ejemplo, solo `MM:SS`)
* Usar el contador de frames de MAME que se muestra con **F11** y así poder obtener un valor aproximado (Y aquí también sería recomendable comenzar la partida aproximadamente sobre el mismo frame para poder comparar los tiempos de forma fácil)
* Cuando se termina la partida muestra el nº de segundos transcurridos desde que se ejecuto MAME hasta que se sale de el... pero no es nada fiable (porque incluye el tiempo que tarda en cargar el juego, hasta que comienza y el tiempo posterior de cuando se termina y se sale).

Por lo demás estaría bien que estuvieran escritos de una forma amigable con las hojas de cálculo.

#### Continuaciones ####

Si el número de continuaciones no computa en el tiempo o los puntos, registrar este dato no va más allá de la mera curiosidad y no hace falta añadirlo.

Sin embargo, si se quiere añadir lo recomendable sería registrarlo de la siguiente forma: `<Puntos>,<Continuaciones>` o `<Tiempo>,<Continuaciones>`. Separado por coma y sin espacios alrededor de dicha coma.

Esto permitiría con una hoja de cálculo automatizar los cálculos a realizar porque realmente estamos añadiendo otra columna con ese dato.

## Reproducir INP ##

Este botón simple y llanamente permite reproducir un INP guardado. 

Prepara la NVRAM, mostrará un cuadro de diálogo para elegir el archivo INP, lo reproduce, restaura la NVRAM y ya está.

Por defecto se activa la visualización de los botones pulsados en cada momento (y por tanto poder comprobar los DIP Switches con **Supr**)

## Grabar AVI ##

Otra opción simple y similar a Reproducir INP. 

Prepara la NVRAM, pregunta por el archivo INP, lo reproduce... pero esta vez a la máxima velocidad que pueda el PC sin saltar frames a la vez que graba un AVI, en el directorio SNAP.

Cuidado porque los AVI generados por MAME son sin compresión y pueden ocupar a 1 GB el minuto (depende de la resolución real del juego).

Por otra parte, los AVI generados son convertidos a 60fps independientemente de la frecuencia del juego manteniendo la velocidad original. 

**No activar el salto de frames durante la grabación** para acelerarlo más, en el AVI se saltarían también esos frames.

Una vez grabado el AVI posiblemente quieras corregir la relación de aspecto a 4:3 ([u otras...](https://www.arcade-museum.com/monitor.html)) y comprimirlo con tu editor de vídeo favorito.

* **Nota**
  * Para que Youtube muestre un vídeo a 60fps, el vídeo debe tener una altura de 720 o más. Así que si lo quieres subir ahí, posiblemente tengas que ampliar el tamaño del vídeo antes de hacerlo.

## Practicar ##

Consiste en ejecutar el juego sin más y sin grabar INP, no borra NVRAM ni antes ni despues, funcionan savestates, cheats, etc.