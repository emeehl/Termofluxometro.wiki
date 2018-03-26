## Instruccións de uso do termofluxómetro Sensoralia.

### Conectar a Raspberry Pi.

Para conectar a Raspberry Pi é necesario introducir en primeiro lugar a tarxeta SD previamente cargada coa distribución proporcionada por Sensoralia aquí. A tarxeta SD contén o sistema operativo (SO) necesario para iniciar á Raspberry, así como o software necesario para recoller as temperaturas e procesalas. Aliméntase a Raspberry e déixase iniciar o sistema uns segundos. Para alimentar a Raspberry pódese
conectar á rede eléctrica ou mediante unha batería externa, como é o noso caso. Na fotografía inferior móstrase a Raspberry montada sobre un shield que controla á batería externa.

<p align="center">[[images/Raspi.montada.co.alimentador.lipo.lado.dereito.jpg]]</p>

O software que acompaña ao sistema operativo inicia automaticamente un script que se encarga de recibir as temperaturas enviadas polos sensores, así como xestionar os resultados e comunicarse con outros dispositivos externos. Non é preciso facer nada máis na Raspberry que asegurarse de que ten a SD e encender. Se fose preciso interarctuar con ela, pódese facer tanto por SSH como cun cliente VNC no enderezo 192.168.1.1 da rede que xenera, que por defecto ten o SSID RaspiWiFi.

###  Conectar os sensores de temperatura.

Cada sensor de temperatura está formado por un microchip ESP8266 conectado a unha batería lipo mediante un regulador de carga. Na seguinte imaxe móstranse dous destes sensores desmontados (por un lado o microchipo e por outro o regulador xunto coa batería).

