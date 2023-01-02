# Pantalla #
En esta página se describe el funcionamiento de la pantalla que muestra la información al usuario.
## Sobre la pantalla ##
La pantalla utilizada es una pantalla LCD de 16 columnas y 2 filas controlada por I2C. Estas pantallas disponen de un módulo adosado a la parte trasera que simplifica las comunicaciones con la pantalla al poder manejarla por I2C. Dicho módulo dispone de un potenciómetro para regular el contraste de las letras y de dos pines que permiten encender la retroiluminación de la pantalla.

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

## Bibliografía ##
* [https://controllerstech.com/i2c-lcd-in-stm32/](https://controllerstech.com/i2c-lcd-in-stm32/) - (Las funciones que se han utilizado están basadas en funciones de esta página, aunque se han modificado para ajustarse a los objetivos deseados, añadiendo por ejemplo el salto de línea).
* [https://pdf1.alldatasheet.com/datasheet-pdf/view/63673/HITACHI/HD44780.html](https://pdf1.alldatasheet.com/datasheet-pdf/view/63673/HITACHI/HD44780.html) - Datasheet del módulo de comunicación I2C de la pantalla.
* [https://embeddedexpert.io/?p=655](https://embeddedexpert.io/?p=655) - Información sobre como posicionar el cursor entre otras cosas.
