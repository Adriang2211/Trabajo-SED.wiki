# Divisor de frecuencia #
Para el uso de los displays no se va a utilizar una frecuencia de 100MHz como tiene el reloj de la placa. Es más conveniente utilizar frecuencias mucho más bajas, que no llegan ni a los kHz. Por ello se crea esta entidad, para que esa parte del sistema utilice un reloj mucho más lento. Para poder ajustar posteriormente la frecuencia de reloj a lo que se quiera se ha implementado de forma que se puede alterar dicho valor cambiando el valor del genérico.

Debe tenerse en cuenta que el número de señales de reloj que pueden utilizarse en la placa es limitado. En este proyecto por lo tanto, se limitará su uso al funcionamiento como señal de reloj de los displays y el decodificador de BDC a 7 segmentos asociado a ellos, funcionando el resto de la placa a la frecuencia de reloj original de la placa.
## Generic ##
`DIVIDE : integer := 10;` : indica el factor por el que se divide la frecuencia del reloj de entrada, que habitualmente será el reloj de la placa, de 100MHz. El valor por defecto es 10, de manera que la frecuencia de salida sería de 10MHz.
## Ports ##
`CLK_IN : in std_logic;` : señal de reloj de entrada, habitualmente el de la placa, de 100MHz.

`CLK_OUT : out std_logic;` : señal de reloj de salida.

`RESET : std_logic;` : señal de reset. Aunque en teoría no es necesario, se añade por si ocurriese algún fallo completamente ajeno al funcionamiento del programa, como que por interferencias, el valor del contador que internamente utiliza la entidad pasase a tener un número negativo.

## Arquitectura ##
Consiste en un contador cuyo valor se incrementa en una unidad en cada ciclo del reloj de entrada. Cuando el contador alcanza el valor especificado por el genérico "DIVIDE" la salida vale 1 durante un ciclo. La señal de reloj generada por lo tanto no es cuadrada, es rectangular, pero esto no tiene mayores consecuencias de cara a su uso como señal de reloj para otras entidades.

    process (CLK_IN, RESET)
    begin
        CLK_OUT <= '0';
        if (RESET = '0') then
            counter <= 0;
        elsif (rising_edge(CLK_IN)) then
            counter <= counter +1;
            if (counter = (DIVIDE-1)) then
                counter <= 0;
                CLK_OUT <= '1';
            end if;
        end if;
    end process;

## Simulaciones ##
![image](https://user-images.githubusercontent.com/119267937/211154051-736eaec3-0853-4f3c-a1a2-ed10552d0125.png)
Se trata de una entidad sencilla donde con un simple testbench se puede comprobar su funcionamiento.
Se aprecia cómo cada 10 pulsos de reloj CLK_IN, se obtiene un pulso en CLK_OUT. Además, con el RESET se consigue reiniciar la cuenta de forma que una vez RESET = 1, se vuelven a empezar los 10 pulsos de CLK_IN necesarios para obtener uno de CLK_OUT.
