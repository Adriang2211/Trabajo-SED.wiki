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
process (clk)
        variable decenas    : unsigned (DATA_IN'range);
        variable unidades   : unsigned (DATA_IN'range);
        variable entrada    : unsigned (DATA_IN'range);
    begin
        if rising_edge(CLK) then
            entrada := unsigned(DATA_IN);
            if (entrada > 99) then -- No se puede representar, se convierte en 99
                entrada := (others => '1');
            end if;
            decenas := entrada/10;
            unidades := entrada mod 10;
            BCD1 <= std_logic_vector(decenas(3 downto 0));
            BCD2 <= std_logic_vector(unidades(3 downto 0));  
        end if;  
end process;


## Simulaciones ##

![image](https://user-images.githubusercontent.com/119267937/211175968-16a9de38-eb6b-45e1-921c-7cb6e3cb6be1.png)
