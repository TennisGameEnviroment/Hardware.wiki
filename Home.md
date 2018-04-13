Construcción del Control:

Sensores usados:

Joystick modelo KY-023:

 ![](https://github.com/TennisGameEnviroment/Hardware/blob/master/Joystick.png)

Acelerómetro de dos ejes:

![](https://github.com/TennisGameEnviroment/Hardware/blob/master/Acelerometro.png)
 
Circuito de Alimentación:
 
![](https://github.com/TennisGameEnviroment/Hardware/blob/master/Circuitodealimentacion.jpg)

De esta forma generamos la alimentación de 5V para el circuito de acondicionamiento y los 3V para los alimentar los sensores.


Circuito de acondicionamiento:

![](https://github.com/TennisGameEnviroment/Hardware/blob/master/circuitodeacondicionamiento.jpg)

![](https://github.com/TennisGameEnviroment/Hardware/blob/master/lm324.jpg)

a)	Instrumentación del Joystick

Entradas:
VCC = 3V
GND

Salidas:
Vx	Min: 0 V	Med: 1.42-1.43V	Max 2.86
Vy	Min: 0 V	Med: 1.42-1.43V	Max 2.86
Vz (botón)	Min: 0 V	Med: 0	Max 2.54

Para Vz se colocó una resistencia de PULL- UP de 15K. 
Por el comportamiento y rangos del Joystick y su calibración bastante lineal no se utilizaron los canales de acondicionamiento para este sensor.
b)	Instrumentación del Acelerómetro:
Entradas:
VCC = 3V
GND

SALIDAS
Vx	Min: 0 V	Med:1.14V	Max: 2.21
Vy	Min:0.13 V	Med:1.14V	Max:2.21

Ambos ejes del acelerómetro se conectaron al circuito de acondicionamiento.
Conexiones al DEMOQE (por PIN):

Joystick X	      PTA0
Joystick Y	      PTA1
Acelerómetro X	      PTA6
Acelerómetro Y	      PTA7
Joystick Z	      PTA3

Dentro de microprocesador se definió PTA2 como bit de entrada para usarlo como ENTER en el teclado.
Los canales analógicos pasaron por un ADC multiplexado de 12 bits. 
