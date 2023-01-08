# Convertidor de binario a decenas y unidades (DEC2BCD)
Esta entidad se utiliza para convertir los valores con los que se trabaja (en binario), separando las decenas y las unidades para poder mostrar cada una en un display. 
## Puertos ##
### Entradas ###
        DATA_IN : in  std_logic_vector(6 downto 0); -- Entrada de un numero de 0 a 99 (7 bits)
        CLK     : in  std_logic; -- Señal de reloj

### Salidas ###
        BCD1    : out std_logic_vector(3 downto 0); -- Decenas
        BCD2    : out std_logic_vector(3 downto 0)  -- Unidades   

## Arquitectura ##
A partir de la entrada, se calculan las decenas dividiendo dicho número entre 10, y las unidades con el módulo de 10 de este. Así, luego cada valor se asigna a una salida.
`process (clk)`

        variable decenas    : unsigned (DATA_IN'range);
        variable unidades   : unsigned (DATA_IN'range);
        variable entrada    : unsigned (DATA_IN'range);
    begin
        if rising_edge(CLK) then
            entrada := unsigned(DATA_IN);
            decenas := entrada/10;
            unidades := entrada mod 10;
            BCD1 <= std_logic_vector(decenas(3 downto 0));
            BCD2 <= std_logic_vector(unidades(3 downto 0));  
        end if; 
 
`end process;`


## Simulaciones ##

![image](https://user-images.githubusercontent.com/119267937/211176718-2aa575b5-0c38-4390-87d8-a1fc411be205.png)
En el testbech se observa como ante una entrada en binario de 7 bits, se obtiene su resultado en dos salidas: una que contiene las decenas de dicho número en decimal y la otra con las unidades.
