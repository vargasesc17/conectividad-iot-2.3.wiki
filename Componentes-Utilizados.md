## Componentes en la topología

| **Cantidad** | **Componente** | **Función en el sistema** |
| :--: | :--: | :-- |
| 3 | MCU-PT | Nodos de monitoreo: adquisición, procesamiento y publicación MQTT |
| 3 | PT-IOT-NM-3G/4G | Módulo de conectividad celular para cada MCU |
| 1 | Cell Tower | Punto de acceso radioeléctrico de la red celular |
| 1 | PT-CELL-NM-1CX | Módulo coaxial de la torre hacia el núcleo de red |
| 1 | Central Office Server | Núcleo de la red de operadora: DHCP y frontera entre segmentos |
| 1 | Switch-PT | Conmutación en el segmento de infraestructura |
| 2 | Server-PT (Broker-MQTT), otro Gateway | Plataforma IoT: broker MQTT |
| 1 | PC-PT | Tablero: cliente MQTT suscriptor |
| 12 | Sensores | Cuatro por nodo: dos de temperatura, uno de humedad, un fotosensor |

## Justificación de la selección de los componentes

### MCU-PT 

Packet Tracer ofrece dos plataformas programables: la MCU-PT (microcontrolador) y la SBC-PT (single-board computer). Se eligió la MCU-PT porque representa fielmente el dispositivo real del Challenge —un ESP32— y porque el enunciado del Challenge prohíbe explícitamente el uso de Raspberry Pi, que es lo que la SBC-PT modela. Mantener la correspondencia entre la simulación y el prototipo físico permite que las conclusiones de esta actividad sean trasladables al sistema real.

### Módulo 3G/4G en vez de WiFi

La decisión de dotar a los nodos de conectividad celular (PT-IOT-NM-3G/4G) y no inalámbrica local (PT-IOT-NM-1W) es la materialización de la justificación de red expuesta anteriormente: los puntos críticos están dispersos a escala regional, fuera del alcance de cualquier WLAN. Esta elección fue además el resultado de un rediseño durante la implementación, documentado en la sección de retos.

### Cell Tower y Central Office Server

Estos dos componentes conforman conjuntamente el gateway del ecosistema. La torre provee el acceso radioeléctrico a los nodos; el servidor de central provee el direccionamiento (DHCP), la autorización de acceso externo y el enrutamiento entre el segmento de campo y el de infraestructura.

Cabe señalar que el Central Office Server, pese a llamarse "server", no es un servidor de aplicaciones: en la arquitectura de Packet Tracer modela el núcleo de red de un operador de telecomunicaciones. El servidor de aplicaciones del sistema es el Server-PT.

### Switch

El switch conmuta entre el núcleo de red, la plataforma y el equipo de las autoridades. Al operar en capa 2, no requiere configuración: reenvía tramas dentro del mismo segmento sin necesidad de definir rutas ni mapeos de puertos. Esta simplicidad fue determinante para su elección frente al Cloud-PT, según se detalla en la sección de retos.

### PC como el usuario final

El equipo de las autoridades no es un mero visualizador: es un cliente MQTT de pleno derecho que se autentica contra el broker, emite su propia suscripción y recibe las publicaciones enrutadas hacia él.

Se eligió un PC-PT y no un segundo servidor porque el rol de suscriptor no requiere servicios de red propios, y porque representa fielmente el escenario real: un equipo de escritorio en una oficina administrativa desde el cual se consulta el estado de los puntos de monitoreo.

Su presencia en la topología permite además validar el ciclo completo de publicación/suscripción. Con solo publicadores, la demostración quedaría incompleta: se comprobaría que los mensajes llegan al broker, pero no que este los distribuye correctamente a quien se ha suscrito.

### Server-PT

El Server-PT genérico permite ejecutar Global Script Projects, mecanismo mediante el cual Packet Tracer provee la implementación del broker MQTT.

Conviene precisar que el broker no es un servicio preconfigurado del dispositivo, como lo son HTTP o DHCP, sino una aplicación que se despliega sobre él: el proyecto incluye la implementación del protocolo, su punto de entrada y una interfaz gráfica de administración. Esto tiene una consecuencia operativa —el estado del broker reside en la memoria del script en ejecución— que se documenta en la sección de limitaciones.

## Sobre los sensores

Los sensores conectados a cada nodo —dos de temperatura, uno de humedad y un fotosensor— reflejan la arquitectura de medición del sistema, pero no son la fuente de los valores publicados en la simulación. Packet Tracer no dispone de sensor de presión atmosférica, y su modelo de ambiente simulado no generó lecturas utilizables durante las pruebas, por lo que los valores se componen en el código de cada nodo dentro de los rangos documentados para la región.