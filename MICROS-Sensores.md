## Sensores ##
Se va a trabajar con dos sensores de humedad analógicos, uno situado en el depósito de agua para medir el nivel y el otro en la tierra para medir la humedad de esta.
![Imagen de WhatsApp 2023-01-08 a las 21 46 37](https://user-images.githubusercontent.com/119267937/211218324-323a2322-0f31-4845-91ed-66ac9ec138e0.jpg)

Estos sensores miden la diferencia de resistencia entre los electrodos. Si están en tierra mojada o sumergidos dan el máximo valor posible porque está ocurriendo un cortocircuito. Así, cuanto más seca esté la tierra o cuanto menos sumergido esté el sensor, más resistencia habrá y por lo tanto el valor medido por el sensor será menor.
En primer lugar hay que realizar la conversión Analógico-Digital con la función:
`void HAL_ADC_ConvCpltCallback (ADC_HandleTypeDef * hadc)`

Al estar usando dos canales de conversión analógica digital se ha optado por utilizar DMA . De esta manera se consigue que el tratamiento de la conversión no ocupe tiempo de procesamiento del microprocesador. El DMA se configura de manera que se comuniquen los periféricos con la memoria, en este caso siendo los periféricos los dos sensores de humedad. En el código del programa se inicia la conversión DMA, indicando que dicha conversión se vuelque en un buffer, el cual ya será asignado una vez acabada la conversión en las variables correspondientes.

Así, posteriormente se puede detectar el nivel agua en el depósito: interesándonos si el valor medido por el sensor es 0 (no queda agua suficiente para el correcto funcionamiento de la bomba) o superior. Función: `detec_lvl`

Por otra parte, se calcula el porcentaje de humedad que detecta el sensor de la tierra, convirtiendo los valores de 0 a 4095 a porcentaje. Aunque para un valor menor de 1000 se ha establecido que el porcentaje de humedad que se mostrará será 0% por ajuste empírico. Función: `humedad`

Por último, los valores de humedad que se obtienen se van guardando y con ellos se calcula la media, de forma que ante algo de ruido que pueda modificar los valores de forma repentina, no salte el riego. Esto se ha realizado en la función del temporizador básico, para espaciar las medidas lo suficiente, puesto que el sistema trabaja a una velocidad muy alta. Función: `void HAL_TIM_PeriodElapsedCallback(TIM_HandleTypeDef *htim`

## Botón ##
Además, también se tiene como entrada el botón de la placa, con el cual se puede activar y detener el riego, además de configurar el reloj y la hora de regado. Por lo que se trata en una función callback con antirrebotes, la cual activa o desactiva un flag y puede detener el temporizador de riego. Función: `void HAL_GPIO_EXTI_Callback(uint16_t GPIO_Pin)`