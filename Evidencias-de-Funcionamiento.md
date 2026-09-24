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
