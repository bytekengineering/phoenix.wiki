## Introducción
En este tutorial vamos a ver paso a paso cómo configurar Arduino desde 0 y cómo subir un primer programa de prueba para ver que todo está bien.
## Instalar Arduino
1. Comenzamos descargando Arduino desde el siguiente [enlace](https://www.arduino.cc/en/Main/Software). Seleccionamos el instalador que corresponda en función del sistema operativo y arquitectura de nuestro ordenador.
![](https://github.com/bytekengineering/phoenix/blob/master/tutorial_configurar_arduino/arduino1.PNG)  
2. Una vez descargado, ejecutamos el fichero y seguimos el proceso de instalación. Seleccionamos las opciones que nos interesen instalar, la ruta donde se instalará...  
![](https://github.com/bytekengineering/phoenix/blob/master/tutorial_configurar_arduino/arduino2.png)  
y vamos avanzando por las ventanas hasta completar el proceso.  
![](https://github.com/bytekengineering/phoenix/blob/master/tutorial_configurar_arduino/arduino3.png)  
## Configurar Arduino
3. Por defecto, la tarjeta NodeMCU (la que usa **bytek phoenix**) no está incluida, por lo que tendremos que añadirla. Para ello vamos a _Archivo>Preferencias_ y en "Gestor de URLs Adicionales de Tarjetas" pegamos la siguiente URL. `http://arduino.esp8266.com/stable/package_esp8266com_index.json`  
![](https://github.com/bytekengineering/phoenix/blob/master/tutorial_configurar_arduino/arduino4.png)  
4. Vamos a _Herramientas>Placa>Gestor de Tarjetas..._ y en el buscador escribimos 'esp8266'. Instalamos el paquete "**esp8266** by **ESP8266 Community**"  
![](https://github.com/bytekengineering/phoenix/blob/master/tutorial_configurar_arduino/arduino5.png)  
## Subir "Hola Mundo!"
5. Escribimos el siguiente código. Es un blink, y el LED que viene en la tarjeta NodeMCU empezará a parpadear con duración de 1 segundo cada encendido/apagado una vez lo hayamos subido.  
`void setup() {`  
`  pinMode(D0, OUTPUT);`  
`}`  
` `  
`void loop() {`  
`  digitalWrite(D0, HIGH);`  
`  delay(1000);`  
`  digitalWrite(D0, LOW);`  
`  delay(1000);`  
`}`  
6. Conectamos vía USB la tarjeta **bytek phoenix** al ordenador. En _Herramientas>Placa_ seleccionamos NodeMCU 1.0. En _Herramientas>Puerto_ seleccionamos el puerto en el que está conectado la tarjeta **bytek phoenix**.  
![](https://github.com/bytekengineering/phoenix/blob/master/tutorial_configurar_arduino/arduino6.png)  
7. Por último, subimos el programa.  
![](https://github.com/bytekengineering/phoenix/blob/master/tutorial_configurar_arduino/arduino7.png)  
## Resultado
![](https://github.com/bytekengineering/phoenix/blob/master/tutorial_configurar_arduino/blinkphoenix.gif)  