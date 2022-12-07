# MODOS Entity #
Esta entidad es la encargada de controlar el funcionamiento de los niveles de velocidad e inclinación. Para ello, determina cuales son las entradas de interés en cada caso y trabaja con la entidad INCREMENT para obtener las salidas deseadas.

## Generic ##
        speed_width : positive := 4;
        incl_width  : positive := 4;
        conversion_speed : positive := 1;
        conversion_incl : positive := 1;
        max : positive := 15

## Ports ##
### Entradas ###
        SPEED_UP   : in  STD_LOGIC; -- Boton para subir de nivel de velocidad
        SPEED_DOWN : in  STD_LOGIC; -- Boton para bajar de nivel de velocidad
        INCL_UP    : in  STD_LOGIC; -- Boton para subir de nivel de inclinacion
        INCL_DOWN  : in  STD_LOGIC; -- Boton para bajar de nivel de inclinacion
        CLK        : in  STD_LOGIC; -- Señal de reloj
        RESET      : in  STD_LOGIC; -- Reset asincrono
        ENABLE     : in  STD_LOGIC; -- Chip enable

### Salidas ###
        SPEED      : out UNSIGNED (speed_width-1 downto 0); -- Control del motor de velocidad 
        INCL       : out UNSIGNED (incl_width-1 downto 0) -- Control del motor de inclinacion 

## Arquitectura ##

### Entidades empleadas ###
* Incrementados (INCREMENT)