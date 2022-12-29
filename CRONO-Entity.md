# Entidad CRONO #
La entidad Crono tiene como ibjetivo funcionar como un reloj que pueda realizar cuentas tanto ascendentes , hasta un máximo fijado por lo sparámetros genericos de su entidad o contar decreciendo el contador desde una carga asignada. La propia entidad , mediante el uso de componentes de otras entidades se encarga también del control de dicha configuración de carga.
## Generic ##
        in_time_width : positive := 7;
Este valor es el ancho de datos de entrada, es decir de la carga.

        out_time_width : positive := 13;
Este valor es el ancho de los datos de salida.

        divide: positive:= 100000000;

Este valor es el encargado de fihar el valor para el cual el componente FREQ_DIV generará un flanco positivo , a partir de la señal de reloj propia de la placa de 100MHz.

        conversion: positive:=30;

El valor conversion indica cuanto incrementará la carga por cada pulsación de entrada. Es decir, un pulso de boton de aumentar LOAD se reflejará internamente en la cuenta como la adición de 30 segundos.

        max_time: positive:=5940

Es el máximo tiempo del reloj.

## Ports ##
       
      
### Entradas ###
        UP_INC:in  STD_LOGIC;
        DOWN_INC:in  STD_LOGIC;
Estas dos entradas son las entradas para el componente que configurará la carga. Flancos positivos en estas dos señales implicarán un incremento un decremento de la carga.

        UP_NDOWN : in  STD_LOGIC; 
 Habilitar cuenta hacia arriba o hacia abajo (salida negada)

        CE       : in  STD_LOGIC; 
 Count enable

        CLK      : in  STD_LOGIC;
 Señal de reloj

        RESET    : in  STD_LOGIC; 
 Reset asincrono

        ENABLE   : in  STD_LOGIC; 
Chip enable en la configuracion 

        LOAD_ENABLE:  IN STD_LOGIC; 
WHEN '1' LOAD 
### Salidas ###
        TIMES     : out UNSIGNED (out_time_width-1 downto 0);
Salida del cronometro en segundos.

        LOAD_OUT: out unsigned (in_time_width-1 downto 0);
 Carga asíncrona.

        ENDING: out std_logic  
Flag de finalización de la cuenta, utilizado en la entidad de la máquina de estados

## Arquitectura