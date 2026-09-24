## Esquema General

La red se organiza en dos segmentos lógicos, separados por el servidor de central de operadora, que es el único dispositivo con presencia en ambos:

| **Segmento** | **Rango** | **Máscara** | **Propósito** |
| :-- | :-- | :-- | :-- |
| Red de Campo | `172.16.1.0/24` | `255.255.255.0` | Nodos de monitoreo desplegados en los puntos críticos |
| Red de infraestructura | `192.168.1.0/24` | `255.255.255.0` | Plataforma IoT y acceso de las autoridades |

## Tabla de direcciónamiento

| **Dispositivo** | **Interfaz** | **Dirección IP** | **Máscara** | **Gateway** | **Asignación** |
| :-- | :-- | :-- | :-- | :-- | :-- |
| Nodo-Neusa | 3G/4G Cell0 | `172.16.1.100` | `255.255.255.0` | `172.16.1.1` | DHCP |
| Nodo-Cogua | 3G/4G Cell0 | `172.16.1.101` | `255.255.255.0` | `172.16.1.1` | DHCP |
| Nodo-Tominé | 3G/4G Cell0 | `172.16.1.102` | `255.255.255.0` | 172.16.1.1` | DHCP |
| Central Office Server | Cell Tower | `172.16.1.1` | `255.255.255.0` | –– | Estática |
| Central Office Server | Cell Tower | `192.168.1.4` | `255.255.255.0 | –– | Estática |
| Servidor (plataforma) | FastEthernet0 | `192.168.1.100` | `255.255.255.0` | `192.168.1.4` | Estática |
| PC Autoridades | FastEthernet0 | `192.168.1.101` | `255.255.255.0` | `192.168.1.4` | Estática |

## Criterios de asignación

### Direcciones dinámicas para dispositivos de campo

Los nodos obtienen su dirección por DHCP desde el servicio configurado en el núcleo de la red de operadora. Esta decisión responde a un criterio de escalabilidad operativa: un despliegue real contempla decenas de puntos de monitoreo, y preconfigurar manualmente la dirección de cada dispositivo antes de instalarlo en campo introduce un paso propenso a error y un costo de mantenimiento innecesario. Con DHCP, un nodo nuevo se instala, se enciende y se incorpora a la red sin intervención de configuración.

Que la dirección del nodo cambie entre reinicios no afecta la operación, porque en el modelo publicación/suscripción de MQTT los nodos son clientes que inician la conexión hacia el broker. Nadie necesita conocer la dirección de un nodo para recibir sus datos: su identidad en el sistema es su nombre de dispositivo registrado, no su IP.

### Direcciones estáticas para la infraestructura 

La plataforma, el equipo de las autoridades y ambas interfaces del núcleo de red llevan direcciones fijas. El caso de la plataforma es el que justifica esta decisión con más claridad: su dirección (`192.168.1.100`) está escrita en la configuración de cada nodo como destino del registro. Si cambiara, los tres nodos quedarían sin poder conectarse hasta ser reconfigurados individualmente.

El mismo razonamiento aplica a la interfaz `192.168.1.4`, que figura como gateway predeterminado en la plataforma y en el equipo de las autoridades.

### Por qué esos rangos

Ambos rangos pertenecen al espacio de direcciones privadas definido por el RFC 1918, apropiado para una red interna que no expone sus dispositivos directamente a Internet.

Se optó por rangos de clases distintas —`172.16.x.x` para campo, `192.168.x.x` para infraestructura— con un propósito de legibilidad: al inspeccionar el tráfico o revisar un log, la sola dirección indica de qué lado de la red proviene un paquete, sin necesidad de consultar la tabla de asignación.

## El gateway predeterminado

Durante la implementación, la ausencia de gateway predeterminado en la plataforma impidió que los nodos completaran su registro, a pesar de que toda la configuración de direcciones y máscaras era correcta.

El motivo es directo: los nodos residen en `172.16.1.0/24` y la plataforma en `192.168.1.0/24`. Son redes distintas. Sin un gateway configurado, la plataforma recibía las solicitudes de registro pero no tenía ruta para responder hacia el segmento de campo, y el proceso quedaba incompleto. Configurar `192.168.1.4` —la interfaz backbone del núcleo de red, único dispositivo que conoce ambos segmentos— como gateway predeterminado de la plataforma resolvió el problema.

Este caso ilustra un principio que conviene explicitar en la documentación del diseño: la conectividad entre segmentos no se resuelve solo con direccionamiento coherente, sino con rutas de retorno explícitas. Una configuración puede ser correcta en cada dispositivo por separado y aun así no permitir comunicación extremo a extremo.