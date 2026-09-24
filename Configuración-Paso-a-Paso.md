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

### 1.3 Switch y Plataforma

- Colocar el Switch-PT y conectarlo por Copper Straight-through a la interfaz Backbone del Central Office Server.
- Colocar el Server-PT y conectarlo al switch.

**Configuración del servidor:**

_Config → INTERFACE → FastEthernet0:_

- IP Configuration: Static
- IPv4: 192.168.1.100
- Máscara: 255.255.255.0

_Config → GLOBAL → Settings:_

- Default Gateway: 192.168.1.4

El campo de gateway no está en la interfaz sino en la configuración global del dispositivo. Omitirlo fue la causa de que los nodos no lograran registrarse pese a tener conectividad aparente.

### Equipo de las autoridades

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

## Fase 3 - Nodos de Monitoreo

###3.1 Preparación del hardware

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

1. Pestaña Programming → New → Template: Empty - Python2 → nombrar el proyecto.
2. Pegar el código documentado en la sección correspondiente, ajustando la constante de presión según la altitud del sitio.
3. Pulsar Run.

El código debe permanecer en ejecución para que el nodo publique. Si se detiene, el nodo aparece registrado en la plataforma pero sin actualizar sus valores.

## Fase 4 - Verificación del sistema

Desde el _Desktop → Web Browser_ del PC de las autoridades, navegar a 192.168.1.100 e iniciar sesión.

El sistema opera correctamente cuando:

- Los tres nodos aparecen listados como dispositivos registrados.
- Cada uno expone sus cinco variables.
- Los valores se actualizan con la periodicidad configurada.

Validar desde el equipo de las autoridades y no desde el propio servidor comprueba que el tablero es alcanzable a través de la red, que es el requisito funcional del sistema.

