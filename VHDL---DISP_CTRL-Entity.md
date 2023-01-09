# Entidad DISP_CTRL - Control de los displays #
Esta entidad es la entidad encargada de representar toda la información necesaria en los displays. Para ello, recibe los datos de interés de otras entidades en formato binario sin signo. Posteriormente, debe convertir los datos a BCD para poder representarlos en los displays. Adicionalmente, debe controlar que los displays se vayan encendiendo de uno en uno con la cifra correspondiente. Para hacer todo esto, esta entidad está dividida a su vez en entidades que realizan tareas de menor complejidad.

Aunque en la placa empleada para la implementación del proyecto todos los displays se encuentran juntos, en la realidad la representación de cara al usuario sería algo de la siguiente forma, como ya se adelantaba en la introducción del proyecto. No obstante, el orden de los displays es el mismo que en la imagen y el funcionamiento sería análogo.

![Interfaz usuario sin  botones - solo displays](https://github.com/Adriang2211/Trabajo-SED-VHDL/blob/main/IMG_WIKI/Interfaz%20usuario.png)


## Generic ##
          speed_width : positive := 4;    -- Número de bits de los datos de velocidad
          incl_width  : positive := 4;    -- Número de bits de los datos de inclinación
          time_width  : positive := 13;   -- Número de bits de los datos de tiempos
          digits      : positive := 8     -- Número de dígitos de la placa
          digits_range : positive := 3    -- Rango para la expresion del numero de digitos de la placa en binario

## Ports ##
### Entradas ###
           SPEED        : in STD_LOGIC_VECTOR (speed_width-1 downto 0); -- Dato de velocidad (0 a 16)
           INCL         : in STD_LOGIC_VECTOR (incl_width-1 downto 0);  -- Dato de inclinación (0 a 16)
           TIME_DATA    : in STD_LOGIC_VECTOR (time_width-1 downto 0);  -- Dato de tiempo (en segundos)
           CLK          : in STD_LOGIC);    -- Señal de reloj
           RESET        : in std_logic;                                -- Señal de RESET asincrono

* SPEED: dato de entrada de la velocidad. Se transmite como un dato en binario sin signo.
* INCL: dato de entrada de la inclinación. Se transmite como un dato en binario sin signo.
* TIME_DATA: dato de entrada del tiempo transcurrido/restante en segundos.
* CLK: reloj
* RESET: RESET asíncrono

### Salidas ###
           DISP_SEL     : out STD_LOGIC_VECTOR (digits-1 downto 0);     -- Selección del dígito
           DISP_DATA    : out STD_LOGIC_VECTOR (6 downto 0);            -- 7 segmentos

* DISP_SEL: salida de selección del dígito. Irá rotando para encender cada vez un dígito.
* DISP_DATA: salida para el control de los 7 segmentos.

## Arquitectura ##
### Funcionamiento general de la arquitectura ###
La entidad DISP_CTRL es una entidad que une una serie de entidades que son las que realizan cada una de las tareas. Es por ello que se emplea una arquitectura estructural.

Por una parte es necesario convertir los datos recibidos a valores de una sola cifra y a BCD. Para ello se emplea la entidad DEC2BCD (Decimal a BCD), que recibe números codificados en binario de hasta dos cifras obteniendo una cifra por separado en cada una de las salidas. Estas salidas en BCD ya pueden ser interpretadas posteriormente por el decodificador de BCD a 7 segmentos.

Nótese que se ha hablado de que los datos recibidos son minutos y segundos, pero la entrada de esta entidad DISP_CTRL es el tiempo en segundos. Para ello se ha creado una entidad (TIME_CONV) que convierte los segundos a minutos y segundos.

