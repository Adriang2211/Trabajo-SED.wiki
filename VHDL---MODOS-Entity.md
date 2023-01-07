# MODOS Entity #
Esta entidad es la encargada de controlar el funcionamiento de los niveles de velocidad e inclinación. Para ello, determina cuales son las entradas de interés en cada caso y trabaja con la entidad INCREMENT para obtener las salidas deseadas.

## Generic ##
        speed_width : positive := 4; -- Número de bits de los datos de salida de velocidad
        incl_width  : positive := 4; -- Número de bits de los datos de salida de inclinación
        conversion_speed : positive := 1; -- Relación entre el nivel de velocidad y su correspondencia en km/h
        conversion_incl : positive := 1; -- Relación entre el nivel de inclinación y su correspondencia en grados
        max : positive := 15 -- Nivel máximo a alcanzar para no sufrir un overflow

## Ports ##
### Entradas ###
        SPEED_UP   : in  STD_LOGIC; -- Botón para subir de nivel de velocidad
        SPEED_DOWN : in  STD_LOGIC; -- Botón para bajar de nivel de velocidad
        INCL_UP    : in  STD_LOGIC; -- Botón para subir de nivel de inclinación
        INCL_DOWN  : in  STD_LOGIC; -- Botón para bajar de nivel de inclinación
        CLK        : in  STD_LOGIC; -- Señal de reloj
        RESET      : in  STD_LOGIC; -- Reset asíncrono
        ENABLE     : in  STD_LOGIC; -- Chip enable

### Salidas ###
        SPEED      : out STD_LOGIC_VECTOR (speed_width-1 downto 0); -- Control del motor de velocidad 
        INCL       : out STD_LOGIC_VECTOR (incl_width-1 downto 0); -- Control del motor de inclinacion 
        SPEED_DATA : out STD_LOGIC_VECTOR (speed_width-1 downto 0); -- Nivel de velocidad activo (dato para mostrar en pantalla)
        INCL_DATA  : out STD_LOGIC_VECTOR (incl_width-1 downto 0) -- Nivel de inclinación activo (dato para mostrar en pantalla)

## Arquitectura ##

### Entidades empleadas ###
* Incrementador (INCREMENT) : permite realizar el aumento y decremento de los niveles según los botones que se pulsen con un contador. Se controla el máximo y el mínimo y devuelve los niveles correspondientes en cada momento (realizando la conversión que fuera necesaria). 

