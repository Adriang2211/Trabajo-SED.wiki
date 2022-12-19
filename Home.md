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
*ESTA PÁGINA PRINCIPAL TODAVÍA ESTÁ EN PROCESO DE ELABORACIÓN. SE DESTACAN TAN SOLO ALGUNOS ASPECTOS PRINCIPALES DEL PROYECTO.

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

## Funciones básicas del proyecto ##
Estas son las funciones básicas del proyecto que se prevé implementar, sin perjuicio de que se pudieran añadir algunas de las funcionalidades adicionales contempladas más abajo.
* Medir la humedad de una maceta para decidir si la planta necesita riego.
* Medir el nivel de agua del depósito
* Uso de una bomba de agua para el riego
* Mostrar la información de interés en una pantalla LCD comunicada con la placa mediante protocolo I2C

## Funcionalidades adicionales que podrían implementarse ##
Otras funcionalidades que se podrían implementar en función del avance y necesidades del proyecto podrían ser:
* Medición de la temperatura (si se considerase de interés)
* Medición de la luminosidad ambiental (si se considerase de interés)
* Conexión por bluetooth con un dispositivo móvil.

## Requisitos mínimos del proyecto ##
Estas funcionalidades adicionales no afectan al desarrollo básico del proyecto y se pueden implementar con posterioridad. Las funcionalidades básicas del proyecto cumplen con los requisitos establecidos para el trabajo. A saber:
* Uso de convertidores A/D (El sensor de humedad y de nivel de agua es analógico, también lo serían las resistencias LDR y el termómetro si se utilizasen finalmente).
* Uso de comunicaciones serie (La pantalla se comunica por I2C. Si se utilizase bluetooth, la comunicación del módulo con la placa es UART).
* Uso de interrupciones: previsiblemente serían utilizadas con el botón que acciona el riego manual y con el temporizador al menos.
* Uso de temporizadores: regar transcurrido el tiempo deseado