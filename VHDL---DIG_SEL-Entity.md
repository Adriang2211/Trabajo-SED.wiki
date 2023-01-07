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

Por una parte se debe escribir la salida en binario, para lo cual hay que implementar un decodificador que active una de las ocho líneas que controlan los terminales comunes de los displays. Aunque podría hacerse en una entidad separada, dada la sencillez e inmediatez del código se implementa directamente aquí mediante un proceso:


    signal contador : integer := 0; -- Señal auxiliar

    process(CLK)
    begin
        if (RESET = '0') then
            contador <= 0;
        elsif rising_edge(CLK) then
            contador <= contador + 1; -- Cada vez se va a selecionar un display (del 0 al 7)
            if (contador >= DIGITS-1) then
                contador <= 0;
            end if;
        end if;
    end process;

    asignacion_salida: process (CLK)
    begin
        if Reset='0' then
            BIN_SEL <= (others => '1');
            UINT_SEL <= (others=> '1');   
        elsif rising_edge (CLK) then
            BIN_SEL <= (others => '1');
            BIN_SEL(contador) <= '0'; -- Se pone a 0 el bit correspondiente al display seleccionado y los demas a 1
            UINT_SEL <= std_logic_vector(to_unsigned(contador, DIGITS_RANGE)); -- Se convierte ese valor a bianrio
            end if;
        end process;

Por otra parte como se puede observar se ha implementado también en el mismo proceso la asignación de la salida para la selección en el multiplexor, que es directamente el valor del contador convertido a `std_logic_vector`. 
También, como puede observarse cuando RESET se encuentra activo se ponen todas las salidas a 1 para que no se encienda ningún display. La salida para la selección del canal mediante el multiplexor (`UINT_SEL`) se pone toda a 1, lo que implica escoger un canal en el multiplexor, pero esto de cara al usuario es irrelevante porque al estar apagados los displays no se verá la información seleccionada.

## Funcionamiento de la selección de dígitos ##
![](https://github.com/Adriang2211/Trabajo-SED/blob/main/IMG_WIKI/Displays%20a%20camara%20lenta.png)
Se muestra como se van seleccionando los displays de uno en uno. (En algunas de las imágenes aparecen dos iluminados por la velocidad a la que cambian. Este de hecho es el efecto que se quiere conseguir de cara al ojo humano).

## Simulaciones ##
![image](https://user-images.githubusercontent.com/119267937/211174174-5d550ba8-f835-4472-ad3e-770f0c3442f2.png)
Gracias al testbench se puede comprobar como cuando RESET = 0, no se encuentra ningún display seleccionado, por lo que UINT_SEL = 7 y BIN_SEL = ff.
Sin embargo, una vez RESET = 1, a cada flanco ascendente del reloj se va seleccionando un display, empezando por 0 (en binario fe, puesto que se trata del primer display), hasta llegar al 7 (en binario 7f), desde donde vuelve otra vez a 0, empezando el ciclo de nuevo.
