Esta sección documenta el procedimiento de implementación en el orden en que debe ejecutarse. El orden importa: varios pasos dependen de que servicios previos estén operativos, y omitir esa secuencia produce fallos difíciles de diagnosticar.

## Fase 1 - Infraestructura de Red

Se construye primero el camino de red completo, antes de incorporar los nodos. Esto permite validar la conectividad con pruebas ICMP simples y aislar cualquier problema antes de que se sumen las variables de registro y publicación.

### 1.1 Central Office Server

Este dispositivo es la frontera entre los dos segmentos y debe configurarse en ambos lados.

**Interfaz Cell Tower** (_Config → INTERFACE → Cell Tower_):

- IPv4: 172.16.1.1
- Máscara: 255.255.255.0

**Interfaz Backbone** (_Config → INTERFACE → Backbone_):

- IP Configuration: Static
- IPv4: 192.168.1.4
- Máscara: 255.255.255.0

**Configuración global** (_Config → GLOBAL → Settings_):

- Allow External Access: On

**Servicio DHCP** (_Services → DHCP_):

- Service: On
- Default Gateway: 172.16.1.1
- Start IP Address: 172.16.1.2
- Subnet Mask: 255.255.255.0

### 1.2 Cell Tower

- **Physical:** apagar el dispositivo, insertar el módulo PT-CELL-NM-1CX, encender.
- Conectar con cable Coaxial al Central Office Server.

El acceso inalámbrico hacia los nodos es una capacidad integrada de la torre y no requiere módulo adicional; el módulo coaxial es únicamente para el enlace hacia el núcleo de red.

### 1.3 Switch y Servidores

- Colocar el Switch-PT y conectarlo por Copper Straight-through a la interfaz Backbone del Central Office Server.
- Colocar el Server-PT que alojará el broker (Broker-MQTT) y conectarlo al switch.

Configuración del broker:

_Config → INTERFACE → FastEthernet0_:

- IP Configuration: Static
- IPv4: 192.168.1.102
- Máscara: 255.255.255.0

_Config → GLOBAL → Settings_:

- Default Gateway: `192.168.1.4`

El campo de gateway no está en la interfaz sino en la configuración global del dispositivo. Omitirlo impide la comunicación con el segmento de campo, donde residen los nodos.

### 1.4. Equipo de las autoridades

- Colocar un PC-PT, conectarlo al switch por Copper Straight-through.
- Config → FastEthernet0: IP 192.168.1.101, máscara 255.255.255.0.
- Config → Settings: Default Gateway 192.168.1.4.

## Fase 2 - Plataforma IoT

### 2.1 Activar el Registration Server

En el Server-PT, _Services → IoT_:

- Service: On

Este servicio implementa MQTT en Packet Tracer. Aparece bajo el nombre "Registration Server" y opera sobre el servicio HTTP, que debe estar también activo (lo está por defecto).

### 2.2 Crear las credenciales de acceso

Los dispositivos no pueden registrarse sin una cuenta previamente creada en la plataforma:

1. Desde el _Desktop → Web Browser_ del servidor, navegar a 192.168.1.100.
2. Seleccionar la opción de registro de cuenta nueva.
3. Crear las credenciales (en esta implementación: admin / admin).

Las credenciales creadas quedan visibles en Services → IoT, en la tabla de usuarios.

### 2.3 Crear el proyecto del broker

En Broker-MQTT, pestaña Programming:

- New → nombre del proyecto (por ejemplo, broker-mqtt).
- Seleccionar Global Script Project (no Template).
- Elegir MQTT Broker - (Python) del desplegable.
- Create y luego Run.

El proyecto incluye la implementación del protocolo (mqttbroker.py), el punto de entrada (main.py) y una interfaz gráfica completa. Al ejecutarlo, la aplicación queda instalada en el escritorio del dispositivo.

### 2.4 Habilitar el servicio y crear el usuario

Desde Desktop → MQTT Broker:

- En la sección Service, activar el servicio.
- En Authorized Users, introducir usuario y contraseña, y pulsar Add.
- Verificar que las credenciales aparezcan en la tabla de usuarios autorizados.

Estas credenciales son las que cada cliente enviará en su paquete CONNECT. El broker rechaza con código de retorno 5 (Unauthorized) cualquier conexión que no coincida.

