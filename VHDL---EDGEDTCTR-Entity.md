# Detector de flancos #
Se trata de un detector de flancos para el acondicionamiento de la señal de entrada procedente de los botones. Al igual que en SYNCHRNZR se trata de la entidad utilizada en las prácticas de laboratorio de la asignatura. Esta entidad es necesaria puesto que las entradas por pulsador tienen una duración indeterminada, por lo que es necesario generar un único pulso de un ciclo de reloj cada vez que se pulsa el botón.

## Puertos ##
### Entradas ###

        CLK     : in STD_LOGIC; -- Señal de reloj
        SYNC_IN : in STD_LOGIC; -- Señal (sincrona)
        Reset   : in STD_LOGIC; -- Reset asincrono


### Salidas ###

        EDGE : out STD_LOGIC; -- Indica cuando se ha producido un flanco negativo



## Arquitectura ##
La arquitectura de esta entidad consiste en un registro de desplazamiento que va almacenando los tres últimos valores que ha tomado la señal de entrada, de manera que se puede comprobar si hay un flanco comparando el estado de la señal en los dos ciclos anteriores de reloj.

`signal sreg: std_logic_vector (2 downto 0); -- Se crea esta señal auxiliar`

`process (Reset,CLK)`

    begin
    if Reset='0' then
        sreg<=(others=>'0');
    elsif rising_edge(CLK) then
        sreg<= sreg(1 downto 0) & sync_in;
    end if;

`end process;`



Se detectan *flancos negativos* de manera que para que haya flanco los valores del registro tienen que ser 100 (botón pulsado en el primer ciclo y sin pulsar en los dos últimos).

        with sreg select
        EDGE <= '1' when "100",
                '0' when others;
