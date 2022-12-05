# Entidad DISP_CTRL - Control de los displays #
Esta entidad es la entidad encargada de representar toda la información necesaria en los displays. Para ello, recibe los datos de interés de otras entidades en formato binario sin signo. Posteriormente, debe convertir los datos a BCD para poder representarlos en los displays. Adicionalmente, debe controlar que los displays se vayan encendiendo de uno en uno con la cifra correspondiente. Para hacer todo esto, esta entidad está dividida a su vez en entidades que realizan tareas de menor complejidad.

## Generic ##
`generic`

          speed_width : positive := 4;    -- Número de bits de los datos de velocidad
          incl_width  : positive := 4;    -- Número de bits de los datos de inclinación
          time_width  : positive := 13;   -- Número de bits de los datos de tiempos
          digits      : positive := 8     -- Número de dígitos de la placa

## Ports ##
### Entradas ###
           SPEED        : in STD_LOGIC_VECTOR (speed_width-1 downto 0); -- Dato de velocidad (0 a 16)
           INCL         : in STD_LOGIC_VECTOR (incl_width-1 downto 0);  -- Dato de inclinación (0 a 16)
           TIME_DATA    : in STD_LOGIC_VECTOR (time_width-1 downto 0);  -- Dato de tiempo (en segundos)
           CLK          : in STD_LOGIC);    -- Señal de reloj

* SPEED: dato de entrada de la velocidad. Se transmite como un dato en binario sin signo.
* INCL: dato de entrada de la inclinación. Se transmite como un dato en binario sin signo.
* TIME_DATA: dato de entrada del tiempo transcurrido/restante en segundos.
* CLK: reloj

### Salidas ###
           DISP_SEL     : out STD_LOGIC_VECTOR (digits-1 downto 0);     -- Selección del dígito
           DISP_DATA    : out STD_LOGIC_VECTOR (6 downto 0);            -- 7 segmentos

* DISP_SEL: salida de selección del dígito. Irá rotando para encender cada vez un dígito.
* DISP_DATA: salida para el control de los 7 segmentos.

## Arquitectura ##
### Entidades empleadas ###
* Multiplexor: permite seleccionar los datos que recibe el decodificador de BCD a 7 segmentos. [Documentación sobre la entidad MUX (Multiplexor)](https://github.com/Adriang2211/Trabajo-SED-VHDL/wiki/Multiplexor)
* Divisor de frecuencia: permite utilizar una frecuencia más baja que la del reloj de la placa para el control de los displays de 7 segmentos. [Documentación sobre la entidad FREQ_DIV (Divisor de frecuencia)](https://github.com/Adriang2211/Trabajo-SED-VHDL/wiki/FREQ_DIV-Entity)