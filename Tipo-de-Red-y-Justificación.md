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

