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

Packet Tracer incluye una implementación completa de MQTT 3.1.1, disponible como plantillas de proyecto tanto para el broker como para los clientes. La validación se realizó sobre esta implementación nativa, no sobre una abstracción del simulador.

Esto permite verificar en la práctica las características descritas en esta sección:

| Característica | Implementación |
| :-- | :-- |
| Puerto | 1883 (estándar MQTT sin cifrado) |
| Versión del protocolo | 3.1.1, declarada en el paquete CONNECT |
| Paquetes de control | CONNECT, CONNACK, PUBLISH, PUBACK, PUBREC, PUBREL, PUBCOMP, SUBSCRIBE, SUBACK, UNSUBSCRIBE, UNSUBACK, PINGREQ, PINGRESP, DISCONNECT |
| Niveles de QoS | 0, 1 y 2, con sus respectivos flujos de confirmación |
| Keepalive | 60 segundos, mediante PINGREQ/PINGRESP |

Los nodos de esta red publican con QoS 0 (at most once), apropiado para telemetría periódica: la pérdida ocasional de una lectura no compromete el sistema, dado que se emite una nueva a los pocos segundos, y evita el tráfico adicional de confirmación que suponen los niveles superiores. Un sistema que requiriera garantía de entrega —el tópico de alerta, por ejemplo— emplearía QoS 1 o 2.

El registro de eventos del broker y de los clientes permite observar el intercambio completo de paquetes, y en modo Simulation las PDUs MQTT son inspeccionables con el desglose de sus campos de control: tipo de paquete, nivel de QoS, indicadores DUP y RETAIN, y longitud restante.

## HTTP

HTTP cubre el último tramo, entre la plataforma y el observador humano. Las autoridades acceden al tablero desde un navegador web en un equipo conectado a la red, sin necesidad de instalar software especializado.

## Otros protocolos de soporte

- **DHCP:** para la asignación automática de direcciones IP a los nodos al conectarse a la red celular. Esto evita tener que preconfigurar manualmente cada dispositivo antes de su despliegue en campo, un detalle relevante cuando se contempla escalar a decenas de nodos.
- **TCP/IP:** base de transporte y direccionamiento para ambos protocolos de aplicación.
- **ICMP:** utilizado durante la fase de validación para verificar la conectividad entre segmentos de red antes de probar los protocolos de aplicación.

## Consideraciones de seguridad

La implementación emplea autenticación por usuario y contraseña a nivel del protocolo: cada cliente envía sus credenciales en el paquete CONNECT, y el broker responde con CONNACK indicando el resultado. Una conexión con credenciales inválidas o ausentes recibe el código de retorno 5 (Unauthorized) y es rechazada antes de poder publicar o suscribirse.

Este mecanismo impide que un dispositivo no autorizado inyecte lecturas falsas en el sistema o acceda a la telemetría de la red.

Es importante señalar lo que la implementación no incluye:

**El tráfico viaja sin cifrar.** El puerto 1883 no emplea TLS, de modo que las credenciales y los datos circulan en claro. Un atacante con acceso al medio podría capturarlas y suplantar a un nodo legítimo. Un despliegue real debería emplear MQTT sobre TLS en el puerto 8883.

**Las credenciales son compartidas.** Los tres nodos y el tablero se autentican con el mismo usuario. El compromiso de un solo dispositivo en campo —físicamente accesible en un embalse, sin vigilancia permanente— entregaría acceso en nombre de cualquiera de ellos. Lo apropiado sería una credencial o certificado por dispositivo, con capacidad de revocación individual.

**No hay control de autorización por tópico.** Cualquier cliente autenticado puede publicar en cualquier tópico y suscribirse a toda la jerarquía. Un broker de producción permite restringir, por credencial, qué tópicos puede leer o escribir cada cliente, de modo que un nodo comprometido no pudiera falsificar las lecturas de otro punto de monitoreo.

Tratándose de información que alimenta decisiones sobre el abastecimiento de agua a la población, estas limitaciones son significativas y se recogen en la sección correspondiente del documento.