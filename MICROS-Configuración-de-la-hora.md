## Inicialización ##
Al iniciar el programa aparece en la pantalla el mensaje de Bienvenido al sistema de riego durante 1 segundo.
![bienvenido](https://user-images.githubusercontent.com/119267937/211221592-550c419e-1ced-495c-8c39-5fc4e8815b94.jpg)

A continuación, te da la opción de poner la hora actual (si no la pones tomará como que son las 00:00):
![actual_hora0](https://user-images.githubusercontent.com/119267937/211221379-8385834c-fe0a-4878-80df-0d39e50602ae.jpg)

*Nota: trabajar despacio puesto que la velocidad de actualización de la pantalla puede ser lenta en comparación con la velocidad a la que se puede pulsar el botón.
* Primero te permite ajustar la hora (va aumentando en uno cada vez que se pulsa el botón y si se llega a 23 vuelve a 00). Si se está más de 5 segundos sin tocar el botón se pasa automáticamente al siguiente paso.
![actual_hora](https://user-images.githubusercontent.com/119267937/211221353-7aed333a-d2cf-4228-b8c5-bf6133ede487.jpg)

* Tras los 5 segundos de espera te permite ajustar los minutos. Igual que antes, va aumentando en uno cada vez que se pulsa el botón y cuando se está más de 5 segundos sin tocar el botón se pasa automáticamente al siguiente paso.
![actual_mins](https://user-images.githubusercontent.com/119267937/211221428-bf47233d-fefb-4247-a10b-ffecff493717.jpg)

En este momento aparece la opción de programar una hora de regado:
![programar_si_no](https://user-images.githubusercontent.com/119267937/211221568-fcaf47b4-2562-41c1-a75a-7b7faee78921.jpg)

* Si no se quiere establecer ninguna hay que esperar y luego saldrá este mensaje y comenzará el funcionamiento normal del programa:
![wait](https://user-images.githubusercontent.com/119267937/211221535-570d0fe3-9ede-40b6-b765-5c81192af5cd.jpg)

Esto es posible ya que la variable correspondiente a la hora de regado se ha inicializado a 100, de forma que si no se toca nunca se va a alcanzar esa hora y por tanto no va a saltar el riego.
* En cambio, si se pulsa el botón quiere decir que se quiere configurar una hora para que se riegue cada día, por lo que aparece una pantalla similar a la de configuración de la hora actual y con un funcionamiento similar: pulsando el botón se ajusta la hora,  se deja de tocar el botón durante 5 segundos, ahora al pulsar el botón se ajustan los minutos y de nuevo se esperan 5 segundos sin pulsar. Al terminar comenzará el funcionamiento normal del programa.
![riego_hora](https://user-images.githubusercontent.com/119267937/211221557-c205cae2-1100-424c-8253-ace720992593.jpg)

![riego_mins](https://user-images.githubusercontent.com/119267937/211221551-c814092f-31ef-435c-8abe-cf2626ecc275.jpg)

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
