# Entidad de selección del dígito (DIG_SEL) #
Para poder controlar todos los displays de 7 segmentos se debe ir iluminando uno cada vez (puesto que el control de cada uno de los segmentos es común para los 8 displays de la placa). Con el fin de ir seleccionando cada uno de los displays y la información que le debe llegar a cada uno (mediante un multiplexor) se utiliza esta entidad.

## Generic ##

        DIGITS  : positive := 8;
        DIGITS_RANGE    : positive := 3

* `DIGITS` indica el número de displays, 8 en el caso de la placa utilizada en este proyecto.
* `DIGITS_RANGE` indica el número de bits que son necesarios para codificar el número de displays, en este caso 3 bits, que permite codificar valores de 0 a 7 (8 en total).

## Ports ##
### Entradas ###

        CLK      : in std_logic;
        RESET    : in std_logic;
        
### Salidas ###

        UINT_SEL : out std_logic_vector (DIGITS_RANGE-1 downto 0);
        BIN_SEL  : out std_logic_vector (DIGITS-1 downto 0)

* `UINT_SEL` es la salida en binario, para que pueda ser utilizada por un multiplexor como entrada de selección.
* `BIN_SEL` es la salida para seleccionar cada uno de los displays de 7 segmentos.

## Arquitectura ##
El funcionamiento es relativamente parecido al del [divisor de frecuencia](https://github.com/Adriang2211/Trabajo-SED-VHDL/wiki/FREQ_DIV-Entity#arquitectura), con la diferencia de que esta vez la salida es el contador interno que el divisor de frecuencia utilizaba.
Se crea un contador interno que va aumentando en una unidad en cada ciclo de reloj. El valor de ese contador representa el dígito que está seleccionado en cada momento.

Una de las salidas de la entidad - la que se conectará a la entrada de selección del multiplexor - es directamente la salida del contador codificada en binario.

Por otra parte se debe escribir la salida en binario, para lo cual hay que implementar un decodificador que active una de las ocho líneas que controlan los terminales comunes de los displays. Aunque podría hacerse en una entidad separada, dada la sencillez e inmediatez del código se implementa directamente aquí mediante un proceso:

    asignacion_salida: process (CLK)
        begin
            BIN_SEL <= (others => '0');
            BIN_SEL(contador) <= '1';
        end process;
