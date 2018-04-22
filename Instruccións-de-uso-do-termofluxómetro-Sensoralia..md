## Instruccións de uso do termofluxómetro Sensoralia.

### Conectar a Raspberry Pi.

Para conectar a Raspberry Pi é necesario introducir en primeiro lugar a tarxeta SD previamente cargada coa [distribución proporcionada por Sensoralia aquí](https://drive.google.com/drive/folders/1YLrwL58STD2TAhg0McytdqQLdp-UYFTI?usp=sharing). A tarxeta SD contén o sistema operativo (SO) necesario para iniciar á Raspberry, así como o software necesario para recoller as temperaturas e procesalas. Aliméntase a Raspberry e déixase iniciar o sistema uns segundos. Para alimentar a Raspberry pódese
conectar á rede eléctrica ou mediante unha batería externa, como é o noso caso. Na fotografía inferior móstrase a Raspberry montada sobre un shield que controla á batería externa.

<p align="center">[[images/Raspi.montada.co.alimentador.lipo.lado.dereito.jpg]]</p>

O software que acompaña ao sistema operativo inicia automaticamente un script que se encarga de recibir as temperaturas enviadas polos sensores, así como xestionar os resultados e comunicarse con outros dispositivos externos. Non é preciso facer nada máis na Raspberry que asegurarse de que ten a SD e encender. Se fose preciso interactuar con ela, pódese facer tanto por SSH como cun cliente VNC no enderezo 192.168.3.1 da rede que xenera, que por defecto ten o SSID RaspiWiFi.

### Conectar os sensores de temperatura.
Cada sensor de temperatura está formado por un microchip ESP8266 conectado a unha batería lipo mediante un regulador de carga. Na seguinte imaxe móstranse dous destes sensores desmontados (por un lado o microchip e por outro o regulador xunto coa batería).

<p align="center">[[images/esp8266.duas.vistas.alimentacion.superior.jpg]]</p>

O módulo ESP8266 leva cargado un script que se encarga de conectarse automaticamente á rede creada pola Raspberry e enviar periodicamente os valores de temperatura que vai lendo nos sensores. O script é lixeiramente diferente se vai ir cargado no sensor exterior ou no interior. Por iso hai que ter coidado de non confundir un co outro. Os sensores de temperatura son de tipo DS18b20, encapsulados nunha carcasa metálica e unidos a unha mangueira que facilita a conexión ao microchip ESP8266. Na imaxe inferior móstrase un detalle do sensor interior, na que se ven por un lado os DS18b20 encapsulados e polo outro o ESP8266 conectado ás mangueiras.

<p align="center">[[images/sensor.temperatura.exterior.detalle.jpg]]</p>

O sensor exterior pode ter un ou varios DS18b20 conectados (vanse tratar como varias medidas dunha mesma temperatura), sen embargo o sensor interior debe ter polo menos catro DS18b20. A razón disto é que polo menos tres dos DS18b20 deben estar en contacto coa cara interior do cerramento e o outro debe medir a temperatura ambiente interior. Na imaxe inferior móstrase un exemplo de como se deben dispor os sensores de temperatura do sensor interior. As distancias entre os sensores en contacto coa parede deben ser maiores e a do sensor de temperatura ambiente debe ser a maior posible en relación coa cara interior do cerramento.

<p align="center">[[images/sensor.temperatura.interior.detalle.de.esp8266.jpg]]</p>

Por outra banda, é recomendable asegurar o contacto térmico entre os sensores e a parede, empregando algún tipo de masilla adhesiva que asegure que o sensor permanecerá pegado todo o tempo necesario e que mellore o contacto térmico. Pódese empregar para isto masillas estilo Blu-tack.

Na seguinte imaxe pódense ver os elementos que constitúen o termofluxómetro:
: (a) sensor exterior (dereita)
: (b) unidade de proceso (Raspberry Pi, centro)
: (c) sensor interior (esquerda)
: (d) dispositivo Android (abaixo)

<p align="center">[[images/Elementos.termofluxometro.jpg]]</p>

### Habilitar a recepción de temperaturas.
Para que tanto o sensor interior como o exterior funcionen, só é preciso que a batería estea conectada e teña algo de carga. O script cárgase inmediatamente e empeza a enviar temperaturas. Por outra banda, aínda que se acabe de encender a Raspberry, non vai xestionar as temperaturas até que se lle indique dende un dispositivo externo como unha tablet ou un teléfono móbil. O dispositivo externo debe habilitarse na rede da Raspberry Pi para poder controlala. Na imaxe seguinte móstrase un exemplo de app android que habilita o script e recibe periodicamente os valores-U.

<p align="center">[[images/photo5807513447913598142.jpg]]</p>

Neste exemplo vese o botón de on/off, que habilita a recepción e procesamento dos datos de temperatura. Mentres o botón estea en off, a Raspberry non poderá acceder ao canal no que se comunican as temperaturas. Unha vez habilitada mediante o estado de on, a Raspberry calculará periodicamente os valores da transmitancia, enviará os valores 10-minutais ao canal de ThingSpeak e tamén ao canal MQTT que escoita a app. No exemplo da figura anterior vese o último valor 10-minutal dunha proba, así como último valor minutal. Ningún dos valores é dunha proba real.

Pode haber un número indeterminado de dispositivos conectados ao canal MQTT da Raspberry. Só é necesario descargar a app android MQTT Dash e definir os canais aos que se vai conectar. Noutra páxina desta Wiki indícase como conectarse aos canais de ordes e de recepción de valores-U minutais e 10-minutais.