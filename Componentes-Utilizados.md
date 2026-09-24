## Componentes en la topología

| **Cantidad** | **Componente** | **Función en el sistema** |
| :--: | :--: | :-- |
| 3 | MCU-PT | Nodos de monitoreo: adquisición, procesamiento y publicación MQTT |
| 3 | PT-IOT-NM-3G/4G | Módulo de conectividad celular para cada MCU |
| 1 | Cell Tower | Punto de acceso radioeléctrico de la red celular |
| 1 | PT-CELL-NM-1CX | Módulo coaxial de la torre hacia el núcleo de red |
| 1 | Central Office Server | Núcleo de la red de operadora: DHCP y frontera entre segmentos |
| 1 | Switch-PT | Conmutación en el segmento de infraestructura |
| 1 | Server-PT | Plataforma IoT: broker MQTT, Registration Server y tablero HTTP |
| 1 | PC-PT | Equipo de las autoridades para acceso al tablero |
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

Se incorporó un equipo independiente para el acceso al tablero, en lugar de consultarlo desde el propio servidor. La razón es de fidelidad arquitectónica: el ecosistema IoT distingue explícitamente entre la plataforma y el observador, y validar el acceso desde un dispositivo separado comprueba que el tablero es efectivamente alcanzable a través de la red, no solo localmente.

## Sobre los sensores

Los sensores conectados a cada nodo —dos de temperatura, uno de humedad y un fotosensor— reflejan la arquitectura de medición del sistema, pero no son la fuente de los valores publicados en la simulación. Packet Tracer no dispone de sensor de presión atmosférica, y su modelo de ambiente simulado no generó lecturas utilizables durante las pruebas, por lo que los valores se generan en el código de cada nodo dentro de los rangos documentados para la región. El detalle de esta decisión y su justificación se recogen en las secciones de retos y de limitaciones. Se incluyó en la topología para mantener la coherencia visual entre el diagrama y la arquitectura propuesta.