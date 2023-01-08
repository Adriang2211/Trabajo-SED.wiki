# Entidad FSM - Máquina de estados finita #
Es la máquina de estados que coordina el funcionamiento del sistema.

![Esquema sin salidas de la máquina de estados](https://github.com/Adriang2211/Trabajo-SED-VHDL/blob/main/IMG_WIKI/M%C3%A1quina%20de%20estados%20-%20sin%20salidas.jpg)

## Ports ##
### Entradas ###

        TIME_FIN       : in  STD_LOGIC; -- Se ha acabado el tiempo
        START          : in  STD_LOGIC; -- Switch para pasar a funcionamiento
        BUTTON_CONFIG  : in  STD_LOGIC; -- Boton para pasar a configuracion y ready
        BUTTON_BACK    : in  STD_LOGIC; -- Boton para volver a la configuracion
        BUTTON_UP      : in  STD_LOGIC; -- Boton para seleccionar cuenta hacia arriba
        BUTTON_DOWN    : in  STD_LOGIC; -- Boton para seleccionar cuenta hacia abajo
        RESET          : in  STD_LOGIC; -- Reset asincrono
        CLK            : in  STD_LOGIC; -- Señal de reloj


### Salidas ###
        UP_NDOWN       : out STD_LOGIC; -- Habilitar cuenta hacia arriba o hacia abajo (salida negada)
        EN_MODOS       : out STD_LOGIC; -- Habilitar configuracion de velocidad e inclinacion
        LOAD_EN_TIME   : out STD_LOGIC; -- Habilitar configuracion de tiempo   
        COUNT_EN_TIME  : out STD_LOGIC; -- Habilitar la cuenta
        CRONO_EN_TIME  : out STD_LOGIC; -- Habilitar CRONO
        MUX_SEL        : out STD_LOGIC;-- Seleccionar o que se visualiza en los displays  
        leds           : out std_logic_vector(6 downto 0)

## Arquitectura y funcionamiento ##

Los estados que forman parte de esta máquina de estados son los siguientes:
* Reposo: la máquina acaba de encenderse o resetearse. Desde este estado se pasa a la configuración pulsando el botón derecho.
* Configuración: en este estado el usuario puede configurar mediante los botones superior e inferior el tiempo que desea que funcione la cinta de correr. Una vez haya terminado de configurar el tiempo, se pasa a configuración_ok pulsando el botón derecho.
* Configuacion_ok: en este paso se tiene que elegir si se desea funcionar con un tiempo ascendente pulsando el botón superior (desde 0 hasta que se desee parar) o si se quiere funcionar con un tiempo descendente pulsando el botón inferior (desde el tiempo introducido anteriormente hasta 0). Si se pulsa el botón izquierdo, se vuelve a configuración (puede volver a configurar el tiempo deseado), mientras que si pulsa el botón derecho se pasa a ready.
* Listo (Ready): cada modo de funcionamiento tiene el suyo. El sistema está configurado y listo para comenzar a funcionar cuando se active START con el interruptor. Una vez más si se pulsa el botón izquierdo se vuelve a configuración.
* Funcionando: como se ha mencionado anteriormente, puede estar funcionando con una cuenta atrás de tiempo o con una cuenta hacia arriba. En ambos casos, mientras la máquina está en este estado, se puede configurar la velocidad de la cinta (subir de nivel con el botón superior y bajar con el inferior) y su inclinación (subir de nivel con el botón derecho y bajar con el izquierdo). En cualquier momento deja de funcionar si se desactiva START.

La máquina de estados es la encargada de ir haciendo funcionar unas entidades u otras, de manera que en función del estado en el que se encuentre, el funcionamiento del sistema es completamente distinto (por ejemplo: los botones realizan distintas acciones en función del contexto). Por eso es muy importante su correcta configuración.

### Control de estados ###

` state_reg: process (CLK, RESET)`

    begin
        if RESET = '0' then
            EstadoActual <= REPOSO;
        elsif rising_edge (CLK) then
            EstadoActual <= EstadoSiguiente;
        end if;
    end process state_reg;
    
### Decodificador del estado siguiente ###

    next_state_dec: process ( EstadoActual, TIME_FIN, START, BUTTON_CONFIG, BUTTON_BACK, BUTTON_UP, BUTTON_DOWN)

    begin
        EstadoSiguiente <= EstadoActual;
        case (EstadoActual) is
            when REPOSO =>
                if BUTTON_CONFIG = '1' then
                    EstadoSiguiente <= CONFIG;
                end if;
            when CONFIG =>
                if BUTTON_CONFIG = '1' then
                    EstadoSiguiente <= CONFIG_OK;
                end if;
            when CONFIG_OK =>
                if BUTTON_UP = '1' then
                    EstadoSiguiente <= READY_UP;
                elsif BUTTON_DOWN = '1' then
                    EstadoSiguiente <= READY_DOWN;
                elsif BUTTON_BACK = '1' then
                    EstadoSiguiente <= CONFIG;
                end if;
            when READY_UP =>
                if START = '1' then
                    EstadoSiguiente <= FUNCIONA_UP;
                elsif BUTTON_BACK = '1' then
                    EstadoSiguiente <= CONFIG;
                end if;
            when FUNCIONA_UP =>
                if START = '0' then
                    EstadoSiguiente <= READY_UP;
                end if;
            when READY_DOWN =>
                if START = '1' then
                    EstadoSiguiente <= FUNCIONA_DOWN;
                elsif BUTTON_BACK = '1' then
                    EstadoSiguiente <= CONFIG;
                end if;
            when FUNCIONA_DOWN =>
                if START = '0' then
                    EstadoSiguiente <= READY_DOWN;
                elsif TIME_FIN = '1' then
                    EstadoSiguiente <= CONFIG;
                end if;      
        end case;                
    end process next_state_dec;
 
### Decodificador de salidas ###

    output_dec : process (EstadoActual)

    begin
    leds<= (others =>'0');
        UP_NDOWN <= '0';   
        EN_MODOS <= '0';   
        LOAD_EN_TIME <= '0';  
        COUNT_EN_TIME <= '0'; 
        CRONO_EN_TIME <= '0'; 
        MUX_SEL <= '0'; 
        case EstadoActual is
            when CONFIG =>
                CRONO_EN_TIME <= '1';
                leds(0)<='1';
               LOAD_EN_TIME <= '1';-- CAMBIO CAMBIO CAMBIO CAMBIO 
            when CONFIG_OK =>
            leds(1)<='1';
                CRONO_EN_TIME <= '1';
             --   LOAD_EN_TIME <= '1';
            when READY_UP => 
            leds(2)<='1';
                MUX_SEL <= '1';
            when FUNCIONA_UP =>
            leds(3)<='1';
                MUX_SEL <= '1';
                EN_MODOS <= '1';
                UP_NDOWN <= '1';
                CRONO_EN_TIME <= '1';
                COUNT_EN_TIME <= '1';
            when READY_DOWN => 
            leds(4)<='1';
                MUX_SEL <= '1';
            when FUNCIONA_DOWN =>
            leds(5)<='1';
                MUX_SEL <= '1';
                EN_MODOS <= '1';
                UP_NDOWN <= '0';
                CRONO_EN_TIME <= '1';
                COUNT_EN_TIME <= '1';
            when others =>
            leds(6)<='1';
                UP_NDOWN <= '0';   
                EN_MODOS <= '0';   
                LOAD_EN_TIME <= '0';  
                COUNT_EN_TIME <= '0'; 
                CRONO_EN_TIME <= '0'; 
                MUX_SEL <= '0'; 
        end case;
    end process output_dec;