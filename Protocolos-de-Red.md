## Panorama

Se emplean en el sistema dos protocolos de aplicación, cada uno en una parte distinta del recorrido del dato.

| **Tramo** | **Protocolo** | **Modelo** | **Rol en el Sistema** | 
| :-- | :-- | :-- | :-- |
| Nodos -> Plataforma | **MQTT** | Publicación/Suscripción | Transporte de telemetría desde el campo |
| Plataforma -> Usuario Final | **HTTP** | Petición/Respuesta | Acceso al tablero de control |

Ambos operan sobre **_TCP/IP_**, que provee el transporte confiable y el direccionamiento subyacente.

## MQTT

MQTT (Message Queuing Telemetry Transport) es un protocolo de mensajería ligero diseñado específicamente para dispositivos con recursos limitados y redes de ancho de banda restringido o poco confiables. Opera sobre TCP en el puerto 1883 (sin cifrado) o 8883 (sobre TLS).

Su característica principal es el modelo publicación/suscripción, que desacopla a los emisores de los receptores. En lugar de que un nodo envíe datos directamente a un destinatario, los publica en un tópico —una etiqueta jerárquica que identifica el tipo de información— y un intermediario, el broker, se encarga de entregarlos a todos los clientes suscritos a ese tópico.

### Por qué es adecuado para el reto

- **Desacoplamiento entre nodos y consumidores.** Los nodos de monitoreo no necesitan conocer cuántos tableros existen, ni sus direcciones, ni si están encendidos. Publican y siguen operando. Esto es esencial en un sistema que debe escalar: si mañana la CAR quiere su propio tablero además del de la alcaldía, se suscribe a los tópicos existentes sin que ningún nodo en campo tenga que ser reprogramado o siquiera visitado.
- **Eficiencia en el uso de la red.** La cabecera de un mensaje MQTT es de sólo unos bytes. En una red LPWAN, con ancho de banda limitado y un esquema de consumo energético donde cada byte significa batería, es útil en este caso.
- **Conexión persistente.** MQTT mantiene una sesión abierta sobre la cual se publican sucesivos mensajes.
- **Tolerancia a enlaces intermitentes.** El protocolo contempla explícitamente la pérdida de conectividad: define niveles de calidad de servicio (QoS) que garantizan la entrega con distintos grados de certeza, y mecanismos como Last Will and Testament que permiten al broker notificar a los suscriptores cuando un nodo se desconecta de forma inesperada. En un despliegue rural con cobertura celular variable, esta resiliencia no es un lujo.
- **Orientación a telemetría.** MQTT fue concebido para el caso de uso que este sistema representa: muchos dispositivos reportando lecturas periódicas hacia un punto central. No se está forzando un protocolo genérico a un problema específico, sino aplicando la herramienta diseñada para él.

### Implementación en el sistema

Se definen 3 roles en la arquitectura:

- **Publicadores:** Estos son los nodos de monitoreo. Cada nodo establece una conexión con el broker al iniciar, y en cada ciclo de medición, publica el valor de sus cinco variables en los tópicos correspondientes a su ubicación. Los nodos solo publican: no se suscriben a nada en la configuración actual.
- **Broker:** Es la plataforma IoT. Aloja el servicio que recibe todas las publicaciones, las almacena y las distribuye a los suscriptores. Es el único componente que conoce simultáneamente a todos los nodos y a todos los consumidores.
- **Suscriptor:** Es el tablero de control. Se suscribe para recibir las actualizaciones de las mediciones y notificarlas a las autoridades locales y demás.

Es importante aclarar que este protocolo también permite comunicación bidireccional, por lo que el tablero de control podría enviarle señales a los nodos, habilitando acciones remotas como desactivar una alarma física, forzar una lectura inmediata o ajustar el intervalo de publicación. Esta capacidad existe en la arquitectura y se documenta como trabajo futuro, no como funcionalidad validada.

## HTTP

HTTP cubre el último tramo, entre la plataforma y el observador humano. Las autoridades acceden al tablero desde un navegador web en un equipo conectado a la red, sin necesidad de instalar software especializado.

## Otros protocolos de soporte

- **DHCP:** para la asignación automática de direcciones IP a los nodos al conectarse a la red celular. Esto evita tener que preconfigurar manualmente cada dispositivo antes de su despliegue en campo, un detalle relevante cuando se contempla escalar a decenas de nodos.
- **TCP/IP:** base de transporte y direccionamiento para ambos protocolos de aplicación.
- **ICMP:** utilizado durante la fase de validación para verificar la conectividad entre segmentos de red antes de probar los protocolos de aplicación.

## Consideraciones de seguridad

La implementación validada utiliza autenticación por usuario y contraseña para el registro de los nodos contra la plataforma, mecanismo que impide que un dispositivo no autorizado publique datos falsos en el sistema.

Es importante señalar lo que la implementación actual no incluye: el tráfico MQTT viaja sin cifrar en el puerto 1883, y el acceso al tablero no emplea HTTPS. En un despliegue real sobre infraestructura pública, ambos tramos deberían protegerse con TLS —MQTT sobre 8883 y HTTPS para el tablero— dado que se trata de información que alimenta decisiones de racionamiento de agua, y su manipulación podría tener consecuencias sobre la población. Esta limitación se recoge en la sección correspondiente del documento.