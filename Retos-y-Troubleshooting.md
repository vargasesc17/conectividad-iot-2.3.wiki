Esta sección documenta los obstáculos encontrados durante la implementación y las decisiones que motivaron. Varios de ellos derivan de limitaciones del simulador antes que de errores de diseño, y su resolución obligó a rediseñar partes de la arquitectura inicialmente planteada.

## Reto 1 - Firewall no desactivable en el Home Gateway

El diseño inicial empleaba un Home Gateway por sitio, con los nodos asociados a él por WiFi y su puerto Internet/WAN conectado hacia la infraestructura central. Con todas las direcciones correctamente configuradas dentro del mismo segmento, las pruebas ICMP entre la plataforma y el gateway fallaban sistemáticamente.

El puerto Internet/WAN del Home Gateway en Packet Tracer incorpora un firewall activo por defecto que bloquea todo el tráfico entrante por esa interfaz. El comportamiento es coherente con el de un router doméstico real —permite tráfico saliente desde la LAN, bloquea el entrante desde Internet—, pero en Packet Tracer no puede desactivarse: no existe opción de configuración para ello.

Este obstáculo, combinado con el reto siguiente, motivó el abandono del Home Gateway y el rediseño hacia una arquitectura basada en infraestructura celular. La solución no fue evadir el firewall, sino reconocer que el Home Gateway era el componente equivocado para representar el enlace entre sitios dispersos.

## Reto 2 - Ausencia de soporte nativo para LoRaWAN por C.P.T.

El diseño de red identificó LPWAN como la categoría tecnológica adecuada para el enlace entre los puntos críticos y la plataforma. La primera opción considerada fue LoRaWAN, ampliamente empleada en aplicaciones de monitoreo ambiental rural.

Packet Tracer no incluye componentes LoRaWAN en su catálogo de dispositivos, en ninguna de sus versiones. No se trata de un módulo oculto o de una categoría no explorada: el protocolo simplemente no está modelado en la herramienta.

Por tanto, se adoptó NB-IoT como tecnología LPWAN alternativa, representada mediante los componentes Cell Tower y Central Office Server que Packet Tracer sí soporta.

La sustitución es técnicamente defendible y no una simplificación forzada: NB-IoT es un estándar LPWAN reconocido, con las mismas características fundamentales que motivaron la elección de la categoría —largo alcance, bajo consumo, baja tasa de datos—. La diferencia con LoRaWAN está en el espectro empleado (bandas licenciadas sobre infraestructura celular, frente a bandas libres con gateways propios), no en la clase de red.

## Reto 3 - Modelo de conexión de Cloud-PT

El diseño inicial empleaba un Cloud-PT para representar Internet entre los sitios y la plataforma. Tras conectar ambos extremos por cable y verificar el estado de los enlaces, las pruebas ICMP fallaban.

El Cloud-PT no reenvía tráfico entre sus puertos por el mero hecho de estar conectados: requiere definir explícitamente un mapeo de puertos que indique qué interfaz se comunica con cuál. Sin ese mapeo, el dispositivo descarta silenciosamente los paquetes.

Se identificó además una particularidad en la organización de esta configuración: la pestaña "Cable" opera con puertos coaxiales, mientras que la pestaña "DSL" es la que admite pares de puertos Ethernet. Con dos módulos Ethernet instalados, la configuración correspondía a DSL pese a que ninguna tecnología DSL estaba involucrada.

Tras el rediseño hacia infraestructura celular, el Cloud-PT dejó de ser necesario. El segmento de infraestructura se resolvió con un switch, que conmuta entre puertos Ethernet sin requerir configuración alguna.

Esta decisión implica una simplificación respecto a un despliegue real —el enlace entre la red de operadora y la plataforma no atraviesa Internet en la simulación—, que se documenta en la sección de limitaciones.

## Reto 4 - Ausencia de gateway predeterminado en la plataforma

Con la infraestructura celular operativa y los nodos recibiendo dirección por DHCP correctamente, el registro contra la plataforma fallaba de forma consistente: el estado de conexión pasaba de "Connect" a "Connecting" y regresaba a "Connect" en pocos segundos.

El patrón del fallo resultó informativo. Un rebote rápido indica que el nodo alcanza el servidor y este responde rechazando o interrumpiendo el proceso; una falta total de conectividad habría producido un tiempo de espera prolongado.

La causa era la ausencia de gateway predeterminado en el servidor. Los nodos residen en `172.16.1.0/24` y la plataforma en `192.168.1.0/24`: el servidor recibía las solicitudes de registro pero carecía de ruta para responder hacia el segmento de campo.

Contribuyó al tiempo de diagnóstico que el campo de gateway no se encuentre en la configuración de la interfaz, junto a la dirección IP y la máscara, sino en la configuración global del dispositivo.

Se tuvo que configurar `192.168.1.4` —la interfaz backbone del Central Office Server, único dispositivo con presencia en ambos segmentos— como gateway predeterminado del servidor.

## Reto 5 - Ambiente simulado sin lecturas utilizables

Con los sensores conectados a la placa y el código publicando correctamente, todas las variables leídas por sensor llegaban al tablero con valor cero, mientras que la presión —generada por código— llegaba con su valor correcto. Esto acotaba el problema al proceso de lectura, descartando la conectividad.

Se descartaron sucesivamente las causas posibles:

1. Número de pin incorrecto: un script de diagnóstico recorriendo `analogRead()` sobre A0–A4 devolvió cero en todos.
2. Sensores en pines digitales: el mismo recorrido con `digitalRead()` sobre D0–D5 devolvió también cero en todos.
3. Ambiente sin valores: la inspección de los atributos del sensor de temperatura mostró la propiedad _level_ con valor 2.18e-36, prácticamente nulo. El sensor operaba correctamente, pero el ambiente simulado no tenía magnitud que medir.

Por tanto, se tuvieron que generar los valores de las cinco variables en el código de cada nodo, dentro de los rangos documentados con fuentes climatológicas del IDEAM para la región.

La decisión se fundamenta en el alcance de la actividad: el objeto de validación es el componente de conectividad —que los datos viajen desde los nodos hasta el tablero a través del ecosistema diseñado—, no la instrumentación física, que se valida en el prototipo real del Challenge. Con valores en cero, el sistema de conectividad habría quedado igualmente demostrado, pero sin evidencia visible de actualización en el tablero.

## Reto 6 - Pérdida de la configuración del broker

El usuario autorizado del broker desaparecía de forma aparentemente espontánea, provocando el rechazo de clientes que antes se conectaban sin problema.

La primera hipótesis fue que el estado se perdía al reiniciarse el script, dado que reside en memoria. Sin embargo, se verificó que el proyecto seguía en ejecución y el servicio habilitado.

Una segunda observación resultó más reveladora: el comando mqttbroker display-all-events, ejecutado desde la línea de comandos del servidor, devolvía un registro vacío pese a que el broker había atendido decenas de publicaciones. La explicación más consistente es que cada invocación por CLI instancia una copia independiente del script, con su propio estado en memoria, de modo que los usuarios añadidos por esa vía no afectan a la instancia que atiende las conexiones.

Se concluyó que había que realizar toda la configuración del broker desde su interfaz gráfica, verificando que las credenciales aparezcan en la tabla de usuarios autorizados antes de conectar los clientes.

