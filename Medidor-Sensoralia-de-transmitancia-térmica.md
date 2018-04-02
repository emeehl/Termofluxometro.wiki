### Consideracions teóricas.
A aparición de normativas reguladoras como o CTE, a Certificación Enerxética de Edificios, o RITE, etc, que obrigan ao cumprimento duns mínimos, fai que os técnicos encargados da realización de proxectos deban ter unha maior preparación teórica e práctica en relación coas medicións en obra. A transmitancia térmica é un dos valores máis problemáticos de medir se non se quere estimar mediante valores obtidos de táboas.

En edificacións xa construídas e particularmente nas construídas nos anos 70 e 80 o único xeito de ter unha estimación da transmitancia é medila por algún dos métodos directos ou indirectos. O noso termofluxómetro emprega o método indirecto de temperaturas múltiples, que consiste en estimar o fluxo de calor a partir da temperatura ambiente exterior e as temperaturas interiores de superficie e ambiental.

Se consideramos o caso simple dunha parede exterior como a da figura, existe un fluxo de calor por unidade de área dende o interior ao exterior. No rexime estacionario, o fluxo que chega á superficie interior é igual ao que atravesa a parede. Para calcular o fluxo que chega á superficie interior é preciso ter a diferencia de temperaturas interiores e o coeficiente de convección interior que facilita o CTE:

<p align="center"><img src="http://latex.codecogs.com/gif.latex?%5Cinline%20Q/A%20%3D%20%28T_%7Bi%7D%20-%20T_%7Bsi%7D%29%20%5Ccdot%20h_%7Bci%7D"></p>

O fluxo que atravesa a parede depende do coeficiente de transmisión térmica e a diferencia de temperaturas entre o interior e o exterior:

<p align="center"><img src="http://latex.codecogs.com/gif.latex?%5Cinline%20Q/A%20%3D%20%28T_%7Bi%7D%20-%20T_%7Be%7D%29%20%5Ccdot%20U"></p>

Idealmente, no rexime estacionario, os fluxos de calor que chegan á cara interior da parede e que atravesan á mesma, son iguais. Polo tanto, ao igualar ambas expresións e despexar, podemos obter o U-valor:

<p align="center"><img src="http://latex.codecogs.com/gif.latex?%5Cinline%20%5CLARGE%20U%20%3D%20%5Cfrac%20%7BT_i%20-%20T_%7Bsi%7D%7D%20%7BT_i%20-%20T_e%7D%20%5Ccdot%20h_%7Bci%7D"></p>

Para asegurarnos que a medición é correcta e estamos o máis cerca posible dunha situación estacionaria, debemos tomar só valores cando a diferencia entre as temperaturas exterior e interior (ambiente) sexa maior de 15 ºC e ao longo dun número suficiente de horas. Os valores tomados cando da diferencia de temperaturas é inferior aos 15 ºC, débense desbotar.

<p align="center"><img src="https://www.construction21.org/espana/data/sources/users/11/images/diagrama-variables.jpg"></p>


### Termofluxómetro sensoralia.

O noso medidor de transmitancia térmica está integramente realizado con HW e SW libre. A escolla feita para desenvolvelo foi (a) un ordenador RaspberryPi que actúa como receptor de datos e que en base aos mesmos, calcula o valor-U, (b) varios sensores de temperatura DS18b20 e (c) polo menos dous módulos ESP8266 que recollen os valores de temperatura e os envían por WiFi á RaspberryPi.

Na fotografía seguinte obsérvanse os sensores de temperatura DS18b20 conectados a un dos módulos ESP8266. Este módulo é un microchip de baixo custo que implementa toda a pila do protocolo TCP/IP e que pode ser programado en varias linguaxes de programación, entre elas o C de Arduíno. Este microchip está sendo moi empregado en dispositivos de Internet das Cousas (IdT ou IoT polas súas siglas en inglés) polo seu pequeno tamaño, facilidade de programación e baixo prezo. Existen diversos encapsulados do microchip para flexibilizar o seu uso en todo tipo de aplicacións.

Cada un dos sensores (exterior e interior) está constituído por un módulo ESP8266 conectado a un ou varios sensores de temperatura e programado de xeito que se conecte á rede WiFi proporcionada pola RaspberryPi para a transmisión das temperaturas. Os scripts do módulo ESP8266 están dispoñibles neste repositorio de GitHub.

<p align="center">[[images/sensor.temperatura.exterior.detalle.jpg]]</p>

A seguinte fotografía mostra a Raspberry que xestiona a conexión WiFi así como os datos proporcionados polos sensores interior e exterior. A RaspberryPi está preparada para (a) conectarse á rede mediante cable ethernet, en caso de existir, (b) xerar unha rede WiFi para por a disposición dos sensores exteriores e (c) xestionar os datos de temperatura. O script que xestiona a recepción e emisión de datos está dispoñible neste repositorio GitHub.

<p align="center">[[images/Raspi.montada.co.alimentador.lipo.lado.esquerdo.cerca.jpg]]</p>

A RaspberryPi envía periodicamente (cada 10 minutos por defecto) os valores-U calculados a [esta](https://thingspeak.com/channels/254433) canle de ThingSpeak a fin de observar como evoluciona o valor-U ao longo do tempo e valorar a variación da transmitancia. Do mesmo xeito, a RaspberryPi ten instalado un servidor MQTT que permite enviar mensaxes a outros dispositivos como táblets ou teléfonos. Pódese observar na seguinte imaxe un exemplo de aplicación que recibe valores-U cada minuto e cada dez minutos. Este exemplo permite tamén interactuar coa Raspberry, a fin de empezar a medir ou parar cando o operador do dispositivo desexe.

