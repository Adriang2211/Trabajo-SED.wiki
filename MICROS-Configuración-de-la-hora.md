## Inicialización ##
Al iniciar el programa aparece en la pantalla el mensaje de Bienvenido al sistema de riego durante 1 segundo.

A continuación, te da la opción de poner la hora actual (si no la pones tomará como que son las 00:00):
![actual_hora0](https://user-images.githubusercontent.com/119267937/211221379-8385834c-fe0a-4878-80df-0d39e50602ae.jpg)

*Nota: trabajar despacio puesto que la velocidad de actualización de la pantalla puede ser lenta en comparación con la velocidad a la que se puede pulsar el botón.
* Primero te permite ajustar la hora (va aumentando en uno cada vez que se pulsa el botón y si se llega a 23 vuelve a 00). Si se está más de 5 segundos sin tocar el botón se pasa automáticamente al siguiente paso.
![actual_hora](https://user-images.githubusercontent.com/119267937/211221353-7aed333a-d2cf-4228-b8c5-bf6133ede487.jpg)

* Tras los 5 segundos de espera te permite ajustar los minutos. Igual que antes, va aumentando en uno cada vez que se pulsa el botón y cuando se está más de 5 segundos sin tocar el botón se pasa automáticamente al siguiente paso.

En este momento aparece la opción de programar una hora de regado:

* Si no se quiere establecer ninguna hay que esperar y luego saldrá este mensaje y comenzará el funcionamiento normal del programa:

Esto es posible ya que la variable correspondiente a la hora de regado se ha inicializado a 100, de forma que si no se toca nunca se va a alcanzar esa hora y por tanto no va a saltar el riego.
* En cambio, si se pulsa el botón quiere decir que se quiere configurar una hora para que se riegue cada día, por lo que aparece una pantalla similar a la de configuración de la hora actual y con un funcionamiento similar: pulsando el botón se ajusta la hora,  se deja de tocar el botón durante 5 segundos, ahora al pulsar el botón se ajustan los minutos y de nuevo se esperan 5 segundos sin pulsar. Al terminar comenzará el funcionamiento normal del programa.

## Código ##
Esto se ha conseguido primero situando dentro del main y antes del while unos contadores y unas configuraciones de pantalla como las mostradas a continuación:

  counter = HAL_GetTick();

    while (!OK_hour){ // Set hora
  	  if (flag_boton){ //Se incrementa 1 hora cada vez que se pulsa el boton
    		if (intro_hour < 23){
    			intro_hour++;
    		} else {
    			intro_hour = 0; //Vuelta a 0
    		}
    		flag_boton = 0;
    		counter = HAL_GetTick();
    	}
    	if (HAL_GetTick() - counter > 5000){
    		OK_hour = 1; //Si no se pulsa en 5segundos, se da por terminado el cambio de la hora
    	}

      //Mensaje en la pantalla

  	  if (intro_hour >= 10)
  	  	  sprintf(time_h, "%i", intro_hour);
  	  else
  		  sprintf(time_h, "0%i", intro_hour);

    	strcpy (texto_pantalla, "Actual (hora):  ");
    	strcat(texto_pantalla, time_h);
    	strcat(texto_pantalla, ":00           ");

Por otra parte, ya dentro del while se ha programado el conteo del tiempo para crear un reloj a partir de la hora actual indicada, a partir de HAL_GetTick():

//Conteo de tiempo

	  count_second = ((HAL_GetTick()-counter) * 0.001);
	  count_minute = ((HAL_GetTick()-counter) / 60000);
	  count_hour = ((HAL_GetTick()-counter) / 3600000);

//Hora real

	  second = count_second % 60;
	  minute = (intro_minute + count_minute) % 60;
	  hour = (intro_hour + count_hour + ((intro_minute + count_minute) / 60)) % 24;
