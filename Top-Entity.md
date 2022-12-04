PAra seguir una estructura de disemo Top-Bottom, se crea una entidad global de arquitectura estructural cuyo funcionamiento se base en los diferentes componentes que la forman
## Entidad
### Variables
` generic(`

        button_width    : positive := 4;      -- Numero de botones 
        speed_width     : positive := 4;      -- Bits para la comunicacion con el motor
        incl_width      : positive := 4;      -- Bits para la comunicacion con el motor
        digits          : positive := 8      -- Numero de displays de 7 segmentos de la placa

    );
* button_width: indica el ancho del vector de botones, es decir, el número de botones que se va a utilizae

* speed_width: ancho de la señal que simula la salida de comunicación con el motor de velocidad , en nuestro caso, el número que se va a mostrar en el bcd
* incl_width: ancho de la señal que simula la salida de comunicación con el motor de inclinación, en nuestro caso, el número que se va a mostrar en el bcd
* digits: Numero de displays de 7 segmentos de la placa
### Entradas

### Salidas
