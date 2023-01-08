Lo primero a realizar es la configuración del STM32CubeIDE. Se necesitan:
* PA0 como GPIO_EXTI0: para el botón (con EXTI line0 interrupt enabled)
* PE11 como TIM1_CH2: para la bomba
* PA4 como ADC1_IN4: para el sensor encargado de medir el nivel del agua
* PA5 como ADC1_IN5: para el sensor encargado de medir la humedad de la tierra
* PB6 como I2C1_SCL: para la comunicación con la pantalla
* PB7 como I2C1_SDA: para la comunicación con la pantalla


![image](https://user-images.githubusercontent.com/119267937/211216088-f87701bc-3a7a-4215-ae30-d34f06e7534f.png)


![image](https://user-images.githubusercontent.com/119267937/211216760-baf47650-7de0-41b0-88b0-ba9ebaccf0f2.png)
- ADC1 Global Interrupt enabled


![image](https://user-images.githubusercontent.com/119267937/211216816-d51dcabc-0f2b-45d9-a6bc-4c03815a145e.png)
Para el TIM 1 del tipo Output Compare se ha configurado, para un reloj de 50MHz:
- Prescaler = 49999
- Counter period = 4999
- Counter mode = up
- Mode = Active Level on match
- Pulse = 0
- TIM1 capture compare interrupt enabled
De forma que se obtiene un periodo de 5 segundos.

![image](https://user-images.githubusercontent.com/119267937/211216993-0cfd9ad2-0688-4762-962a-1fbecd07603c.png)
Para el TIM 1 del tipo Básico se ha configurado:
- Prescaler = 49999
- Counter period = 499
- Counter mode = up
- TIM2 Global Interrupt enabled



