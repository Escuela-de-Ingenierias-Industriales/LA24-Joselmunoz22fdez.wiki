## Sonars 
Para poder gestionar la información que proporcionan los sensores de ultrasonidos se debe usar los siguintes bloques: 
- Analog Input: mide el voltaje del pin de la entrada analógica, que puede tomar el valor en el rango entre 0 y 1023. En nuestro caso, los pines que se usarán para realizar las lecturas son el puerto A0 (sensor izquierdo) y el puerto A1 (sensor derecho).
- Gain: Debido a que la información otorgada por el analog input es un tensión, usaremos este bloque para realizar una conversión de voltajes a cm.

Para generar el subsistema necesario para los sonars se ha seguido los siguientes pasos:
1. Primero se ha implementado la lógica necesaria para recoger los datos de entrada de los pines A0 y A1, dichos datos los uniremos bajo un multiplexor (colocaremos primero los datos de la izquierda). Posteriormente la información la multiplicaremos por una ganancia (conversión a cm).
2. Para calcular la ganancia, conocemos que las entradas analógicas van desde los valores 0 hasta 1023 (podemos verlo si miramos el datasheet del sensor). Sabiendo esto podemos dividir la información que nos da por $\frac{1}{1023}$ lo que nos dará un valor en metro, nos falta pues realizar la conversión a cm. Esto nos deja que la ganancia final para los sonars es  $\frac{100}{1023}$
   ![](https://github.com/user-attachments/assets/97b1d5d8-2967-4385-90a9-e6498016cacf)

Para poder realizar las pruebas vamos a crear un nuevo modelo en simulink al que llamaremos "Test_Sensores" y en este con el uso de de Subsystem reference podremos cargar el subsistema creado y vemos los datos de salida mediante un display.
![image](https://github.com/user-attachments/assets/ec701d87-a5e1-4efb-98e5-6fc43a455795)