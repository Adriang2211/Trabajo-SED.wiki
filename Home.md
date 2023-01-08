# Introducción VHDL #
El proyecto elegido para implementar con FPGA programando en VHDL es una cinta de correr.

Tendrá las siguientes funcionalidades:

* Configuración de una cuenta atrás de tiempo (modo cuenta hacia abajo y el tiempo)

* Cuenta hacia arriba de tiempo

* Configuración de velocidad

* Configuración de inclinación

Todo ello se haría con la siguiente interfaz de usuario, que se representa simbólicamente en la siguiente imagen:
![Interfaz de usuario con botones](https://github.com/Adriang2211/Trabajo-SED-VHDL/blob/main/IMG_WIKI/Interfaz%20usuario%20con%20botones.png)

# Resumen de algunos puntos clave #

## Máquina de estados ##
Es la entidad que coordina el funcionamiento del sistema, activando y desactivando otras entidades y haciendo que en cada momento las entradas tengan distintas funcionalidades, puesto que el número de botones utilizados como entradas es limitado. El diagrama de estados es el siguiente:

![](https://github.com/Adriang2211/Trabajo-SED-VHDL/blob/main/IMG_WIKI/M%C3%A1quina%20de%20estados%20-%20sin%20salidas.jpg)

Esta información y más se puede consultar en la página de la [FSM entity](https://github.com/Adriang2211/Trabajo-SED-VHDL/wiki/FSM-Entity)

## Entidad top ##
Es la entidad que conecta una serie de entidades en las que se divide el proyecto. Se muestra el siguiente diagrama a modo de esquema resumido:

![](https://github.com/Adriang2211/Trabajo-SED-VHDL/blob/main/IMG_WIKI/Esquema%20entidad%20top.jpg)

Más información en la página [Top Entity](https://github.com/Adriang2211/Trabajo-SED-VHDL/wiki/Top-Entity)

## División del proyecto ##
El proyecto cuenta con cuatro grandes áreas diferenciadas:
* Máquina de estados (FSM)
* Control del tiempo (CRONO)
* Control del modo, es decir, velocidad e inclinación (MODOS)
* Control de los displays (DISP_CTRL)

En un primer momento se establecen las entradas y salidas que la entidad top debe tener y posteriormente se hace lo propio con las entidades anteriores. Estas entidades realizan tareas que todavía son relativamente complejas por lo que se subdividen a su vez en entidades más pequeñas. Algunas de esas entidades son comunes a varias de las cuatro entidades arriba mencionadas (por ejemplo la entidad `INCREMENTO`), pero en líneas generales se pueden desarrollar y probar de forma independiente.

# Introducción micros #
El proyecto elegido para implementar con el microcontrolador STM32F411 es un sistema de riego.
![image](https://user-images.githubusercontent.com/61050000/210877468-76156141-d892-4064-9110-5a358e4ea5d1.png)


## Funciones básicas del proyecto ##
Estas son las funciones básicas del proyecto que se prevé implementar, sin perjuicio de que se pudieran añadir algunas de las funcionalidades adicionales contempladas más abajo.
* Medir la humedad de una maceta para decidir si la planta necesita riego
* Programar un riego a una hora del día determinada
* Permitir un riego manual
* Medir el nivel de agua del depósito
* Uso de una bomba de agua para el riego
* Mostrar la información de interés en una pantalla LCD comunicada con la placa mediante protocolo I2C
* Configurar la hora actual y programar las horas a las que se quiere que se riegue la planta, independientemente de la información de los sensores.

## Requisitos mínimos del proyecto ##
* Utilización de entradas y salidas: se emplea el pulsador de la placa, un display, un relé para el control de la bomba de agua y los sensores de humedad y nivel del agua.
* Se utilizan interrupciones asociadas a dos temporizadores y al pulsador.
* Temporizadores: se utilizan dos temporizadores que controlan el ritmo al que se refresca la pantalla, al que se guardan los datos de humedad para el cálculo de la media y también para el control del tiempo que permanece regando el sistema. En concreto son un temporizador básico para las dos primeras tareas indicadas y un temporizador de tipo "output compare" para el control del relé.
* Uso de convertidor analógico digital para la lectura de los sensores de humedad del suelo y de nivel del depósito de agua.

## Otras características no incluidas en los requisitos mínimos
* Uso de DMA para pasar los datos leídos de los sensores a la memoria y poder trabajar con ellos en el resto del programa.
* Uso del protocolo de comunicación serie I2C para la conexión de una pantalla LCD de 16 columnas y 2 filas.
* Uso de sensores de humedad del suelo / nivel de agua.
* Uso de un relé para el control de una regleta de enchufes de 220V AC a la que se conecta la bomba de agua.
* Uso de una bomba de agua alimentada con corriente alterna a 220V.
* Se ha construido la maqueta completa y se han grabado videos documentando el funcionamiento