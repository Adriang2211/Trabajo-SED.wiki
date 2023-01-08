
![image](https://user-images.githubusercontent.com/61050000/210893238-f6be6d67-dbe6-46e8-a10a-e49e2402eecc.png)

El objetivo es hacer funcionar una bomba de agua. En cualquier caso, las salidas de la placa nunca serían suficiente para hacer funcionar una bomba por pequeña que fuese. De hecho, inicialmente se estaba contemplando el uso de una bomba de 3V DC, pero finalmente se ha utilizado una bomba de 220V AC de 3W.

Para controlar la bomba se ha empleado un relé (en la parte izquierda de la imagen de abajo) conectado a la salida del microcontrolador que conecta y desconecta una regleta de la red. A dicha regleta se conecta la bomba y, como se puede apreciar en las imágenes, una lámpara que permite ver con mayor claridad cuando la bomba está funcionando (esto no sería parte del montaje final, se trata de un indicador para las demostraciones de funcionamiento).

![image](https://user-images.githubusercontent.com/61050000/210892601-1b640424-f836-448a-919f-9894b8b0e433.png)

# Esquema eléctrico #
<img width="1661" alt="image" src="https://user-images.githubusercontent.com/61050000/211220053-38df60aa-5d01-44f3-a4b6-a52966b7080a.png">


## Funcionamiento ##
Para activar el riego se ha establecido la siguiente condición:
* Que la humedad registrada sea menor del 50% , que se haya pulsado el botón o que sea la hora de regar
* Y además, que flag_riego = 0 y que hayan pasado mas de 5 segundos desde la última vez que se regó (haciendo uso del HAL_GetTick())
Si se cumplen estas condiciones se desactiva el flag del botón y si hay suficiente agua en el depósito: comienza a regar e inicia el temporizador.

Para la detención del riego, las condiciones establecidas son:
* Que se quede sin agua (en el `while` de `main`), que se haya pulsado el botón mientras se regaba (`void HAL_GPIO_EXTI_Callback(uint16_t GPIO_Pin`)) o que se acabe el tiempo (`void HAL_TIM_OC_DelayElapsedCallback (TIM_HandleTypeDef* htim)`)
En ese momento se desactiva el flag de riego y se detiene el temporizador