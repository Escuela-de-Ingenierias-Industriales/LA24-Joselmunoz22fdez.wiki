
  Como objetivo  principal de este artículo es describir los conocimientos aprendidos y mi experiencia durante el proyecto del
"Piero". Este proyecto se centra en la creación y el progreso del Piero, así como la implementación de programas que le permitan recorrer un camino ya preestablecido, así como salir del aula. También se le ha implementando una navegación reactiva, es decir que mientras se realizando la trayectoria sea capaz de esquivar objetos.

# Montaje de Robot Piero 
  Los miembros que pertenecen al grupo 17, hemos montado individualmente un Piero propio. Siguiendo para nuestro caso, el montaje descrito en el siguiente documento. Además de seguir los enseñado en clase, como proyecto personal, he implementado un esquema  propio  para los diferentes bloques usados. Ha este proyecto lo hemos denominado " Final Project".

### Puertos de Arduino Mega 2560
![Pines Arduino Mega 2560 Rev3](https://lab.bricogeek.com/assets/10/Pinout-Mega2560rev3_latest.png)

## Alimentación de circuitos 
Para alimentar todo el sistema del Piero vamos a utilizar una fuente de tensión de 12 V y para ello usaremos tres pilas de 4 V en serie. Para conocer la carga de la bateria usada vamos añadir un multímetro para ver por un display la tensión de la bateria y un medidor de tensión que irá conectado al Arduino.

  ## Sonars 
  Para nuestro Piero se han escogido dos sensores ultrasonidos US-016 , el cual cuanta con 5 pines: Vcc (alimentación 5V),
  Range (alimentación 3V), Out (salida analógica) y Gnd (conectada a tierra).
  ![](https://github.com/user-attachments/assets/c5cc2bf4-af3b-4ca8-bf87-d0f26b45caae)

## Motores 
Para el Piero se han usado dos motores con encoders incorporados mediante el módulo L298N. Dicho motores necesitan una  alimentación de 12 V que como hemos dicho antes. En la siguiente imagen se pueden observar tanto el esquema de alimentación como el de los motores.
![](https://github.com/user-attachments/assets/e8439ba3-9fba-4890-902f-90ffcea61b91)

## Led
Ahora mostraremos la conexión del led RGB usado en el Piero: 
  ![](https://github.com/user-attachments/assets/d6dd5988-c9a2-416b-8084-4a7be0a593ac)