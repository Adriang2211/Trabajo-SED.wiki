# Decodificador de BCD a 7 segementos (DCDR7SEG) #
Se trata de un decodificador de BCD a 7 segmentos como los empleados en el laboratorio de la asignatura. La implementación en Hardware consiste simplemente en un decodificador. Esta entidad no tiene ninguna función adicional.

Al tratarse de un decodificador cuya lógica es completamente combinacional, sin ningún elemento de memoria, se puede implementar sin señal de reloj, siendo por lo tanto una entidad asíncrona.

## Ports ##
### Entradas ###
        code : IN std_logic_vector(3 DOWNTO 0);
Entrada en BCD. Tiene un ancho de 4 bits fijo, es decir, no se emplea un genérico porque este valor es siempre igual para el código BCD.
### Salidas ###
        led : OUT std_logic_vector(6 DOWNTO 0)
Salidas para el control de los displays de 7 segmentos. De nuevo no se utiliza un genérico para el ancho del vector porque el valor es siempre el mismo.
## Arquitectura ##
Es una arquitectura de tipo DATAFLOW. Tan solo consiste en una condición implementada con with-select. En función de la entrada en BCD se traduce a los segmentos del display que se tienen que iluminar. Las salidas son a nivel bajo.

`WITH code SELECT`

        led <=  "0000001" WHEN "0000",
                "1001111" WHEN "0001",
                "0010010" WHEN "0010",
                "0000110" WHEN "0011",
                "1001100" WHEN "0100",
                "0100100" WHEN "0101",
                "0100000" WHEN "0110",
                "0001111" WHEN "0111",
                "0000000" WHEN "1000",
                "0000100" WHEN "1001",
                "1111110" WHEN others;
