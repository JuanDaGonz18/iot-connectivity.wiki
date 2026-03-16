## Concepto de Internet de las Cosas

El **Internet de las Cosas (IoT)** se refiere a la interconexión de dispositivos físicos que recopilan, transmiten y procesan datos a través de internet. Estos dispositivos pueden incluir sensores, actuadores, microcontroladores y sistemas de software que permiten automatizar procesos y generar información útil a partir del entorno físico.

Los sistemas IoT se utilizan en múltiples áreas como ciudades inteligentes, agricultura inteligente, monitoreo ambiental, salud digital y automatización industrial.

Una arquitectura IoT típica está compuesta por varios elementos que trabajan en conjunto para permitir la comunicación y el procesamiento de la información.

## Componentes del ecosistema IoT del proyecto

El sistema propuesto incluye los siguientes componentes principales:

### Sensores

Los sensores son dispositivos encargados de medir variables físicas del entorno. En este proyecto se utilizan sensores de partículas **PM2.5**, los cuales detectan la concentración de material particulado presente en el aire.

Estos sensores recopilan datos de manera periódica para permitir un monitoreo constante de la calidad del aire.

### Microcontroladores

Cada sensor se conecta a un microcontrolador, como un **ESP32 o Arduino**, el cual procesa los datos obtenidos y se encarga de enviarlos a través de la red.

El microcontrolador actúa como el elemento de control del nodo sensor.

### Red de comunicación

La red permite transmitir los datos desde los sensores hacia otros dispositivos del sistema. En este proyecto se utiliza una red inalámbrica que conecta los nodos sensores con un gateway o punto de acceso.

### Gateway

El gateway funciona como un intermediario entre los dispositivos IoT y los sistemas de procesamiento de datos. Recibe la información enviada por los sensores y la transmite hacia un servidor o plataforma IoT.

### Plataforma IoT

La plataforma IoT es el sistema donde los datos se almacenan, procesan y visualizan. Esta plataforma permite analizar los datos y generar reportes o alertas sobre la calidad del aire.

### Aplicaciones de usuario

Los usuarios pueden acceder a la información recopilada mediante aplicaciones o dashboards que muestran los datos de forma clara y comprensible.
