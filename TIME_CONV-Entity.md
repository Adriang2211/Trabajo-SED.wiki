# Convertidor de segundos a minutos y segundos (TIME_CONV) #
## Generic ##
 input_width : positive := 13
Ancho del tiempo de entrada. Por defecto es de 13 bits, porque permite representar hasta el equivalente a 99 minutos en segundos, que es el máximo tiempo que se puede representar con los displays de 7 segmentos disponibles en la placa.

## Port ##
### Entradas ###
      DATA_IN     : in std_logic_vector(input_width-1 downto 0); --Entrada de datos
      CLK         : in std_logic; --Entrada de reloj

`DATA_IN` es la entrada en segundos, procedentes de la entidad CRONOS.
### Salidas ###
      MIN         : out std_logic_vector(6 downto 0); --Salida en minutos
      SEC         : out std_logic_vector(6 downto 0) -- Salida en segundos

Salidas en minutos y segundos. Se emplea un ancho de 7 bits que es el que permite representar hasta 128 en decimal. Esto es porque para los displays no se va a poder emplear un ancho mayor.