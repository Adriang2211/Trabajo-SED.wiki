# Entidad #
Se trata de un multiplexor con 8 entradas y 1 salida. Es una entidad puramente combinacional y por ello no es necesario que disponga ni de RESET ni de señal de reloj. Se encarga de elegir qué entra al decodificador de BCD a 7 segmentos.

## Generic ##

            width   : positive := 3

Permite seleccionar el ancho de las entradas y por lo tanto de la salida también.

## Ports ##
### Entradas ###

            DATA_IN1    : in STD_LOGIC_VECTOR (width-1 downto 0);
            DATA_IN2    : in std_logic_vector (width-1 downto 0);
            DATA_IN3    : in STD_LOGIC_VECTOR (width-1 downto 0);
            DATA_IN4    : in std_logic_vector (width-1 downto 0);
            DATA_IN5    : in STD_LOGIC_VECTOR (width-1 downto 0);
            DATA_IN6    : in std_logic_vector (width-1 downto 0);
            DATA_IN7    : in STD_LOGIC_VECTOR (width-1 downto 0);
            DATA_IN8    : in std_logic_vector (width-1 downto 0);
            SEL         : in std_logic_vector (2 downto 0)

Hay 8 entradas de datos del ancho que se indique en el genérico destinado a tal fin. Además hay una entrada de selección de 3 bits, para poder seleccionar entre las 8 entradas.

### Salidas ###

            OUTPUT      : out STD_LOGIC_vector(width-1 downto 0);

# Arquitectura #
Se ha implementado una arquitectura de tipo DATAFLOW con un único with - select.

`with SEL select`

        OUTPUT  <=  DATA_IN1 when "000",
                    DATA_IN2 when "001",
                    DATA_IN3 when "010",
                    DATA_IN4 when "011",
                    DATA_IN5 when "100",
                    DATA_IN6 when "101",
                    DATA_IN7 when "110",
                    DATA_IN8 when "111",
                    (others => '0') when others;

