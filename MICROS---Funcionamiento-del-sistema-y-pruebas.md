# Pruebas de funcionamiento del trabajo de microcontroladores #
Cuando se inicia el sistema se muestra un mensaje en la pantalla dando la bienvenida y un segundo más tarde pide que si quieres introduzcas la hora actual y la hora de regado. Luego comienza el bucle de ejecución del programa.
Existen cuatro estados en los que puede estar el sistema que se repasan a continuación.
Hay que tener en cuenta en línea generales que debe tenerse la precaución de que la bomba solo funcione con agua. Para ello, como ya se ha comentado, hay un sensor que detecta cuando el nivel de agua queda por debajo de la bomba de agua. El sensor está programado de forma que se indican 4 niveles de agua (0-25%, 25-50%, 50-75% y 75-100%). Debe tenerse en cuenta que ni la precisión ni la sensibilidad de los sensores empleados es muy elevada cuando se trata de medir el nivel de un líquido.

*NOTA: aunque se puede llegar a apreciar como sale agua del tubo cuando la bomba está activa, se ha conectado en la misma regleta de enchufes que la bomba de agua una lámpara, que se ve en algunas imágenes si está encendida o apagada, de modo que se aprecia con mayor claridad cuando el sistema está funcionando y cuando no. (La placa controla un relé que está conectado en el cable de alimentación de la regleta, encendiendo o apagando los tres enchufes de la misma).

## Humedad superior al umbral y hay agua ##
Cuando el sensor detecta que no es necesario regar y que además hay agua por si hiciese falta regar, en la pantalla se muestra el nivel de humedad detectado y un mensaje que informa de que se está midiendo. Además aparecerá un mensaje en la parte derecha de la pantalla en el que pone que el sistema se encuentra en standby, listo para funcionar en cuanto se requiera ("SIST. STBY").

![image](https://user-images.githubusercontent.com/60939695/210836335-d4d7406e-54a6-4d21-9166-37246e102fca.png)

## Humedad superior al umbral y no hay agua ##
Se indica que aunque no es necesario regar, habría que rellenar el depósito porque no queda suficiente agua para regar la próxima vez. Se indicará que es solo un aviso y no una alerta, que se reserva para cuando realmente es necesario regar y no hay agua para ello, como se verá a continuación. Se continua indicando el nivel de humedad de la maceta.

![image](https://user-images.githubusercontent.com/60939695/210835787-1062acfb-f34a-4a29-92ef-a3f59051976d.png)


## Humedad por debajo del umbral y hay suficiente agua para regar ##
Se indica en la pantalla que se está regando y en lugar de SIST STBY (sistema en standby) aparecerá SIST ON (sistema encendido). Se continua indicando en la pantalla el nivel de humedad de la maceta mientras tanto.

![image](https://user-images.githubusercontent.com/60939695/210836289-f2b0acaa-25b6-4c5c-81e1-ef718461264f.png)


## Humedad por debajo del umbral y no hay agua en el depósito ##
Se muestra en la pantalla una alerta y la humedad de la maceta. Al indicar que hay una alerta hace referencia a que se debería regar la maceta pero que no hay agua para ello. En cuanto se rellene el depósito se comenzará a regar inmediatamente.
![Imagen de WhatsApp 2023-01-08 a las 22 04 50](https://user-images.githubusercontent.com/119267937/211219052-62c3bd7a-598c-48dc-b98d-227a1648ea2d.jpg)



## Otros aspectos ##
* Con el temporizador TIM1 se ha configurado que el tiempo de regado sea de 5 segundos para la prueba del trabajo, aunque en la vida real se debería dejar más tiempo. De esta forma, una vez se activa la salida, si no se pulsa el botón antes, esta se desactiva a los 5 segundos, dejando de regar. Función: `void HAL_TIM_OC_DelayElapsedCallback (TIM_HandleTypeDef* htim)`
* En cualquier momento, cuando se esté regando, se puede cancelar la operación manualmente.
* Desde que se termine de regar por cualquier motivo (petición manual, fin del temporizador, depósito sin agua) hay que esperar un tiempo hasta que se puede volver a regar (establecido en 5 segundos actualmente). De esta forma da tiempo a que el sensor detecte el agua que ha llegado a la maceta (puede tardar unos segundos en subir la lectura, especialmente si se tiene en cuenta que se calcula con la media de los últimos 5 segundos). También podría darse la circunstancia de que el usuario haya querido detener el sistema porque se haya soltado un tubo y se esté saliendo el agua, por lo que hay que darle tiempo para corregir la situación. En las pruebas, por comodidad y cuestiones de tiempo, se ha establecido el tiempo en 5 segundos, pero en la práctica debería ser un tiempo superior. Para realizar esto se hace uso de `HAL_GetTick()`.
* Cuando se detecte que no hay suficiente agua, el riego se interrumpe automáticamente en el momento, aunque no haya transcurrido el tiempo establecido, para garantizar que la bomba funciona siempre sumergida.
