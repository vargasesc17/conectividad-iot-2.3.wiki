## Tópico como unidad de direccionamiento

En MQTT, el tópico es la etiqueta que determina quién recibe qué. No existe un destinatario explícito: un nodo publica en un tópico, y el broker entrega ese mensaje a todos los clientes suscritos a él. El diseño del esquema de tópicos es, por tanto, una decisión de arquitectura, no una convención de nombres: define qué consultas serán posibles y qué tan fácil será escalar el sistema.

Los tópicos se organizan jerárquicamente, con niveles separados por el carácter `/`, de forma análoga a una ruta de directorios.

## Jerarquía propuesta

El esquema combina ubicación y variable, y va de lo general a lo específico:

`sabanacentro/<punto_monitoreo>/<variable>`

Con esto, para los 3 nodos y sus variables, el resultante es:

```
sabanacentro/neusa/temp_ambiente
sabanacentro/neusa/humedad
sabanacentro/neusa/temp_agua
sabanacentro/neusa/luz
sabanacentro/neusa/presion
sabanacentro/neusa/alerta

sabanacentro/cogua/temp_ambiente
sabanacentro/cogua/humedad
sabanacentro/cogua/temp_agua
sabanacentro/cogua/luz
sabanacentro/cogua/presion
sabanacentro/cogua/alerta

sabanacentro/tomine/temp_ambiente
sabanacentro/tomine/humedad
sabanacentro/tomine/temp_agua
sabanacentro/tomine/luz
sabanacentro/tomine/presion
sabanacentro/tomine/alerta
```

## Justificación de los niveles

La decisión de poner la ubicación antes de las variables se debe a cómo se implementa el sistema en la práctica. Es más común que las autoridades busquen información primero sobre el punto del embalse, con lo que todas las variables quedan agrupadas bajo un mismo prefijo, y con una suscripción se puede tener la información suministrada.

El primer nivel (`sabanacentro`) actúa como espacio de nombres de la región. Su función es permitir que el sistema crezca a otras provincias de Cundinamarca sin colisiones: una eventual expansión a `sabanaoccidente` o `almeidas` convive con la jerarquía existente sin modificarla.

Ahora, los cinco primeros tópicos de cada nodo transportan mediciones crudas. El sexto, **`alerta`**, transporta el resultado de la lógica de fusión: un valor de estado (normal, precaución, crítico) calculado en el propio nodo a partir de la combinación de sus variables.

Publicar la alerta como un tópico independiente, en lugar de dejar que el tablero la deduzca de las lecturas, responde a un criterio de diseño: el procesamiento ocurre donde están los datos. El nodo conoce su propio histórico reciente y puede evaluar tendencias sin depender de la conectividad; si el enlace cae, la alerta física local sigue funcionando. El tablero recibe una conclusión ya elaborada, no tiene que replicar la lógica de decisión, y cualquier ajuste en los umbrales se hace en un solo lugar.

## Implementación en Cisco Packet Tracer

El esquema se implementó de forma literal. El cliente MQTT de Packet Tracer admite la cadena completa del tópico como parámetro de publicación, de modo que los nodos construyen y publican exactamente las rutas especificadas en este documento:

```python
def topico(variable):
	return "sabanacentro/" + PUNTO + "/" + variable
```

Cada nodo publica sus cinco variables en tópicos independientes bajo su propia rama de la jerarquía. El identificador del punto de monitoreo es una constante del programa, lo que permite desplegar el mismo código en los tres nodos cambiando únicamente esa línea.

### Validación de los comodines

El tablero de las autoridades se suscribe con el comodín multinivel: `sabanacentro/#`

Una única suscripción basta para recibir las quince variables de los tres puntos de monitoreo. El registro de eventos del broker confirma el comportamiento esperado: un solo paquete SUBSCRIBE, su correspondiente SUBACK, y a partir de ahí la entrega al suscriptor de cada publicación de cualquier nodo de la red.

Esto valida en la práctica la principal ventaja del esquema jerárquico: el tablero no necesita conocer cuántos nodos existen ni sus nombres. Incorporar un cuarto punto de monitoreo `—sabanacentro/sisga/...`, por ejemplo— no requiere modificar la suscripción del tablero, que lo recibiría automáticamente.

Restricciones del cliente

La implementación del protocolo valida los tópicos conforme a la especificación MQTT y rechaza:

- Tópicos que comiencen con `$`, reservados para uso interno del broker.
- El comodín # en posición distinta a la final.
- Comodines en operaciones de publicación, que solo son válidos en suscripciones.

Estas validaciones confirman que la implementación sigue el estándar y no una aproximación simplificada.