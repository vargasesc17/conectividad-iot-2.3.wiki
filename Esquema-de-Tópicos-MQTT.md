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

El esquema anterior constituye el diseño conceptual del sistema. Su implementación en el simulador presenta una particularidad que se va a mencionar a continuación.

Packet Tracer implementa MQTT a través de su modelo propio de **IoE** (Internet of Everything), en el que los dispositivos se registran contra un Registration Server y reportan estados con nombre. La biblioteca `ioeclient` disponible en los microcontroladores expone un método `setup()` que declara la lista de estados del dispositivo y un método `reportStates()` que los publica. El simulador gestiona internamente la construcción del tópico MQTT a partir del dispositivo y el estado, sin exponer al programador la cadena literal del tópico.

Por tanto, no es posible escribir los tópicos de forma `/../../`, por lo que la correspondencia se conserva de la siguiente manera:

| Elemento de diseño | Implementación en Packet Tracer |
| :-- | :-- |
| Nivel de región (`sabanacentro`) | Implícito en la plataforma (un único Registration Server) |
| Nivel de punto (`neusa`) | Nombre del dispositivo registrado (`Nodo-Neusa`) |
| Nivel de variable (`temp_ambiente`) | Nombre del estado declarado en `setup()` |

Los nombres de los estados en el código se eligieron idénticos a los del último nivel del esquema de tópicos (temp_ambiente, humedad, temp_agua, luz, presion), de modo que la equivalencia entre el diseño documentado y la implementación validada sea directa y verificable.