# Detector de flancos #
Se trata de un detector de flancos para el acondicionamiento de la señal de entrada procedente de los botones. Se trata de la entidad utilizada en las prácticas de laboratorio de la asignatura.

## Puertos ##
### Entradas ###

        CLK     : in STD_LOGIC;
        SYNC_IN : in STD_LOGIC;
        Reset   : in STD_LOGIC;

Como entradas tan solo dispone de la entrada de señal en la que se quiere detectar el flanco además de los habituales RESET y CLK (reloj).

### Salidas ###

        EDGE : out STD_LOGIC;

Tan solo cuenta la salida lógica que indica cuando se ha producido un flanco positivo.

## Arquitectura ##
La arquitectura de esta entidad consiste en un registro de desplazamiento que va almacenando los tres últimos valores que ha tomado la señal de entrada, de manera que se puede comprobar si hay un flanco comparando el estado de la señal en los dos ciclos anteriores de reloj.

        sreg<= sreg(1 downto 0) & sync_in;

Se detectan *flancos negativos* de manera que para que haya flanco los valores del registro tienen que ser 100 (botón pulsado en el primer ciclo y sin pulsar en los dos últimos).


        with sreg select
        EDGE <= '1' when "100",
                '0' when others;
