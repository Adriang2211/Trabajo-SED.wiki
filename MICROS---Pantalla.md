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

La configuración del temporizador por lo tanto es la siguiente:
* Frecuencia de reloj: `50MHz`
* Prescaler: `49999`
* Period: `500`

El tiempo por lo tanto es de 0,5 segundos (2Hz):
frecuencia = reloj/ (prescaler + 1) * (period + 1) = 50.000.000/(50.000 * 501) = 2
(Aproximadamente, para exactitud total el periodo debería ser 499).

El temporizador que se ha empleado es el TIM2, de tipo básico con interrupciones. Es en el callback donde se llama a la función lcd_update. La cadena de texto enviada ya ha sido preparada previamente en la función main del programa. Este temporizador se ha reutilizado para el cálculo de la media de humedad de los últimos 5 segundos.

### Código en main ###
El código en main solo se tiene que encargar de introducir la información necesaria en la cadena de texto `texto_pantalla` declarada como variable global para que el callback del temporizador que actualiza la pantalla tenga acceso posteriormente.

Para guardar información en dicha cadena de texto se emplean las funciones de la string library `string.h`. Las funciones utilizadas son en particular`strcpy` para la copia de una cadena de texto en la cadena de texto `texto_pantalla` y la función `strcat` para concatenar posteriormente la primera función con otros fragmentos. 

Para la representación en la pantalla se requiere que toda la información esté almacenada como cadenas de texto, por lo que el valor de la humedad (almacenada en la variable global media) se convierte a un string mediante la función `sprintf` de la biblioteca `stdio`. Dicho string se concatena mediante la mencionada función `strcat`. Adicionalmente, para que siempre ocupe el mismo espacio en la pantalla se añade un cero a la izquierda a los valores de un dígito. En el caso del 100, por cuestiones de espacio, se omite el "%".

Las operaciones anteriores son iguales para cualquier estado en el que se encuentre el sistema. El resto de la información mostrada en la pantalla dependerá del estado en el que se encuentre el sistema. A continuación se muestra la parte de código común a todos los casos y lo que se muestra cuando el sistema está midiendo y listo para regar cuando se requiera (standby):

     if (media >= 10)
	  	  sprintf(buffer, "%i", media);
	  else if (media==100)
		  sprintf(buffer, "%i", media);
	  else
		  sprintf(buffer, "0%i", media);

	  if (!flag_riego && flag_agua != 0){ // si no esta regando y hay agua en el deposito = midiendo
		  strcpy(texto_pantalla, "Midiendo...|SistHumedad:");
	      strcat(texto_pantalla, buffer);
	      if(media!=100)
	      strcat(texto_pantalla, "%");
	      strcat(texto_pantalla, "|STBY");
	     }

## Funciones ##

### Inicialización ###

     lcd_init();

Realiza la configuración inicial de la pantalla siguiendo las órdenes que se especifican en el datasheet del módulo de comunicación de la pantalla (un enlace a una web con dicho datasheet se puede encontrar más abajo en la bibliografía).

Primero se envía la orden de encendido del display de mostrar el cursor repetidas veces. Posteriormente se configura la pantalla para recibir la información en 4 bits. Más tarde se configuran aspectos como dónde debe escribirse, si el cursor debe parpadear o se borra el contenido de la pantalla entre otras cosas.

Cabe destacar que la función utiliza numerosas veces HAL_Delay. Esto se debe a que se especifica en el datasheet que debe esperarse tras enviar algunos comandos. Los tiempos que se han empleado en este proyecto están más ajustados que los que se encuentran en algunas de las referencias bibliográficas indicadas, pero son necesarios y no se pueden eliminar o reducir mucho más. Se emplea HAL_Delay y no otras alternativas como el uso de HAL_GetTick porqeu es más sencillo y en esta parte del programa no supone ningún inconveniente, puesto que es el arranque y todavía no deberían producirse interrupciones de ninguna clase. Si se produjesen, tampoco sería especialmente problemático ni que la función init quede a medias ni que se tarde unas milésimas de segundo en atender la interrupción. En su conjunto, la función init se ejecuta en bastante menos de un segundo.

### Enviar un comando ###

     lcd_send_cmd(char cmd);

