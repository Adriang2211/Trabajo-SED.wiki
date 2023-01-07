# Entidad CRONO #
La entidad Crono tiene como objetivo funcionar como un reloj que pueda realizar cuentas tanto ascendentes , hasta un máximo fijado por los parámetros genericos de su entidad o contar decreciendo el contador desde una carga asignada. La propia entidad , mediante el uso de componentes de otras entidades se encarga también del control de dicha configuración de carga.
## Generic ##
        in_time_width : positive := 7;
Este valor es el ancho de datos de entrada, es decir de la carga.

        out_time_width : positive := 13;
Este valor es el ancho de los datos de salida.

        divide: positive:= 100000000;

Este valor es el encargado de fijar el valor para el cual el componente FREQ_DIV generará un flanco positivo , a partir de la señal de reloj propia de la placa de 100MHz.

        conversion: positive:=30;

El valor conversion indica cuanto incrementará la carga por cada pulsación de entrada. Es decir, un pulso de boton de aumentar LOAD se reflejará internamente en la cuenta como la adición de 30 segundos.

        max_time: positive:=5940

Es el máximo tiempo del reloj.

## Ports ##
       
      
### Entradas ###
        UP_INC:in  STD_LOGIC;
        DOWN_INC:in  STD_LOGIC;
Estas dos entradas son las entradas para el componente que configurará la carga. Flancos positivos en estas dos señales implicarán un incremento un decremento de la carga.

        UP_NDOWN : in  STD_LOGIC; 
 Habilitar cuenta hacia arriba o hacia abajo (salida negada)

        CE       : in  STD_LOGIC; 
 Count enable

        CLK      : in  STD_LOGIC;
 Señal de reloj

        RESET    : in  STD_LOGIC; 
 Reset asincrono

        ENABLE   : in  STD_LOGIC; 
Chip enable en la configuracion 

        LOAD_ENABLE:  IN STD_LOGIC; 
WHEN '1' LOAD 
### Salidas ###
        TIMES     : out STD_LOGIC_VECTOR (out_time_width-1 downto 0);
Salida del cronometro en segundos.

        LOAD_OUT: out STD_LOGIC_VECTOR (in_time_width-1 downto 0);
 Carga asíncrona.

        ENDING: out STD_LOGIC  
Flag de finalización de la cuenta, utilizado en la entidad de la máquina de estados

## Arquitectura
La arquitectura de la entidad se puede dividir en tres partes, la generación del pulso cada segundo, la modificación de la carga y por último el funcionamiento propio del reloj como cuenta ascendente y descendente.
### Señales
    signal Load: UNSIGNED (in_time_width-1 downto 0);
    signal load_i : unsigned(Times'range);
Estas dos señales sirven para la carga, ya sea del componente de incremento y luego para la asignación dentro del process del propio CRONO

    signal count_i: unsigned(Times'range):=(others=>'0');
Señal interna para la cuenta en segundos, que al final será asignada a la salida de la cuenta.

    signal clk_1_sec: std_logic ;
Señal que funciona como salida del divisor de frecuencia y actúa como un pulso cada segundo

    signal ending_i: std_logic;
Señal de final para no trabajar implícitamente con una salida. Su valor se asigna a la salida   ENDING
### Configuración de la Carga
La carga se configura mediante el uso de un component del tipo INCREMENT

     increment_load: INCREMENT
         generic map(
             out_width => in_time_width, 
             conversion=>conversion,
             maximo=>max_time
         )
         port map(
             ENTRY_UP=>UP_INC,
             ENTRY_DOWN=>DOWN_INC,
             CLK=>CLK,  
             RESET=>RESET,
             ENABLE=>LOAD_ENABLE,
             OUTP=>LOAD
         );

### Configuración de la frecuencia de reloj
La configuración de la frecuencia para conseguir un flanco positivo cada segundo se consigue con el componente FREQ_ DIV

    component FREQ_DIV is
      Generic(
         DIVIDE  : positive := 10
     );
     Port ( 
         CLK_IN : in STD_LOGIC;
          RESET: in std_logic ;
         CLK_OUT : out STD_LOGIC
         );
    end component;

### Cuenta ascendente y descendente

La funcionalidad se realiza mediante un process
   up_down_counter: process(CLK,clk_1_sec, RESET,LOAD_ENABLE) 
Como lista de sensibilidad se incluyen las señales de reloj y las entradas asíncronas

**Definición de Variables:**
Estas variables son propias del process y se utilizan para asignaciones 

       variable ceros: unsigned(LOAD'length-1 downto 0):= (others=>'0');
       variable final: std_logic :='0';-- se crea una variable para jugar con la logica que implica
       variable maxi: unsigned (Times'range) := to_unsigned (max_time, Times'length);

**Código del reloj**

      rising_edge(clk_1_sec) THEN 
                 IF ENABLE='1' THEN 
                  if  CE='1'  THEN 
                    if UP_NDOWN='1'  THEN 
                          -- CONTADO HACIA ARRIBA DEL RELOJ HASTA máximo
                         count_i<=(count_i+1);
                             if count_i > maxi-1 then --debido a que count_i es una señal, la comprobación de final debe 
                                                     -- hacerse para un valor anterior ya que así para el siguiente periodo ya valdrá 0
                                                     -- si esta fuese una variable, la cndición de final sería la normal
                                 
                                 count_i<=maxi;
                                
                             end if;
                     ELSIF UP_NDOWN='0' and final='0' THEN  --CONTADO HACIA ABAJO
                        load_i<=load_i-1;
                        count_i<=load_i;
                             if load_i<=ceros then--debido a que load_i es una señal, la comprobación de final debe 
                                                    -- hacerse para un valor anterior ya que así para el siguiente periodo ya valdrá 0
                                 final:='1';
                             end if;
                      
                       END IF; 
                    end if; 
                    END IF;
                 END IF;
                 ending<=final;
             
              
     end process;

              LOAD_OUT<=STD_LOGIC_VECTOR(LOAD);   
              TIMES<=STD_LOGIC_VECTOR(count_i);

## Resultados simulaciones
Se ha realizado un test bench para asegurar el correcto funcionamiento de la entidad. 
La cuenta se activa siempre y cuando se den las condiciones de CE= 1 ENABLE=1 y LOAD_Enable=0 y este activo uno de los dos modos de cuenta.

![image](https://user-images.githubusercontent.com/60939695/210584430-df2fbee2-3ddb-4789-893c-bdf9250dc8b9.png)

Se observa como cuando se activa la cuenta negativa la arquitectura espera a que haya un ciclo del nuevo reloj para empezar a contar hacia a abajo desde la carga
![image](https://user-images.githubusercontent.com/60939695/210583127-f6f7f0bf-e28d-4ea5-abf7-56fa49e9e02b.png)

Se comprueba también el correcto funcionamiento del componente increment ya que la carga se incrementa con cada entrada en la cantidad fijada. Si se activan las dos entradas a la vez la carga no se modifica.

![image](https://user-images.githubusercontent.com/60939695/210584888-0e277105-2fe3-42fc-a58d-1f8a79c244ad.png)




Una vez la carga llega a cero el contador se detiene y se activa la señal de finalización
![image](https://user-images.githubusercontent.com/60939695/210583284-7e3952d7-ea14-4537-88d7-50128f414fd9.png)
