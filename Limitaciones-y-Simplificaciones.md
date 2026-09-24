## Simplificaciones con respecto a un despliegue real

### Los 3 nodos comparten una red celular

En la simulación, los tres nodos se asocian al mismo Cell Tower y reciben dirección del mismo segmento `172.16.1.0/24`.

En un despliegue real, Neusa, Cogua y Tominé están separados por varios kilómetros, en municipios distintos. Cada uno se conectaría a la estación base más cercana de la red del operador, con direccionamiento independiente, y la agregación ocurriría dentro del núcleo de red del operador, no en un punto de acceso compartido.

Sin embargo, no hay impacto en la validación del flujo de datos. El comportamiento del protocolo MQTT, el registro de dispositivos y la consolidación en el tablero son idénticos en ambos escenarios, porque cada nodo publica de forma independiente. Lo que la simulación no reproduce son los efectos de cobertura desigual: variaciones de latencia, pérdida de paquetes o zonas sin señal en puntos remotos.

A esto se suma la ausencia de control de autorización por tópico: cualquier cliente autenticado puede publicar en cualquier rama de la jerarquía. Un nodo comprometido podría falsificar las lecturas de otro punto de monitoreo publicando bajo su tópico. Los brokers de producción permiten restringir, por credencial, qué tópicos puede leer o escribir cada cliente.

### El enlace a la plataforma no atraviesa Internet

En la simulación, el núcleo de red de operadora conecta con la plataforma a través de un switch en el mismo segmento.

En un despliegue real, el tráfico atravesaría Internet, con enrutamiento entre sistemas autónomos, NAT, latencia variable y exposición a la red pública.

Se simplificó en la simulación porque el Cloud-PT, único componente de Packet Tracer que modela un enlace WAN, requiere configuración de mapeo de puertos por tecnología de acceso específica, introduciendo complejidad sin aportar al objeto de estudio. El switch cumple la función de transporte IP entre segmentos.

Ante todo, el flujo MQTT queda demostrado, pero no las condiciones adversas de un enlace público —reconexiones tras caída, comportamiento bajo latencia alta, tolerancia a pérdida de paquetes—, que en un sistema real requerirían pruebas específicas.

### El usuario final reside en el segmento de la plataforma

En la simulación, el equipo de las autoridades está conectado al mismo switch que el servidor.

En un despliegue real, las autoridades accederían al tablero desde sus oficinas a través de Internet, o desde dispositivos móviles en campo.

Sin embargo, se comprueba que el tablero es accesible por red desde un dispositivo distinto al servidor, que era el objetivo. No se valida el acceso remoto ni los mecanismos de autenticación y cifrado que este exigiría.

### Los valores no provienen de sensores físicos

En la simulación, las cinco variables se generan en el código de cada nodo, dentro de rangos documentados con fuentes climatológicas del IDEAM para la región.

La cuestión es que Packet Tracer no incluye sensor de presión atmosférica, y su modelo de ambiente simulado no produjo lecturas utilizables en las pruebas realizadas.

Teniendo en cuenta el objetivo principal de la actividad, esta aplicación no afecta de ninguna forma. La instrumentación física se valida en el prototipo real del Challenge; aquí lo que se demuestra es que los datos —cualquiera sea su origen— recorren el ecosistema desde el nodo hasta el tablero. La correspondencia con la realidad se preserva mediante el uso de rangos documentados en lugar de valores arbitrarios.

### NB-IoT en lugar de LoRaWAN

En la simulación, el enlace LPWAN se representa mediante infraestructura celular.

La cuestión es que Packet Tracer no soporta LoRaWAN.

Ambas son tecnologías LPWAN con el mismo perfil de alcance, consumo y tasa de datos. Lo que no se representa son las diferencias específicas: el espectro empleado, los ciclos de trabajo (duty cycle) que regulan las bandas libres en LoRaWAN, ni el modelo de costos asociado a depender de un operador comercial frente a desplegar gateways propios.

## Limitaciones de Diseño

### La plataforma es un único punto de falla

La topología en estrella concentra todo el tráfico en un solo servidor. Si la plataforma queda fuera de servicio, se pierde simultáneamente la recepción de datos de los tres puntos y el acceso de las autoridades al tablero.

Los nodos conservarían su capacidad de alerta local —esa es una de las razones para procesar la lógica de fusión en el propio nodo—, pero la visión regional consolidada, que es el valor diferencial de la red, desaparecería por completo.

**Mitigación en un despliegue real:** redundancia del broker, o una plataforma gestionada con garantías de disponibilidad.

### El broker no persiste el histórico

Un broker MQTT enruta mensajes; no los almacena. Entrega cada publicación a los suscriptores conectados en ese momento y la descarta. El tablero muestra, en consecuencia, únicamente el último valor recibido de cada variable desde que se conectó.

Esto es correcto por diseño del protocolo, pero deja al sistema sin la capacidad que motiva la existencia misma de la red distribuida: analizar tendencias y comparar la evolución entre puntos de monitoreo. Detectar que el nivel de un embalse desciende más rápido de lo que las condiciones climáticas explican requiere series históricas, no valores instantáneos.

Mitigación en un despliegue real: un suscriptor permanente que persista cada publicación en una base de datos de series temporales, sobre la cual operaría el tablero para las vistas históricas.

El mecanismo de mensajes retenidos de MQTT mitiga parcialmente un problema relacionado —permite que un suscriptor reciba el último valor publicado en un tópico al conectarse, sin esperar a la siguiente publicación—, pero no constituye almacenamiento histórico: el broker retiene un solo mensaje por tópico. No se empleó en esta implementación.

### Tráfico no cifrado

La implementación utiliza MQTT sobre el puerto 1883, sin TLS, y HTTP sin cifrar para el acceso al tablero. Un atacante con acceso al medio podría leer las mediciones o, más grave, inyectar datos falsos que desencadenaran decisiones de racionamiento injustificadas, o suprimir alertas legítimas.

Tratándose de información que alimenta decisiones sobre abastecimiento de agua a la población, esta limitación es significativa.

**Mitigación en un despliegue real:** MQTT sobre TLS (puerto 8883) y HTTPS para el tablero, con certificados gestionados.

### Autenticación única para todos los dispositivos

Los tres nodos se registran con las mismas credenciales. El compromiso de un solo dispositivo en campo —físicamente accesible en un embalse, sin vigilancia permanente— entregaría acceso a la plataforma en nombre de cualquiera de ellos.

**Mitigación en un despliegue real:** credenciales o certificados por dispositivo, con capacidad de revocación individual.

### No se validó el comportamiento ante fallos

Las pruebas realizadas cubren la operación en condiciones normales. No se ejercitaron escenarios de pérdida y recuperación de conectividad, saturación del broker, ni reconexión automática de los nodos tras una caída del enlace.

En un despliegue rural con cobertura celular variable, el comportamiento ante interrupciones no es un caso excepcional sino una condición operativa habitual, y debería formar parte del banco de pruebas de un sistema en producción.

