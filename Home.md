# Introducción #
El proyecto elegido es una cinta de correr.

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