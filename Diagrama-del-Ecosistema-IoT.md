Hay 5 componentes principales en el sistema:

- **Dispositivos:** Tres nodos sensores de monitoreo hídrico.
- **Gateway:** Torre celular + servidor de central de operadora.
- **Conectividad e Internet:** Backbone IP entre la central de operadora y la plataforma.
- **Plataforma IoT:** Servidor con broker MQTT y almacenamiento de estados.
- **Usuario Final / Observador:** Equipo de las autoridades con acceso al tablero vía HTTP.

## Imagen del Diagrama

<img width="532" height="702" alt="diagrama-ecosistema" src="https://github.com/user-attachments/assets/7482f320-7d20-433b-95c4-5298084c33f6" />

_Hecho en draw.io_

## Flujo de los datos

El flujo completo, desde la medición física hasta la decisión humana, atraviesa siete etapas:

1. Adquisición. Los sensores de cada nodo miden las cinco variables ambientales en su punto de despliegue.
2. Procesamiento local. El microcontrolador compone los valores y evalúa la lógica de fusión para determinar el estado de alerta del punto.
3. Publicación. El nodo publica sus estados por MQTT a través de su módulo de conectividad celular, en intervalos regulares.
4. Agregación en el gateway. La torre celular recibe las transmisiones de los tres nodos y las concentra hacia el núcleo de la red de operadora, que actúa como frontera entre la red celular (172.16.1.0/24) y el backbone IP (192.168.1.0/24).
5. Transporte. El tráfico agregado viaja por el backbone hasta la plataforma.
6. Recepción y almacenamiento. El broker recibe las publicaciones, actualiza el estado de cada dispositivo registrado y lo pone a disposición de los suscriptores.
7. Visualización. Las autoridades consultan el tablero desde su navegador y ven el estado consolidado de los tres puntos críticos.

## Relación entre el diagrama y el diseño de red 

El diagrama refleja la separación en dos dominios de direccionamiento que caracteriza la arquitectura:

**Dominio de campo (`172.16.1.0/24`)**. Agrupa a los nodos desplegados en los puntos críticos. Reciben su dirección por DHCP desde el núcleo de la red de operadora. Este dominio corresponde al tramo LPWAN justificado en la sección de tipo de red.

**Dominio de infraestructura (`192.168.1.0/24`)**. Agrupa a la plataforma y al usuario final. Corresponde a la red administrativa donde residen los servicios de consolidación y visualización.

El **Central Office Server** es el único componente con presencia en ambos dominios, y por tanto el elemento que hace posible que un dato originado en un embalse llegue a la pantalla de un funcionario. Su doble interfaz —una hacia la torre celular, otra hacia el backbone— es lo que en la arquitectura conceptual cumple la función de gateway.

### Representación del gateway

Normalmente el gateway suele representarse como un dispositivo único que traduce entre el protocolo de campo y el protocolo de red. En esta implementación, esa función está distribuida entre dos elementos: la torre celular, que provee el acceso radioeléctrico, y el servidor de central de operadora, que provee el direccionamiento y el enrutamiento entre dominios. Ambos constituyen conjuntamente el gateway del ecosistema.

Esta división no es una particularidad del simulador, sino un reflejo de cómo funciona la infraestructura celular real: la antena y el núcleo de red son elementos separados, con funciones distintas dentro de la arquitectura del operador.