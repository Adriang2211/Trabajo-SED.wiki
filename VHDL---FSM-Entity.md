# Entidad FSM - Máquina de estados finita #
Es la máquina de estados que coordina el funcionamiento del sistema.

![Esquema sin salidas de la máquina de estados](https://github.com/Adriang2211/Trabajo-SED-VHDL/blob/main/IMG_WIKI/M%C3%A1quina%20de%20estados%20-%20sin%20salidas.jpg)

## Ports ##
### Entradas ###

        TIME_FIN       : in  STD_LOGIC; -- Se ha acabado el tiempo
        START          : in  STD_LOGIC; -- Switch para pasar a funcionamiento
        BUTTON_CONFIG  : in  STD_LOGIC; -- Boton para pasar a configuracion y ready
        BUTTON_BACK    : in  STD_LOGIC; -- Boton para volver a la configuracion
        BUTTON_UP      : in  STD_LOGIC; -- Boton para seleccionar cuenta hacia arriba
        BUTTON_DOWN    : in  STD_LOGIC; -- Boton para seleccionar cuenta hacia abajo
        RESET          : in  STD_LOGIC; -- Reset asincrono
        CLK            : in  STD_LOGIC; -- Señal de reloj


### Salidas ###
        UP_NDOWN       : out STD_LOGIC; -- Habilitar cuenta hacia arriba o hacia abajo (salida negada)
        EN_MODOS       : out STD_LOGIC; -- Habilitar configuracion de velocidad e inclinacion
        LOAD_EN_TIME   : out STD_LOGIC; -- Habilitar configuracion de tiempo   
        COUNT_EN_TIME  : out STD_LOGIC; -- Habilitar la cuenta
        CRONO_EN_TIME  : out STD_LOGIC; -- Habilitar CRONO
        MUX_SEL        : out STD_LOGIC;-- Seleccionar o que se visualiza en los displays  
        leds           : out std_logic_vector(6 downto 0)

## Arquitectura y funcionamiento ##

Los estados que forman parte de esta máquina de estados son los siguientes:
* Reposo: la máquina acaba de encenderse o resetearse. Desde este estado se pasa a la configuración pulsando el botón derecho.
* Configuración: en este estado el usuario debe configurar mediante dos botones el tiempo que desea que funcione la cinta de correr. Existen dos posibilidades para pasar de este estado a los siguientes: que se haya configurado un tiempo mayor que cero o que no se haya configurado ningún tiempo. Si no se ha configurado ningún tiempo, se pasa al estado de cuenta hacia arriba. Si se ha configurado algún tiempo entonces será una cuenta atrás. Sea como sea, se pasa a los respectivos estados READY de cada modo de funcionameinto.
* Listo (Ready): el sistema está configurado y listo para comenzar a funcionar cuando se pulse START.
* Funcionando: como se ha mencionado anteriormente, puede estar funcionando con una cuenta atrás de tiempo o con una cuenta hacia arriba. En ambos casos, mientras la máquina está en este estado, se puede configurar la velocidad de la cinta y su inclinación. En cualquier momento deja de funcionar si se desactiva START.

La máquina de estados es la encargada de ir haciendo funcionar unas entidades u otras, de manera que en función del estado en el que se encuentre, el funcionamiento del sistema es completamente distinto (por ejemplo: los botones realizan distintas acciones en función del contexto).