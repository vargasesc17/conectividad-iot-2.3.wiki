## A. Archivo de Configuración

`challenge-conectividad-2.3.pkt`

Archivo de Cisco Packet Tracer con la topología completa: los tres nodos de monitoreo, la infraestructura celular, el broker MQTT y el equipo de las autoridades, con toda la configuración de red aplicada.

> Nota para la ejecución: al abrir el archivo, el broker MQTT requiere configuración manual antes de que el sistema opere, ya que su estado no persiste entre ejecuciones:
> - En Broker-MQTT, pestaña Programming, ejecutar el proyecto del broker.
> - Desde Desktop → MQTT Broker, habilitar el servicio y crear el usuario autorizado.
> - Ejecutar el programa de cada nodo.
> - En PC-Autoridades, ejecutar el cliente, conectarse al broker y suscribirse a sabanacentro/#.

## B. Código fuente

### B.1 Nodos publicadores

`main-nodo-neusa.py`, `main-nodo-cogua.py`, `main-nodo-tomine.py`

Programas de los tres nodos. El código es idéntico salvo por las constantes `PUNTO` y `PRESION_KPA`. Reproducido íntegramente en la sección Código Fuente de los Nodos.

### B.2 Tablero de monitoreo

`script-tablero.js`

Modificación de la interfaz gráfica del cliente MQTT suscriptor. Sustituye la función message_received() del archivo [gui]script.js de la plantilla original.

## C. Diagrama

`ecosistema-iot.png` — Diagrama del ecosistema con sus cinco componentes, según se documenta en la wiki.