> Importante: la configuración del broker debe realizarse desde la interfaz gráfica. La línea de comandos del dispositivo ofrece comandos equivalentes (mqttbroker enable-service, mqttbroker add-user), pero se observó que opera sobre una instancia distinta del script, de modo que los cambios no afectan al broker en ejecución. El detalle se documenta en la sección de retos.

El broker escucha en el puerto 1883, el estándar de MQTT sin cifrado.

## Fase 3 - Nodos de Monitoreo

### 3.1 Preparación del hardware

1. Colocar una MCU-PT en el área de trabajo y renombrarla según su ubicación (Nodo-Neusa, Nodo-Cogua, Nodo-Tomine).
2. En Physical: apagar la placa, insertar el módulo PT-IOT-NM-3G/4G, encender.
3. Verificar en Config que aparezca la interfaz 3G/4G Cell0.

**Conexión de sensores** (opcional, ver nota en Componentes): arrastrar los sensores al área de trabajo y conectarlos a la placa mediante el cable IoT Custom Cable, disponible en el menú desplegable de la herramienta de conexiones.

### 3.2 Conectividad celular

En _Config → INTERFACE → 3G/4G Cell0_:

1. Verificar que el Provider Name coincida con el del Central Office Server (ptcellular).
2. Pulsar DHCP Refresh.
3. Confirmar que se asigne una dirección dentro de 172.16.1.x.

A diferencia de una interfaz WiFi, la conexión celular no requiere SSID ni contraseña: basta con que el proveedor coincida y la torre esté operativa.

### 3.3 Registro contra la plataforma

En _Config → GLOBAL → Settings_, sección IoT Server:

- Seleccionar Remote Server
- Server Address: 192.168.1.100
- User Name: admin
- Password: admin
- Pulsar Connect

El registro es exitoso cuando el botón cambia de estado (a "Refresh" o "Disconnect"). Si vuelve a "Connect" tras un intento, la causa habitual es de credenciales o de ruta de retorno hacia el segmento de campo.

Este paso no se realiza por código: el destino del registro se configura en la interfaz del dispositivo, no en el programa.

### 3.4 Programación del nodo

1. Pestaña Programming → New → nombre del proyecto.
2. Seleccionar Global Script Project → MQTT Client - (Python) → Create.
3. Abrir main.py y reemplazar su contenido por el código documentado en la sección correspondiente, ajustando dos constantes según el sitio:
  - PUNTO: identificador del punto de monitoreo (neusa, cogua, tomine), que forma el segundo nivel del tópico.
  - PRESION_KPA: presión atmosférica calculada para la altitud del sitio.
4. Verificar que BROKER, USUARIO y CLAVE correspondan a la dirección del broker y a las credenciales creadas en la Fase 2.
Run.

## Fase 4 - Tablero de las Autoridades

El tablero es un cliente MQTT suscrito a los tópicos de la red.

### 4.1 Crear el cliente suscriptor

En PC-Autoridades, pestaña Programming:

- New → Global Script Project → MQTT Client - (Python) → Create.
- Run (sin modificar el código: aquí se emplea la aplicación en modo interactivo).

### 4.2 Personalizar la visualización

El proyecto incluye una interfaz gráfica editable. Para presentar los datos de forma legible en lugar de mensajes JSON sucesivos, se modificó el archivo `[gui]script.js`, sustituyendo la función `message_received()` por una versión que descompone el tópico recibido (`sabanacentro/<punto>/<variable>`) y actualiza la celda correspondiente de una tabla de monitoreo, organizada por variable y punto de monitoreo.

El código de esta modificación se incluye en los anexos.

### 4.3 Conectar y suscribir

Desde _Desktop → MQTT Client_:

- Connection: introducir la dirección del broker (192.168.1.102) y las credenciales, y pulsar Connect.
- Subscriptions: introducir el tópico sabanacentro/# y pulsar Subscribe.

El comodín multinivel # suscribe al cliente a todos los tópicos de la jerarquía, de modo que recibe las cinco variables de los tres puntos de monitoreo con una única suscripción.

### Fase 5 — Verificación del sistema

El sistema opera correctamente cuando, con el broker y los tres nodos en ejecución:

- La tabla del tablero muestra valores en las tres columnas, actualizándose con la periodicidad configurada.
- La sección Clients de la interfaz del broker lista los cuatro clientes conectados (tres publicadores y un suscriptor).
- La sección Subscriptions muestra la suscripción activa del tablero.
- El Event Log del broker registra el flujo de paquetes CONNECT, CONNACK, SUBSCRIBE, SUBACK y PUBLISH.
