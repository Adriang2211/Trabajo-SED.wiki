# Pantalla #
![image](https://user-images.githubusercontent.com/61050000/210877917-2e58e057-49bc-45b4-8960-adb80a27fa41.png)

En esta página se describe el funcionamiento de la pantalla que muestra la información al usuario.

## Sobre la pantalla ##
La pantalla utilizada es una pantalla LCD de 16 columnas y 2 filas controlada por I2C. Estas pantallas disponen de un módulo adosado a la parte trasera que simplifica las comunicaciones con la pantalla al poder manejarla por I2C. Dicho módulo dispone de un potenciómetro para regular el contraste de las letras y de dos pines que permiten encender la retroiluminación de la pantalla.

La conexión de la pantalla a la placa por lo tanto es como la de la mayoría de los dispositivos I2C, 2 cables de alimentación (5V y GND) y dos cables para la comunicación (SCL y SDA). Esta pantalla cuenta con la posibilidad de configurar 8 direcciones distintas como se explica más adelante.

## Configuración en el STM32CubeIDE ##
Se habilitan las comunicaciones por el puerto I2C1. No es preciso realizar ningún otro ajuste. La velocidad por defecto es adecuada y no se emplean interrupciones puesto que solo se requiere transmitir información y en ningún momento es necesario leer información del dispositivo. Los tiempos de transmisión son lo suficientemente bajos como para que no sea necesario el uso de interrupciones.

Los pines SCL y SDA se indican en el IDE. Los correspondientes al puerto I2C1 son el pin PB7 para SDA y PB6 para SCL.

## Programando la pantalla por I2C ##

### Introducción ##
En primer lugar es necesario definir la dirección de la pantalla. El módulo para la comunicación I2C dispone de tres pines que se pueden conectar o no para modificar la dirección de la pantalla y así poder conectar hasta 8 pantallas a una misma línea I2C. En este caso se dejarán los pines sin conectar, por lo que la dirección será la `0x4E` , que es la dirección por defecto.

Para la comunicación se envían comandos y datos de forma diferenciada.

Los comandos son instrucciones para la pantalla del tipo borrar, mover el cursor... mientras que los datos son los caracteres que se quieren escribir en la pantalla.

A partir de estas funciones se pueden programar otras funciones más complejas que por ejemplo, además de enviar el texto necesario, envíen comandos para posicionarlo en la pantalla correctamente.

### Actualizando la pantalla ###
Como actualizar la pantalla requiere un cierto tiempo, es una tarea que no se hace a lo largo del programa: se hace en un momento puntual cada cierto tiempo. Un temporizador genera interrupciones que hacen que se refresque la pantalla con el contenido que se ha ido dejando en la cadena de texto correspondiente.

El ajuste de la frecuencia a la que se refresca la pantalla se ha hecho de forma empírica, comprobando qué valor se adaptaba mejor a las necesidades del proyecto. Se ha determinado que el tiempo óptimo está entre medio segundo y un segundo. Refrescar la pantalla demasiado rápido dificulta la lectura ya que prácticamente no da tiempo a mostrar el mensaje. Un tiempo excesivo haría que no se actualicen los datos con la suficiente rapidez.

### Funciones ###

     lcd_init();

Realiza la configuración inicial de la pantalla siguiendo las órdenes que se especifican en el datasheet del módulo de comunicación de la pantalla (un enlace a una web con dicho datasheet se puede encontrar más abajo en la bibliografía).

Cabe destacar que la función utiliza numerosas veces HAL_Delay. Esto se debe a que se especifica en el datasheet que debe esperarse tras enviar algunos comandos. Los tiempos que se han empleado en este proyecto están más ajustados que los que se encuentran en algunas de las referencias bibliográficas indicadas, pero son necesarios y no se pueden eliminar o reducir mucho más. Se emplea HAL_Delay y no otras alternativas como el uso de HAL_GetTick porqeu es más sencillo y en esta parte del programa no supone ningún inconveniente, puesto que es el arranque y todavía no deberían producirse interrupciones de ninguna clase. Si se produjesen, tampoco sería especialmente problemático ni que la función init quede a medias ni que se tarde unas milésimas de segundo en atender la interrupción. En su conjunto, la función init se ejecuta en bastante menos de un segundo.

     lcd_send_cmd(char cmd);


     lcd_send_data(char data);


     lcd_send_string(char *str);


     lcd_update(char *str);


     lcd_clear();


## Bibliografía ##
Muchas de las funciones están basadas en las páginas que se recogen a continuación aunque algunas como lcd_send_string han sido modificadas para adaptarlas a las necesidades del proyecto y al hardware del que se dispone y otras han sido creadas "de cero" como clear.
* [https://controllerstech.com/i2c-lcd-in-stm32/](https://controllerstech.com/i2c-lcd-in-stm32/).
* [https://pdf1.alldatasheet.com/datasheet-pdf/view/63673/HITACHI/HD44780.html](https://pdf1.alldatasheet.com/datasheet-pdf/view/63673/HITACHI/HD44780.html) - Datasheet del módulo de comunicación I2C de la pantalla.
* [https://embeddedexpert.io/?p=655](https://embeddedexpert.io/?p=655) - Información sobre como posicionar el cursor entre otras cosas.