Todo esto permite hacer llegar a los displays la información necesaria para el control de los 7 segmentos. Sin embargo como solo se puede controlar un display de 7 segmentos cada vez, hay que añadir una entidad que tiene una doble funcionalidad: por un lado permite elegir cuál de los displays está encendido en cada momento y por otra parte selecciona que datos llegan al decodificador de BCD a 7 segmentos. De esta forma se puede utilizar un único decodificador en lugar de que cada uno de los dígitos tenga asociado uno.

Para lo anterior, la frecuencia de funcionamiento puede ser mucho menor de 100MHz, puesto que el ojo humano a partir de unas decenas de hercios no va a percibir que los displays no están encendidos todo el tiempo y que se van encendiendo de uno en uno. Para utilizar una frecuencia menor se emplea un divisor de frecuencia.


### Entidades empleadas ###
Señales:

`    signal dig_sel2decod_and_mux    : std_logic_vector (digits_range-1 downto 0);`

    `signal mux2dcdr         : std_logic_vector(3 downto 0); --Ancho fijo puesto que es BCD siempre`

    `signal internal_clk     : std_logic;`

    `signal speed7b  : std_logic_vector(6 downto 0);`

    `signal incl7b   : std_logic_vector(6 downto 0);`

    `signal data1    : std_logic_vector(3 downto 0);`

    `signal data2    : std_logic_vector(3 downto 0);`

    `signal data3    : std_logic_vector(3 downto 0);`

    `signal data4    : std_logic_vector(3 downto 0);`

    `signal data5    : std_logic_vector(3 downto 0);`

    `signal data6    : std_logic_vector(3 downto 0);`

    `signal data7    : std_logic_vector(3 downto 0);`

    `signal data8    : std_logic_vector(3 downto 0);`

    `signal minutos  : std_logic_vector(6 downto 0);`

    `signal segundos : std_logic_vector(6 downto 0);`


* TIME_CONV (convertidor de tiempo): separa el tiempo (que se trabaja en segundos) en los minutos y segundos correspondientes (formato de reloj).

`    conversor_tiempo    : TIME_CONV`

        Generic map(
            input_width => time_width
            )
        Port map(
            DATA_IN => TIME_DATA,
            CLK => CLK,
            MIN => minutos,
            SEC => segundos
            );
            

* DEC2BCD (Convertidor de binario a decenas y unidades): separa los números en decenas y unidades (tanto los niveles de velocidad e inclinación como el tiempo) para mostrar cada dígito en un display.

`speed_BCD_conversion : DEC2BCD Port map(`

        DATA_IN => speed7b,
        CLK => CLK,
        BCD1 => data1, --Decenas
        BCD2 => data2 --Unidades
        );

`incl_BCD_conversion : DEC2BCD Port map(`

        DATA_IN => incl7b,
        CLK => CLK,
        BCD1 => data3, --Decenas
        BCD2 => data4 --Unidades
        );

`minutes_BCD_conversion  : DEC2BCD Port map(`

        DATA_IN => minutos,
        CLK => CLK,
        BCD1 => data5, --Decenas
        BCD2 => data6 --Unidades
        );
        
`seconds_BCD_conversion  : DEC2BCD Port map(`

        DATA_IN => segundos,
        CLK => CLK,
        BCD1 => data7, --Decenas
        BCD2 => data8 --Unidades
        );

* DIV_FREC (divisor de frecuencia): permite utilizar una frecuencia más baja que la del reloj de la placa para el control de los displays de 7 segmentos.

`divisor_de_frecuencia : FREQ_DIV `
        
        Generic map(
        DIVIDE => 10000 -- Este valor se ha cambiado a 2 para el TESTBENCH
        )
        Port map(
            CLK_IN => CLK,
            RESET => RESET,
            CLK_OUT => internal_clk  
        );

* DIG_SEL (selector de dígitos): selecciona un dígito cada vez.

`selector_de_digito : DIG_SEL Port map(`

        CLK => internal_clk,
        RESET => RESET,
        UINT_SEL => dig_sel2decod_and_mux,
        BIN_SEL =>  disp_sel
        );


