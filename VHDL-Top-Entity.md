![Esquema simplificado de la entidad top](https://github.com/Adriang2211/Trabajo-SED-VHDL/blob/main/IMG_WIKI/Esquema%20entidad%20top.jpg)

Para seguir una estructura de diseño Top-Bottom, se crea una entidad global de arquitectura estructural cuyo funcionamiento se base en los diferentes componentes que la forman.

## Entidad
### Generic

        button_width     : positive := 4;      -- Numero de botones
        speed_width      : positive := 4;      -- Bits para la comunicacion con el motor (número que se va a mostrar en el bcd)
        incl_width       : positive := 4;      -- Bits para la comunicacion con el motor (número que se va a mostrar en el bcd)
        digits           : positive := 8;      -- Numero de displays de 7 segmentos de la placa
        digits_range     : positive := 3;
        in_time_width    : positive := 13; -- Ancho para segundos de carga
        out_time_width   : positive := 13;
        divide           : positive:= 100000000;-- Ancho para segundos
        conversion       : positive:=30;
        max_time         : positive:=5940; --El valor corresponde a 99 Minutos, valor maximo mostrable
        conversion_speed : positive := 1;
        conversion_incl  : positive := 1;
        max : positive   := 15  


### Entradas
       BUTTONS     : in std_logic_vector(button_width-1 downto 0);     --Botones de la placa
       RESET       : in std_logic;                                     -- RESET de todo el sistema, asincrono
       CLK         : in std_logic;                                     -- Reloj
       START       : in std_logic;                                     -- Para que la cinta comience a funcionar 

### Salidas
        SPEED       : out std_logic_vector (speed_width - 1 downto 0);  -- Al control del motor de velocidad
        INCL        : out std_logic_vector (incl_width - 1 downto 0);   -- Al control del motor de inclinacion
        BCD_DATA    : out std_logic_vector (7 downto 0);                -- Salida datos a los displays
        BDC_SEL     : out std_logic_vector (digits - 1 downto 0)        -- Seleccion del digito
        leds        : out std_logic_vector(6 downto 0)

## Arquitectura
En esta entidad se llaman y asocian todas las entidades más sencillas, por lo que en la arquitectura de tipo estructural se crean componentes para las siguientes entidades:
* SYNCHRNZR
* EDGEDTCTR
* FSM
* MUX2A1
* CRONO
* MODOS
* DISP_CTRL   

