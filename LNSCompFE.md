Por el momento y hasta que LNSCompFE esté más desarrollada no hay ayuda específica disponible.

Aunque por el momento puedo mostrar alguna imagen...

Una versión muy inicial.
![LNSCompFE Preview 1](img/LNSCompFE/TeaserXD1.png)

Esto ya comienza a hacer algo.
![LNSCompFE Preview 2](img/LNSCompFE/TeaserXD2.png)

El programa va a tener las mismas funciones básicas que [LNSComp](LNSComp) pero más bonito y con ventanas. Aunque tendrá algunos añadidos que no afectarán a ese comportamiento inicial:

* No es necesario que el programa se encuentre el mismo directorio que el MAME a utilizar.
* Lee `MAME.INI` para obtener los directorios de NVRAM, DIFF e INP. El directorio HI está definido como constante en el código del plugin de Hiscores, por tanto siempre será el mismo dentro del directorio de MAME a no ser que se edite a mano.
* No está limitado a 3 juegos, puede ser el número que se quiera. Aunque tener muchos hará que se visualice incorrectamente el TRadioGroup (Podría cambiarse a una TListBox, pero es más feo para pocas opciones)