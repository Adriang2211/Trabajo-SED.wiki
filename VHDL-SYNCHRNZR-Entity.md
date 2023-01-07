# Sincronizador #


## Puertos ##
### Entradas ###
           ASYNC_IN : in STD_LOGIC;
           Reset : in STD_LOGIC;


### Salidas ###
           SYNC_OUT : out STD_LOGIC

       
## Arquitectura ##

signal sreg: std_logic_vector (1 downto 0);


    process (Reset,CLK)
    begin
    if reset='0' then
    sreg<=(others=>'0');
        elsif rising_edge(CLK) then
            SYNC_OUT <= sreg(1);
            sreg<= sreg(0) & async_in;
            end if;
end process;