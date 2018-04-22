## Configurar a tablet para recibir datos de medición

### Descargar a app MQTT Dash
Na Play Store de Android hai dispoñibles varias apps que nos permiten acceder aos canais MQTT que proporciona o software instalado na Raspberry Pi. Entre as máis salientables están MQTT Dash, Linear MQTT Dashboard e IoT MQTT Panel. Nós imos instalar e configurar a primeira delas.

Por tanto, antes de seguir é preciso instalar na tablet ou móbil a aplicación MQTT Dash. Unha vez feito isto xa podemos empezar a configurar a mesma.

### Conectar a tablet á rede da Raspberry Pi

O elemento central do termofluxómetro é a Raspberry Pi, que se encarga de recibir os datos dos sensores de temperatura, procesalos e emitir os resultados de U-valor. Para xestionar o fluxo de información, a Raspi xenera unha rede wifi propia á que se debe conectar calquera dispositivo que queira emitir ou recibir información. No caso da tablet é necesario seleccionar entre as wifis dispoiñibles, a que ten como SSID 'RaspiWiFi' e loguearse coa chave 'P4ssw0rd' (ambas sen aspas).

Unha vez logueados na rede da Raspi e con todos os elementos encendidos, debemos configurar a app. Isto só é preciso facelo unha vez.

### Canais xerados pola Raspberry do termofluxómetro.

O servidor MQTT instalado na Raspi xestiona unha serie de canais para enviar ordes e recibir información. O principal canal é 'emeehl/transmitancia', que á súa vez dispón dos seguintes canais de recepción de información:
 
* Temperatura ambiente exterior: 'emeehl/transmitancia/SensorExterior/Ambiente'
* Temperatura parede exterior: 'emeehl/transmitancia/SensorExterior/Parede'
* Temperatura ambiente interior: 'emeehl/transmitancia/SensorInterior/Ambiente'
* Temperatura parede interior: 'emeehl/transmitancia/SensorInterior/Parede'

destes catro canais somente son necesarios o primeiro e os dous últimos. Aparte dos canais de recepcion de información, existe  outro canal para enviar os resultados, que á súa vez se dividen en:

* Resultados relativos ao último minuto: 'emeehl/transmitancia/resultados/minutal'
* Resultados relativos aos últimos dez minutos: 'emeehl/transmitancia/resultados/dezminutal'
* Resultados instantáneos: 'emeehl/transmitancia/resultados/instantaneo'
* Resultados do conxunto de datos até o momento: 'emeehl/transmitancia/resultados/resume'

Para interaccionar coa unidade de control e recibir datos nestes catro canais, é necesario enviar ordes ao canal disposto para iso:

* Ordes: 'emeehl/transmitancia/ordes'

as posibles ordes son: 'recibir', 'pausar', 'enviar', 'enviar1min', 'enviar10min', 'enviarResume', 'enviarInst'. Veremos enseguida como configurar a aplicación MQTT Dash.

### Configurar o canal principal
Ao abrir MQTT Das por primeira vez aparécenos unha pantalla en negro con dous botóns na esquina superior dereita: botón de información da aplicación e botónd e configuración de novas canles (tres puntos en vertical). Pulsamos no segundo e seleccionamos 'add'. A continuación apareceranos unha nova pantalla onde imos configurar os parámetros do servidor MQTT ao que nos queremos susbribir:

* Name: emeehl/transmitancia
* Address: 192.168.3.1
* Port: 1883 (deixamos o que está por defecto)

<p align="center">[[images/Configuracion.acceso.ao.canal.superior.jpg]]</p>

O resto das opcións podémolas deixar por defecto. Podemos decidir neste momento o tamaño dos pulsadores que imos ter na nosa aplicación, ou ben deixalo para máis adiante. En calquera caso é seleccionar entre 'small', 'medium' e 'large' entre as tres opcións que nos aparecen na parte de abaixo da pantalla. A nosa recomendación en canto a tamaño é 'medium' para dispositivos móbeis ou tablets de pequeno tamaño e 'medium' para tablets en xeral. Podemos tamén escoller a disposición en filas e columnas ou ben deixalas por defecto en auto.

<p align="center">[[images/Configuracion.acceso.ao.canal.inferior.jpg]]</p>

