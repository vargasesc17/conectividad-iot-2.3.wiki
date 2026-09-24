## Asignación de Direcciones por DHCP

**Objetivo:** Comprobar que los nodos obtienen dirección automáticamente al asociarse a la red celular.

**Procedimiento:** Inspección de la interfaz 3G/4G Cell0 de cada nodo tras la asociación.

Resultado esperado: Los tres nodos con dirección dentro del rango `172.16.1.x` y gateway `172.16.1.1`.

<img width="1000" height="380" alt="Screenshot 2026-09-24 at 10 21 20" src="https://github.com/user-attachments/assets/96d89939-a654-43f2-8492-be19517f5cb9" />

## Establecimiento de Conexión MQTT

**Objetivo:** verificar que los nodos se autentican correctamente contra el broker.

**Procedimiento:** ejecución del programa de un nodo e inspección de su salida.

**Resultado observado:* `[CONNECT] Success: Connected to broker at 192.168.1.102.`

Esta confirmación corresponde a la recepción del paquete CONNACK con código de retorno 0. El intercambio completo —CONNECT con credenciales, CONNACK con el resultado— queda registrado en el log de eventos del broker.


<img width="475" height="49" alt="Screenshot 2026-09-24 at 10 24 50" src="https://github.com/user-attachments/assets/d3d43e20-ffa0-4692-9f3e-b07a4a340966" />

## Publicación de telemetría

**Objetivo:** comprobar que cada nodo publica sus cinco variables en los tópicos correspondientes a su punto de monitoreo.

**Resultado observado en la salida del Nodo-Neusa:**

```
[PUBLISH] Success: Published message '18.79' to topic 'sabanacentro/neusa/temp_ambiente' with QoS level 0.
[PUBLISH] Success: Published message '89.63' to topic 'sabanacentro/neusa/humedad' with QoS level 0.
[PUBLISH] Success: Published message '8.14' to topic 'sabanacentro/neusa/temp_agua' with QoS level 0.
[PUBLISH] Success: Published message '55812.16' to topic 'sabanacentro/neusa/luz' with QoS level 0.
[PUBLISH] Success: Published message '70.0' to topic 'sabanacentro/neusa/presion' with QoS level 0.
```
Los tópicos corresponden literalmente al esquema jerárquico documentado, y los valores se encuentran dentro de los rangos climatológicos definidos para la región.

<img width="1166" height="128" alt="Screenshot 2026-09-24 at 10 27 29" src="https://github.com/user-attachments/assets/e02a786e-2bc6-4bcf-bbb1-14ebd49dc230" />

## Estado del broker

**Objetivo:** verificar que el broker gestiona correctamente los clientes conectados y sus suscripciones.

**Procedimiento:** inspección de la interfaz de administración del broker con el sistema en operación.

**Resultado esperado:**

- Clients: cuatro clientes conectados — los tres nodos publicadores y el tablero suscriptor.
- Subscriptions: la suscripción activa del tablero al tópico sabanacentro/#.
- Event Log: el flujo de paquetes CONNECT, CONNACK, SUBSCRIBE, SUBACK y PUBLISH.

<img width="1129" height="387" alt="Screenshot 2026-09-24 at 10 30 44" src="https://github.com/user-attachments/assets/3903a267-a9f7-4d45-abd1-e9478c24e528" />
<img width="1136" height="250" alt="Screenshot 2026-09-24 at 10 32 28" src="https://github.com/user-attachments/assets/51615c8f-781c-44af-861b-29a8198b479e" />
<img width="1160" height="438" alt="Screenshot 2026-09-24 at 10 34 22" src="https://github.com/user-attachments/assets/3bc2a7c6-4740-42b7-88da-f5ba2cccee8b" />

## Suscripción mediante comodín

**Objetivo:** validar que una única suscripción con comodín multinivel entrega al tablero las publicaciones de todos los nodos.

**Procedimiento:* suscripción del tablero al tópico sabanacentro/# y observación de los mensajes recibidos.

**Resultado observado**

```json
{"topic":"sabanacentro/neusa/temp_ambiente","payload":"17.63"}
{"topic":"sabanacentro/neusa/humedad","payload":"89.54"}
{"topic":"sabanacentro/neusa/temp_agua","payload":"11.33"}
{"topic":"sabanacentro/neusa/luz","payload":"97208.81"}
{"topic":"sabanacentro/neusa/presion","payload":"70.0"}
```

El tablero recibe las publicaciones de los tres puntos de monitoreo sin haber declarado ninguno de ellos explícitamente, lo que confirma el funcionamiento del comodín y valida la propiedad de escalabilidad del esquema: un nuevo punto de monitoreo sería recibido automáticamente, sin modificar la suscripción.

<img width="1157" height="371" alt="Screenshot 2026-09-24 at 10 36 48" src="https://github.com/user-attachments/assets/891f47fe-0507-4533-b378-865fe5e947b2" />

## Tablero de Monitoreo consolidado

**Objetivo:** comprobar que el sistema presenta a las autoridades el estado de los tres puntos críticos de forma legible y actualizada.

**Resultado observado:** la tabla muestra las cinco variables en filas y los tres puntos de monitoreo en columnas, con el último valor recibido de cada combinación y su unidad correspondiente. Los valores se actualizan conforme llegan las publicaciones, con la periodicidad de diez segundos configurada en los nodos.

Esta vista constituye la evidencia principal del sistema: es el resultado visible del recorrido completo del dato, desde la composición de la lectura en cada nodo hasta su presentación al usuario final, atravesando la red celular, el gateway, el backbone y el broker.

<img width="1172" height="448" alt="Screenshot 2026-09-24 at 10 38 10" src="https://github.com/user-attachments/assets/c9fd3292-8fb3-4266-a0f1-b78c3dec091e" />

