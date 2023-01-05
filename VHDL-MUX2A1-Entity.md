# Multiplexor 2 a 1 #
## Generic ##

       width : psoitive := 13

## Port ##
### Entradas ###

        DATA1       : in  std_logic_vector(width-1 downto 0);
        DATA2       : in  std_logic_vector(width-1 downto 0);
        SEL         : in  std_logic

Dos entradas del ancho deseado (configurable mediante el genérico destinado a tal fin). Una entrada de selección de un bit que pemita seleccionar entre las dos entradas de datos.

### Salida ###
        DATA_OUTPUT : out std_logic_vector(width-1 downto 0);

## Arquitectura ##
Se implementa en esta ocasión una arquitectura de tipo BEHAVIORAL.