Se envía un comando a la pantalla. Esta función es ligeramente diferente de lcd_send_data porque los datos se enmascaran de forma diferente, habilitando distintos bits. Sin embargo, en lineas generales, el procedimiento es el mismo en ambos casos: preparar la información que se va a enviar en un buffer y posteriormente transmitirla con `HAL_I2C_Master_Transmit`.

### Enviar datos ###

     lcd_send_data(char data);

Esta instrucción envía una letra a la pantalla. La pantalla se encarga de generar el carácter que se verá en la pantalla.

### Representar una cadena de texto ###

     lcd_send_string(char *str);

Esta instrucción llama repetidas veces a send_data, una por cada carácter que se desea enviar. El módulo de la pantalla automáticamente va desplazando el cursor una vez a la derecha por cada carácter que representa. El problema vendrá con el salto de línea. Cunado se quiere comenzar a escribir en cualquier a de las dos líneas hay que enviar un comando para que el cursor se ubique en la línea correspondiente. Para ello hay que llevar la cuenta del número de caracteres que se han representado para saber cuando enviar ese comando.

El segundo problema aparece con esa cuenta: cada vez que se llame a la función el valor de la variable no se conservaría. Por ello se emplea una variable de tipo `static` que mantiene la cuenta en todo momento. Así, cuando se enviase el mensaje "Bienvenido al" y posteriormente "sistema de riego", el la pantalla se escribiría en la primera línea "Bienvenido al si" y después "tema de riego" en la segunda línea, sin importar que las cadenas de texto se hayan pasado en momentos diferentes.

          while (*str){
		lcd_send_data (*str++);
		contador_linea = (contador_linea) % (ROWS*LINES); //Contar hasta el número de caracteres máximo
		contador_linea++;
		if (contador_linea == ROWS)
			lcd_send_cmd(0xc0); //Pasa a la segunda línea
		if (contador_linea > ROWS*LINES)
			return; //No hace nada más porque no hay espacio

### Actualización de la información en pantalla ###

     lcd_update(char *str);

Esta función llama a lcd_send_string y le pasa la cadena de texto que ha recibido como parámetro. La diferencia radica en que se ejecuta previamente la función lcd_clear, que borra la pantalla. Aunque ambas funciones realicen tareas muy similares, lcd_send_string permitiría ir enviando pequeñas cadenas de texto y que se vayan representando unas detrás de otras en la pantalla mientras que en el caso de lcd_update, solo se puede escribir toda la pantalla de golpe.

La función empleada en este proyecto es esta, lcd_update, pero implementarlo de esta forma, el código sería más reutilizable ya que en otros proyectos puede interesar tener la posibilidad de escribir varios mensajes sin borrar la pantalla.

### Borrado de la pantalla ###

     lcd_clear();

Es una función que mediante un bucle escribe espacios en cada una de las posiciones de la pantalla. (Para cambiar de línea debe emplear el comando de salto de línea).


### Sobre la reutilización de código ###
El código en líneas generales está pensado para poderse reutilizar, pero existe un gran problema para ello: las direcciones de las posiciones de cada carácter de la pantalla varían si se cambia el hardware. Esto obliga a que si se utiliza una pantalla de distinto tipo, por ejemplo, una LCD de 16x4 en lugar de una de 16x2 como se ha utilizado en este proyecto, habría que añadir las instrucciones que permiten el salto a las siguientes líneas.

Mientras la pantalla que se utilice sea una LCD 16x2 no debería haber ningún problema a la hora de reutilizar el código.


## Bibliografía ##
Muchas funciones están basadas en información de las siguientes páginas, aunque han sido modificadas, adaptadas y en algunos casos escritas "de cero" para satisfacer los requisitos de este proyecto.
* [https://controllerstech.com/i2c-lcd-in-stm32/](https://controllerstech.com/i2c-lcd-in-stm32/).
* [https://pdf1.alldatasheet.com/datasheet-pdf/view/63673/HITACHI/HD44780.html](https://pdf1.alldatasheet.com/datasheet-pdf/view/63673/HITACHI/HD44780.html) - Datasheet del módulo de comunicación I2C de la pantalla.
* [https://embeddedexpert.io/?p=655](https://embeddedexpert.io/?p=655) - Información sobre como posicionar el cursor entre otras cosas.