Finalmente pulsamos no icono de gardar configuración (imaxe dun disquete) e xa podemos empezar a configurar os botóns dentro do noso canal.

### Configurar botóns de ordes e paneis de información.

Imos configurar MQTT Dash para recibir temperaturas e valores de transmitancia, así como botóns para ordes. Un exemplo do aspecto final é o da imaxe a seguir. Para chegar a facer isto temos que premer primeiro no canal que acabamos de crear e a continuación engadir novos botóns premendo na esquina superior dereita (icono de tres puntos verticais) e seleccionando 'add'.

<p align="center">[[images/Aspecto.xeral.MQTT.Dash.jpg]]</p>

#### Configuracion do botón on/off

Este vai ser un botón que se activará ou desactivará ao pulsar. Seleccionaremos por tanto 'switch/botton' no tipo de elemento. A continuación accederemos a un novo menú, no que configuraremos tanto co canal ao que accede, como as accións que realiza o botón. As dúas imaxes seguintes son autoexplicativas. Non debemos esquecer gardar os cambios ao rematar.

<p align="center">[[images/Boton.on.off.canal.jpg]]</p>
<p align="center">[[images/Boton.on.off.ordes.jpg]]</p>

#### Configuracion de recepción de temperaturas

Imos configurar agora os dous paneis superiores da pantalla principal. Os que na imaxe xeral aparecen na parte superior e en cores azul e laranxa. Estes dos paneis mostran os valores de temperatura ambiente (exterior e interior) conforme se van recibindo dos sensores. Para crealos, en ambos casos engadimos un novo elemento á aplicación (esquina superior dereita, icono dos tres puntos verticais e seleccionar 'add'), nesta ocasión será do tipo 'text', xa que non disporá de interactividade. Só mostra información.

Para configurar a recepción de temperaturas ambiente tanto exterior como interior, debemos poñer a escoitar cada panel nos canais 'emeehl/transmitancia/SensorExterior/Ambiente' e 'emeehl/transmitancia/SensorInterior/Ambiente', tal como se mostra nas seguintes imaxes. Seleccionamos a cor na que queremos mostrar o texto e gardamos.

<p align="center">[[images/Temp.exterior.jpg]]</p>
<p align="center">[[images/Temp.interior.jpg]]</p>

#### Configuracion de recepción de U-valor minutal e dezminutal

Igual que no caso anterior, seleccionaremos engadir paneis de texto, aínda que nesta ocasión lles engadiremos un arco semicircular para indicar cal é a porcentaxe do máximo valor que se mostra en cada momento.

Para configurar o panel que mostra os valores medios en cada minuto pódese seguir as seguintes imaxes. O canal no que escoita é 'emeehl/transmitancia/resultados/minutal'

<p align="center">[[images/Resultados.1min.jpg]]</p>
<p align="center">[[images/Resultados.1min.display.jpg]]</p>

Para o caso dos valores correspondentes a 10 minutos, faise o mesmo coa diferenza de que o canal é 'emeehl/transmitancia/resultados/10minutal'.

<p align="center">[[images/Resultados.10min.canal.jpg]]</p>
<p align="center">[[images/Resultados.10min.display.jpg]]</p>

#### Configuracion de recepción de valor medio global

Para obter o valor medio calculado até o momento, temos que dotar de interactividade o novo panel. Para empezar creamos un panel como os dous anteriores. As seguintes imaxes ilustran a configuración. O canal que escoita é 'emeehl/transmitancia/resultados/resume'.

<p align="center">[[images/Resultados.resume.canal.jpg]]</p>
<p align="center">[[images/Resultados.resume.display.jpg]]</p>

A continuación, para dotar ao panel de interactividade, debemos engadir unha orde javascript. Para iso imos abaixo da pantalla e prememos en 'On Tap'. Aí nos aparecerá unha nova pantalla na que escribiremos o texto 'app.publish('emeehl/transmitancia/ordes', 'enviarResume', false, 0)'. Ilústrase nas imaxes inferiores.

<p align="center">[[images/Resultados.resume.ontap.jpg]]</p>
<p align="center">[[images/Resultados.resume.ontap.codigo.jpg]]</p>




