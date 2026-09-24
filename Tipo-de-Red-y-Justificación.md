## Criterio de decisión

La actividad plantea elegir el tipo de red teniendo en cuenta tres factores:

- Cobertura y alcance (PAN, WAN, LPWAN, WLAN, etc.).
- Consumo de energía.
- Volumen de datos.

Teniendo en cuenta el escenario del monitoreo hídrico en la región Sabana Centro, estos factores no apuntan a una sola tecnología para toda la red, sino a un diseño por tramos, donde cada segmento responde a requisitos distintos.

## Caracterización del escenario

| **Factor** | **Característica** | **Descripción** |
| :--: | :--: | :-- |
| Volumen de datos | Muy bajo | Cada nodo publica, en este caso, cinco valores numéricos por cada ciclo de medición. Este tráfico apenas representa unos pocos cientos de bytes por minuto. No se transmiten imágenes, audio ni otros tipos de datos complejos. |
| Frecuencia | Baja y tolerante a latencia | Las variables monitoreadas cambian en escalas de minutos u horas, no milisegundos. Un retardo de varios segundos en la entrega de un dato no compromete la utilidad del sistema.
| Alimentación | Restringida | Los dispositivos se despliegan en puntos de almacenamiento sin acceso a una red eléctrica. Van a operar con batería o respaldo solar, por lo que el consumo energético del módulo de comunicaciones es una restricción de diseño, no un detalle secundario. |
| Dispersión geográfica | Regional | Los tres puntos monitoreados están separados por decenas de kilómetros. El sistema de embalses del norte de Cundinamarca —Neusa, Cogua, Tominé— abarca varios municipios de la provincia de Sabana Centro. |

## Diseño por tramos

### Tramo 1 - PAN

Este tramo corresponde a la conexión entre el microcontrolador y los sensores dentro de la topología. Están a centímetros de distancia, y la conexión es directa por pines. Aquí se origina el dato, y se inicia el recorrido del mismo.

### Tramo 2 - LPWAN

Está diseñada para tener cobertura de varios kilómetros, genera un consumo muy bajo en su ciclo de vida, y tasas de datos reducidas suficientes para telemetría. Y ya que el volumen de datos enviados no es grande, la pérdida por ancho de banda no es relevante. Ahora, hay 2 familias dentro de este tipo de red:

- **LoRaWAN:** Opera en bandas de espectro no licenciado, mediante gateways desplegados por el operador de la red. Se debe desplegar y mantener esta infraestructura, mas tiene independencia de operadores comerciales.
- **NB-IoT:** Llamado _NarrowBand IoT_, opera sobre infraestructura celular existente, en bandas licenciadas. Elimina la necesidad de desplegar gateways propios, aprovechando la cobertura ya instalada por los operadores móviles, a cambio de depender de un proveedor y de la cobertura disponible en el sitio.

Para el escenario de Sabana Centro, NB-IoT presenta una ventaja práctica: la región cuenta con cobertura celular en los municipios donde se ubican los embalses, lo que evita que el proyecto asuma el costo y el mantenimiento de una red de gateways propia. Esta es la tecnología representada en la simulación.

### Tramo 3 - Backbone IP

Desde el punto donde la red celular concentra el tráfico hasta la plataforma IoT, el enlace es de infraestructura fija (fibra o Ethernet metropolitano), sin restricciones de consumo ni de alcance. Aquí el tráfico agregado de todos los nodos viaja sobre TCP/IP convencional.

### Tramo 4 -  Acceso IP

Las autoridades acceden al tablero desde un equipo conectado a la red administrativa, mediante HTTP sobre TCP/IP. No hay restricciones especiales en este tramo; se trata de acceso web estándar.

## Topología

La red adopta una topología en estrella jerárquica: los nodos no se comunican entre sí, sino que cada uno publica de forma independiente hacia un punto de concentración común. Esta decisión tiene dos implicaciones favorables:

- **Simplicidad de despliegue.** Agregar un cuarto punto de monitoreo no requiere modificar los nodos existentes ni reconfigurar rutas: basta con instalar el nuevo nodo y registrarlo contra la plataforma.
- **Tolerancia a fallos parciales.** La caída de un nodo no afecta la operación de los demás, ya que no dependen unos de otros para transmitir. La contrapartida es que el punto de concentración constituye un único punto de falla para el sistema completo, lo cual se discute en la sección de limitaciones.

La elección de LPWAN no es solo técnica, sino funcional al propósito del sistema. El valor de esta red frente al prototipo aislado del Challenge es la visión regional consolidada: poder comparar simultáneamente el comportamiento de varios puntos críticos permite distinguir un descenso de nivel localizado —que podría indicar una fuga o una extracción no autorizada en un punto específico— de un descenso generalizado atribuible a condiciones climáticas regionales. Esa capacidad de contraste solo existe si los nodos, por dispersos que estén, reportan a una misma plataforma.