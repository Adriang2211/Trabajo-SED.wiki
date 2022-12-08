# Entidad CRONO #
## Generic ##
        in_time_width : positive := 7; -- Ancho para minutos
        out_time_width : positive := 13;
        divide: positive:= 100000000;-- Ancho para segundos
        conversion: positive:=30;
        max_time: positive:=5940
## Ports ##
       
      
### Entradas ###
        UP_INC:in  STD_LOGIC;
        DOWN_INC:in  STD_LOGIC;
        UP_NDOWN : in  STD_LOGIC; -- Habilitar cuenta hacia arriba o hacia abajo (salida negada)
        CE       : in  STD_LOGIC; -- Count enable
        CLK      : in  STD_LOGIC; -- Señal de reloj
        RESET    : in  STD_LOGIC; -- Reset asincrono
        ENABLE   : in  STD_LOGIC; -- Chip enable en la configuracion 
        LOAD_ENABLE:  IN STD_LOGIC; -- WHEN '1' LOAD 
### Salidas ###
        TIMES     : out UNSIGNED (out_time_width-1 downto 0); -- Salda del cronometro en segundos
        LOAD_OUT: out unsigned (in_time_width-1 downto 0); -- Carga asíncrona
        ENDING: out std_logic  