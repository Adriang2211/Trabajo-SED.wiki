# Sincronizador #
Debido al uso de pulsadores se puede producir un rebote, es decir, que al pulsarlos esten un tiempo corto cambiando de estados hasta estabilizarse. Además, al ser entradas asíncronas, hay que sincronizarlas. Por estos motivos, para evitar la metaestabilidad se han añadido las entidades de SYNCHRNZR y EDGEDTCTR. 

## Puertos ##
### Entradas ###
      CLK : in STD_LOGIC;           
      ASYNC_IN : in STD_LOGIC; -- Entrada asincrona
      Reset : in STD_LOGIC; -- Reset asincrono

### Salidas ###
      SYNC_OUT : out STD_LOGIC -- Salida sincrona

       
## Arquitectura ##

`signal sreg: std_logic_vector (1 downto 0); -- Se crea esta señal auxiliar`

    process (Reset,CLK)
    begin
    if reset='0' then 
        sreg<=(others=>'0');
    elsif rising_edge(CLK) then
        SYNC_OUT <= sreg(1);
        sreg<= sreg(0) & async_in;
    end if;
`end process;`

De esta forma, ante una entrada asíncrona, esta solo se introduce en el sistema al llegar el flanco ascendente del reloj.