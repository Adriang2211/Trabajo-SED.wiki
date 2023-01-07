# MODOS Entity #
Esta entidad es la encargada de controlar el funcionamiento de los niveles de velocidad e inclinación. Para ello, determina cuales son las entradas de interés en cada caso y trabaja con la entidad INCREMENT para obtener las salidas deseadas.

## Generic ##
        speed_width : positive := 4; -- Número de bits de los datos de salida de velocidad
        incl_width  : positive := 4; -- Número de bits de los datos de salida de inclinación
        conversion_speed : positive := 1; -- Relación entre el nivel de velocidad y su correspondencia en km/h
        conversion_incl : positive := 1; -- Relación entre el nivel de inclinación y su correspondencia en grados
        max : positive := 15 -- Nivel máximo a alcanzar para no sufrir un overflow

## Ports ##
### Entradas ###
        SPEED_UP   : in  STD_LOGIC; -- Botón para subir de nivel de velocidad
        SPEED_DOWN : in  STD_LOGIC; -- Botón para bajar de nivel de velocidad
        INCL_UP    : in  STD_LOGIC; -- Botón para subir de nivel de inclinación
        INCL_DOWN  : in  STD_LOGIC; -- Botón para bajar de nivel de inclinación
        CLK        : in  STD_LOGIC; -- Señal de reloj
        RESET      : in  STD_LOGIC; -- Reset asíncrono
        ENABLE     : in  STD_LOGIC; -- Chip enable

### Salidas ###
        SPEED      : out STD_LOGIC_VECTOR (speed_width-1 downto 0); -- Control del motor de velocidad 
        INCL       : out STD_LOGIC_VECTOR (incl_width-1 downto 0); -- Control del motor de inclinacion 
        SPEED_DATA : out STD_LOGIC_VECTOR (speed_width-1 downto 0); -- Nivel de velocidad activo (dato para mostrar en pantalla)
        INCL_DATA  : out STD_LOGIC_VECTOR (incl_width-1 downto 0) -- Nivel de inclinación activo (dato para mostrar en pantalla)

## Arquitectura ##
### Entidades empleadas ###
* Incrementador (INCREMENT) : permite realizar el aumento y decremento de los niveles según los botones que se pulsen con un contador. Se controla el máximo y el mínimo y devuelve los niveles correspondientes en cada momento (realizando la conversión que fuera necesaria). 

   
     component INCREMENT is 

       Generic (

           out_width :positive ; 

           conversion: positive;
           maximo: positive
       );
       Port ( 
           ENTRY_UP   : in  STD_LOGIC; --'1' equals +1
           ENTRY_DOWN : in  STD_LOGIC; --'1' equals -1
           CLK        : in  STD_LOGIC;
           RESET      : in  STD_LOGIC;
           ENABLE     : in  STD_LOGIC;
           OUTP       : out UNSIGNED (out_width-1 downto 0)
       );
   end component;


### Señales ###
Se han incluido estas dos señales para trabajar de forma interna.
   
     signal speed_level : unsigned (speed_width-1 downto 0);
        signal incl_level : unsigned (incl_width-1 downto 0); 

### Asignaciones a las entidades ###
En esta entidad, se ha utilizado INCREMENT tanto para controlar los niveles de velocidad como para los de inclinación. Por eso se han hecho dos instanciaciones.

     velocidad : INCREMENT 
      generic map (
          out_width => speed_width,
           conversion =>  conversion_speed,
         maximo => max
      )
      port map (
          ENTRY_UP => SPEED_UP,
          ENTRY_DOWN => SPEED_DOWN,
          CLK => CLK,
          RESET => RESET,
           ENABLE => ENABLE,
          OUTP => speed_level
      );
        
    inclinacion : INCREMENT 
     generic map (
         out_width => incl_width,
         conversion => conversion_incl,
        maximo => max
    )
    port map (
        ENTRY_UP => INCL_UP,
        ENTRY_DOWN => INCL_DOWN,
        CLK => CLK,
        RESET => RESET,
        ENABLE => ENABLE,
        OUTP => incl_level
    );

### Implementación ###
    process (CLK)
    begin
    if rising_edge (CLK) then
        if ENABLE = '1' then
            SPEED_DATA <= STD_LOGIC_VECTOR(speed_level);
            SPEED <= STD_LOGIC_VECTOR(speed_level / conversion_speed); -- para poder trabajar con cualquier conversion
        else 
            SPEED_DATA <= (others => '0');
            SPEED <= (others => '0');
        end if;
        
        if ENABLE = '1' then
            INCL_DATA <= STD_LOGIC_VECTOR(incl_level);
            INCL <=STD_LOGIC_VECTOR(incl_level / conversion_incl); -- para poder trabajar con cualquier conversion
        else 
            INCL_DATA <= (others => '0');
            INCL <= (others => '0');
        end if;
    end if;
    end process;

## Simulaciones ##
![image](https://user-images.githubusercontent.com/119267937/211151876-2a81c65f-8e57-4845-a98b-696b6b6643fe.png)
Al igual que con el test bench de CRONO, a la vez que se comprueba el correcto funcionamiento de la entidad MODOS, también se comprueba la aplicación de INCREMENT.
Aquí se puede ver cómo hasta que no se ponen a nivel alto tanto el reset como el enable, no importa qué botones se esten pulsando.
También se observa cómo los valores se quedan dentro de los límites establecidos. Observando que cuando se llega el mínimo, aunque se siga pulsando el botón de bajar los niveles no van a disminuir y lo mismo ocurre al alcanzar el máximo. Todas las salidas se actualizan con el flanco positivo del reloj.
Si se pulsan los botones de UP y DOWN a la vez, ni se incrementa ni se disminuye de nivel.
Se aprecia como las salidas en speed y speed_data (por ejemplo) coinciden, puesto que conversión se ha puesto igual a 1.
Cuando ENABLE = 0, los valores vuelven a 0 (la cinta se para y deja de estar inclinada, no importando las entradas que esten activas), sin embargo, los valores de velocidad e inclinación que tenía antes de la parada se guardan, por lo que al volver a activarlo se vuelve a como estaba y la cuenta sigue a partir de ahí. Es una parada de seguridad, tras la que se puede seguir con el programa.

![image](https://user-images.githubusercontent.com/119267937/211152253-d341b592-eff7-4cd5-9e13-17024d97fd31.png)
Por otra parte, asi RESET = 0, los valores de velocidad vuelven a 0 pero esta vez, cuando se vuelve a activar si que se empieza la cuenta desde 0. Se trata del final del programa.

