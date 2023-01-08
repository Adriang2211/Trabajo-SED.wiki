# Convertidor de segundos a minutos y segundos (TIME_CONV) #
Puesto que a la hora de contar se trabaja en segundos, es necesario convertir esos valores a minutos y segundos para poder expresarlos en los displays de una forma clara, en el formato de hora.

## Generic ##
` input_width : positive := 13`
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

## Arquitectura ##
La arquitectura internamente va a utilizar tres variables.

        variable entrada    : unsigned (DATA_IN'range);
        variable iminutos   : unsigned (DATA_IN'range);
        variable isegundos  : unsigned (DATA_IN'range);
Lo primero que se debe hacer con los datos de entrada es convertirlos a formato `unsigned` para poder realizar operaciones matemáticas con ellos.
        
`entrada := unsigned(DATA_in);`


Una vez hecha esta conversión se pueden realizar las operaciones clave para el funcionamiento de la arquitectura:

        iminutos := entrada/60;
        isegundos := entrada mod 60;
El tamaño de las entradas no es el mismo que el tamaño de las salidas, por lo que a las salidas solo deben asignarse tantos bits como ancho tengan estas últimas. Se asignan los bits más bajos. Los bits que quedan sin asignar, si se ha calculado bien el ancho de las salidas en función de los valores más altos que pueden resultar de las operaciones realizadas. En el caso concreto de este proyecto, el valor máximo de los segundos es 60 (se necesitan 6 bits) y el valor máximo de minutos no debería ser superior a 99 minutos (para lo que se requieren 7 bits, aunque no se comprueba en esta entidad que el número de minutos sea inferior a 99).

        MIN <= std_logic_vector(iminutos(6 downto 0));
        SEC <= std_logic_vector(isegundos(6 downto 0));

## Simulaciones ##
![image](https://user-images.githubusercontent.com/119267937/211177387-1f228ff0-492d-465c-aff5-029964464442.png)
A partir del testbench se puede observar cómo ante una entrada en segundos, te devuelve el valor convertido a minutos con sus segundos correspondientes. Así cada parte se asigna a una salida, que más tarde (con las conversiones necesarias de unidades y decenas) se podrá mostrar en el display en el formato de un reloj de minutos:segundos.