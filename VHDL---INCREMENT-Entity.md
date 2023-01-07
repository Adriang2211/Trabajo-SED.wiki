# Introducción
La función de esta entidad es incrementar una variable ante una entrada del sistema . Esta variable podrá ser incrementada o decrementada (según la entrada) entre unos valores mínimos y máximos y en saltos fijos (establecido en los genéricos).
## Generic
     Generic (
         out_width :positive; 
         conversion: positive; -- conversion para que una entrada implique x en la salida
         maximo: positive 
       );
## Ports
        ENTRY_UP   : in  STD_LOGIC;
 '1' equals +1.

        ENTRY_DOWN : in  STD_LOGIC; 
 '1' equals -1

        CLK        : in  STD_LOGIC;
Entrada de reloj.

        RESET      : in  STD_LOGIC;

Reset asincrono a nivel bajo

        ENABLE     : in  STD_LOGIC;
Activación del chip

## Salidas
        OUTP       : out UNSIGNED (out_width-1 downto 0)
Esta salida es el incremento total resultado de las diferentes entradas
## Arquitectura
    architecture Behavioral of INCREMENT is

     begin
       incrementador: process (RESET,CLK)
          variable increment: integer:=0;
          variable count: integer:=0;
Variables internas. Se ha escogido usar variables internas dentro del process para no lidiar con asijnaciones despues de los ciclos de reloj.

      begin
          if Reset='0' then
              increment:=0;
              count:=0;
Reset de la salida y la cuenta interna

          elsif rising_edge(CLK) and ENABLE='1' then
              if ENTRY_UP='1' and ENTRY_DOWN='0' and increment<maximo then
                   count := count + 1;
                   increment := (count) * conversion; 
              end if ;
              if ENTRY_DOWN='1'and ENTRY_UP='0' and increment>0 then
                   count := count - 1;
                   increment := (count) * conversion;
              end if ;
        end if;
Cuenta síncrona.

        OUTP<= TO_UNSIGNED (increment,OUTP'length) ;   

      end process;   
Asignacion a las salidas
 
     end Behavioral;
## Simulación
![image](https://user-images.githubusercontent.com/60939695/210587348-891f7f1c-5226-4e2a-9df2-61c5404d864e.png)

En los resultados de la simulación podemos observar como el reset a nivel bajo implica que no se realiza ningún incremento y se fija a 0 el valor de la salida. Una vez activado el nivel alto del reset, la función del incremento de la carga se realizará con cada flanco de subida del reloj, siempre y cuando la señal de activación este a nivel lógico 1, al igual que el decremento, hasta llegar al máximo fijado, en este caso, 15.