* MUX (multiplexor): permite seleccionar los datos que recibe el decodificador de BCD a 7 segmentos, es decir, determina qué dato va en cada display. 

`multiplexor : MUX Port Map(`

        DATA_IN1 => data1,
        DATA_IN2 => data2,
        DATA_IN3 => data3,
        DATA_IN4 => data4,
        DATA_IN5 => data5,
        DATA_IN6 => data6,
        DATA_IN7 => data7,
        DATA_IN8 => data8,
        SEL => dig_sel2decod_and_mux,
        OUTPUT => mux2dcdr
        );


* DCDR7SEG (Decodificador de BCD a 7 segmentos): manejo de los displays (según el número que se quiere representar, se activan unos segmentos u otros).

  `  decod7seg : DCDR7SEG Port map(`

        code => mux2dcdr,
        led => DISP_DATA
        );


![image](https://user-images.githubusercontent.com/60939695/211402961-5f6c1ab5-439b-4162-8405-19acdbe77c3a.png)


## Displays en funcionamiento ##
En las siguientes imágenes a "cámara lenta" se puede apreciar como se van iluminando los displays de uno en uno gracias a la selección hecha por DISP_SEL. Mientras que se ilumina cada uno de los displays, en paralelo se introducen los datos adecuados en el decodificador de BCD a 7 segmentos gracias al multiplexor de 8 entradas.


![](https://github.com/Adriang2211/Trabajo-SED/blob/main/IMG_WIKI/Displays%20a%20camara%20lenta.png)
*Debido a la velocidad a la que cambian los displays (a pesar de que incluso se redujo para poder grabar el video) en algunas de las imágenes se ven dos displays encendidos a la vez. Es en cierto modo el efecto que se pretende conseguir de cara al ojo humano, haciendo que parezca que todos los displays están encendidos a la vez.

## Simulaciones ##
![image](https://user-images.githubusercontent.com/119267937/211196086-7995dcb5-b3e8-43fc-a8da-a1e7ac5fc95e.png)
Con el testbench se puede ver cómo mientras RESET = 0, ningún display se encuentra activo, por lo que no se va a ver nada en la pantalla.
Una vez RESET = 1:
- DISP_SEL va cambiando (11111110, 11111101, etc), activando (a nivel bajo) el display correspondiente en cada momento.
- DISP_DATA se encarga de encender los leds correspondientes al número que tiene que mostrar en el display activo.

![image](https://user-images.githubusercontent.com/119267937/211196161-627f5763-0701-48ae-8680-00f72d3d7ccd.png)
Así por ejemplo, cuando SPEED = 0101 (05), INCL = 0010 (02) y TIME_DATA = 0000000000000 (00:00):
- Cuando DISP_SEL = 11111110, en el display de la izquierda se activan los segmentos correspondientes a un 0 y cuando DISP_SEL = 11111101, en el display contiguo se activan los segmentos correspondientes a un 5. Mostrando de forma conjunta la velocidad 05. 
- De igual forma cuando DISP_SEL = 11111011, en el display de la izquierda se activan los segmentos correspondientes a un 0 y al activar DISP_SEL = 11110111, en el display contiguo se activan los segmentos correspondientes a un 2. Mostrando de forma conjunta la inclinación 02. 

Así se va actualizando y mostrando la información correspondiente en cada display y cuando llega a la derecha vuelve a empezar el ciclo.
De esta forma también se observa cómo cuando los valores de entrada cambian, pueden tardar un poco en actualizarse, o no hacerlo de izquierda a derecha, puesto que la selección de dígitos sigue su ciclo. Sin embargo, esto no supone ningún problema puesto que se hace a una frecuencia muy elevada, no siendo perceptible para el ojo humano.

*NOTA: el divisor de frecuencia ha sido reconfigurado para el test para poder apreciar los cambios en un menor tiempo. En realidad, la velocidad de actualización de los displays sería del orden de 1000 veces superior.