# Multiplexor 2 a 1 #
En esta entidad, puesto que en CRONO se realiza tanto la carga inicial del tiempo, como la cuenta del reloj propiamente, se ha realizado un multiplexor para determinar si se trata del tiempo de carga o del reloj.
## Generic ##

       width : psoitive := 13

## Port ##
### Entradas ###

        DATA1       : in  std_logic_vector(width-1 downto 0);
        DATA2       : in  std_logic_vector(width-1 downto 0);
        SEL         : in  std_logic

Dos entradas del ancho deseado (configurable mediante el genérico destinado a tal fin). Una entrada de selección de un bit que permita seleccionar entre las dos entradas de datos.

### Salida ###
        DATA_OUTPUT : out std_logic_vector(width-1 downto 0);

## Arquitectura ##
Se implementa en esta ocasión una arquitectura de tipo BEHAVIORAL.

`process (SEL)`

    begin
        if (SEL = '1') then
            DATA_OUTPUT <= DATA2;
        else
            DATA_OUTPUT <= DATA1;
        end if;

`    end process;`

