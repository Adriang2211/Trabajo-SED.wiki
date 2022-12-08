![Esquema simplificado de la entidad top](https://github.com/Adriang2211/Trabajo-SED-VHDL/blob/main/IMG_WIKI/Esquema%20entidad%20top.jpg)

Para seguir una estructura de disemo Top-Bottom, se crea una entidad global de arquitectura estructural cuyo funcionamiento se base en los diferentes componentes que la forman
## Entidad
### Variables
` generic`

        button_width    : positive := 4;      
        speed_width     : positive := 4;      
        incl_width      : positive := 4;      
        digits          : positive := 8     

    
* button_width: indica el ancho del vector de botones, es decir, el número de botones que se va a utilizae

* speed_width: ancho de la señal que simula la salida de comunicación con el motor de velocidad , en nuestro caso, el número que se va a mostrar en el bcd
* incl_width: ancho de la señal que simula la salida de comunicación con el motor de inclinación, en nuestro caso, el número que se va a mostrar en el bcd
* digits: Numero de displays de 7 segmentos de la placa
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