Por el momento y hasta que LNSCompFE esté más desarrollada no hay ayuda específica disponible.

Aunque por el momento puedo mostrar alguna imagen...

Una versión muy inicial.
![LNSCompFE Preview 1](img/LNSCompFE/TeaserXD1.png)

Esto ya comienza a hacer algo.
![LNSCompFE Preview 2](img/LNSCompFE/TeaserXD2.png)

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
  
## Reproducir INP ##

Este botón simple y llanamente permite reproducir un INP guardado. 

Prepara la NVRAM, mostrará un cuadro de diálogo para elegir el archivo INP, lo reproduce, restaura la NVRAM y ya está.

Por defecto se activa la visualización de los botones pulsados en cada momento (y por tanto poder comprobar los DIP Switches con **Supr**)

## Grabar AVI [V] ##

Otra opción simple y similar a Reproducir INP. 

![Opción Reproducir INP de LNSComp](img/LNSComp/GrabarAVI.png)

Prepara la NVRAM, pregunta por el archivo INP, lo reproduce... pero esta vez a la máxima velocidad que pueda el PC sin saltar frames a la vez que graba un AVI, en el directorio SNAP.

Cuidado porque los AVI generados por MAME son sin compresión y pueden ocupar a 1 GB el minuto (depende de la resolución real del juego).

Por otra parte, los AVI generados son convertidos a 60fps independientemente de la frecuencia del juego manteniendo la velocidad original. 

**No activar el salto de frames durante la grabación** para acelerarlo más, en el AVI se saltarían también esos frames.

Una vez grabado el AVI posiblemente quieras corregir la relación de aspecto a 4:3 ([u otras...](https://www.arcade-museum.com/monitor.html)) y comprimirlo con tu editor de vídeo favorito.

* **Nota**
  * Para que Youtube muestre un vídeo a 60fps, el vídeo debe tener una altura de 720 o más. Así que si lo quieres subir ahí, posiblemente tengas que ampliar el tamaño del vídeo antes de hacerlo.

## Ayuda [O] ##

Esta pantalla:

![Ayuda de LNSComp](img/LNSComp/Ayuda.png)

## Practicar [P] ##

Consiste en ejecutar el juego sin más y sin grabar INP, no borra NVRAM ni antes ni despues, funcionan savestates, cheats, etc.