# Relación entre el Challenge y la Actividad de Conectividad (2.3)

Aunque en la plataforma del curso aparecen como entregables separados, el **Challenge #1**, el **Challenge #2** y la **Actividad de refuerzo #2.3 (Conectividad en IoT)** no son proyectos independientes: son **tres cortes temporales y de alcance de un mismo proyecto**, el sistema IoT de monitoreo hídrico para la Sabana de Cundinamarca / Sabana Centro ante el Fenómeno de El Niño. A continuación se argumenta cómo se articulan.

## 1. Un solo problema, tres momentos de madurez

Los tres documentos comparten el mismo problema de fondo: la crisis hídrica de la Sabana por el Fenómeno de El Niño, y la necesidad de un sistema IoT que combine variables físicas del agua (nivel/caudal) con variables meteorológicas (temperatura, humedad, radiación, presión) mediante lógica de fusión para emitir alertas tempranas. Lo que cambia entre los tres no es el problema, sino **qué tanto del sistema exige cada entrega y con qué nivel de exigencia técnica**:

- **Challenge #1** pidió un *prototipo* que midiera variables, aplicara una lógica de fusión mínima y notificara *in situ* (alarma física + visualización local), sin exigir explícitamente conectividad en red ni tablero remoto.
- **Challenge #2** toma ese mismo sistema y lo **madura hacia un producto terminado**: exige carcasa de despliegue real, medición desde ISR o hilo separado, y —el elemento nuevo clave— un **tablero de control web embebido**, accesible solo dentro de la WLAN local, explícitamente **sin MQTT**.
- **Actividad 2.3** toma ese mismo dispositivo y lo **proyecta conceptualmente hacia una red distribuida de múltiples nodos**, donde ahora sí se exige MQTT, gateway y una plataforma IoT en la nube.

En síntesis: C1 es el nodo, C2 es el nodo convertido en producto con dashboard local, y 2.3 es la pregunta de "¿qué pasa si este nodo se replica por toda la región y necesita hablar con una nube?". La actividad de conectividad no reemplaza nada del Challenge: **extiende su alcance de un solo dispositivo a un ecosistema**.

## 2. El Anexo de evaluación es el puente explícito entre C1 y C2

Challenge #2 no es una entrega nueva desconectada de la anterior: el propio enunciado lo exige en su punto de entregables sobre **"Mejoras respecto al Challenge #1"**, donde se pide documentar explícitamente cómo se abordaron y corrigieron las deficiencias y la retroalimentación recibida. Esto convierte al Anexo de comentarios del jueves en **insumo obligatorio** para C2, no en un documento de archivo. Cada hallazgo del Anexo tiene una salida directa en los requisitos de C2:

| Deficiencia señalada en el Anexo (C1) | Cómo la recoge Challenge #2 |
|---|---|
| Falta evaporación potencial y presión atmosférica; caudal prometido pero no medido | C2 exige explícitamente medir nivel y/o caudal, evaporación potencial, radiación solar, temperatura, humedad y presión |
| Luminosidad medida pero nunca usada en la fusión; umbrales no justificados; solo 3 variables cruzadas | C2 exige lógica de fusión que combine múltiples señales, con validación explícita de que las alertas se disparan correctamente y se minimizan falsos positivos/negativos |
| `delay()` bloqueante pese a declarar lo contrario en la wiki | C2 exige que la medición se ejecute desde una rutina de servicio de interrupción (ISR) o un hilo diferente al hilo principal — corrige de raíz el problema de concurrencia detectado |
| No hay esquemático formal, ni carcasa, solo protoboard | C2 exige explícitamente un prototipo de producto terminado, alojado en carcasa adecuada; no se acepta montaje suelto en protoboard como entrega final |
| Resultados cualitativos, sin valores medidos ni calibración | C2 exige banco de pruebas con calibración contra un instrumento de referencia (ground truth), error y repetibilidad cuantitativa |
| Sin modelo de negocio, sin actas de reunión/coevaluación | C2 mantiene el modelo de negocio como entregable y pide explícitamente documentar roles y contribuciones individuales |
| No hay tablero remoto ni componente de red | C2 introduce el requisito nuevo del tablero de control embebido en WLAN |

Esto implica que la wiki de C2 debe incluir una sección de mejoras que cite, punto por punto, los hallazgos "Parcial" y "No cumplió" del Anexo y explique la corrección aplicada — no es opcional: es un entregable calificado dentro de la competencia de Diseño Ingenieril.

## 3. La Actividad 2.3 resuelve el vacío de escalabilidad señalado en el Anexo

Esta es la conexión más específica entre los tres documentos. En el Anexo, sobre las restricciones de diseño de C1, el evaluador señaló que faltaban las restricciones regulatorias y de **escalabilidad**. Challenge #2 vuelve a pedir restricciones de diseño que incluyan escalabilidad, pero el propio enunciado de C2 restringe la arquitectura entregable a un tablero local sin MQTT, lo cual no permite demostrar por sí solo una escalabilidad real hacia una red de múltiples nodos.

La Actividad 2.3 llena exactamente ese vacío: pide diseñar —y validar en Cisco Packet Tracer— cómo el dispositivo de C1/C2 se replicaría como **múltiples nodos de monitoreo (WSN)** distribuidos en distintos puntos críticos de la Sabana Centro, comunicándose mediante MQTT con un broker, un gateway y una plataforma IoT en la nube. La propia actividad lo aclara: la restricción de "No MQTT / tablero local en la WLAN" aplica únicamente al prototipo entregable del Challenge, no a esta actividad de refuerzo, cuyo objetivo es precisamente aprender la conectividad completa de un sistema IoT.

En consecuencia, el diseño del ecosistema IoT de la Actividad 2.3 es el material adecuado para justificar, en la sección de restricciones de diseño y en el trabajo futuro de la wiki de C2, que el sistema **sí es escalable**, aunque el entregable físico de C2 no lo demuestre en hardware. La Actividad 2.3 es, en ese sentido, la evidencia formal de que el equipo pensó la escalabilidad que el Anexo echó en falta, ejecutada y validada en un entorno de simulación de redes en lugar del firmware del microcontrolador.

## 4. Una tensión de diseño intencional: local sin MQTT vs. distribuido con MQTT

Vale la pena nombrar esta tensión explícitamente, porque evidencia apropiación real de conocimiento (un criterio que el Anexo también evaluó con detalle). C2 y 2.3 imponen restricciones **opuestas a propósito**:

- **Challenge #2** obliga a resolver el problema con un servidor web embebido autocontenido, sin depender de Internet ni de un broker externo. Esto enseña diseño de sistemas embebidos bajo restricciones fuertes de recursos y de seguridad de acceso local.
- **Actividad 2.3** obliga a lo contrario: asumir que hay conectividad a Internet, un broker MQTT, un gateway y una plataforma en la nube. Esto enseña arquitectura de ecosistema IoT distribuido a escala regional.

Un equipo que entiende bien el reto debe poder explicar **por qué** cada restricción tiene sentido en su contexto: el tablero local en WLAN garantiza que las autoridades puedan monitorear el punto crítico incluso si se pierde la conectividad a Internet durante una emergencia (resiliencia local), mientras que la red MQTT de la Actividad 2.3 es la capa que permitiría, a futuro, centralizar la información de los municipios en riesgo extremo identificados por la CAR en el contexto del Challenge #2 — algo que un único tablero local nunca podría lograr por sí solo.

## 5. Síntesis: los tres niveles del proyecto

1. **Challenge #1 → diagnóstico.** Nodo único, fusión mínima, retroalimentación recibida (documentada en el Anexo de evaluación).
2. **Challenge #2 → maduración del nodo.** Corrección de las deficiencias identificadas + tablero de control local embebido, sin MQTT, como producto terminado listo para instalar.
3. **Actividad 2.3 → proyección de escalabilidad.** El mismo nodo replicado en una red de sensores inalámbrica (WSN) regional, con MQTT, gateway y plataforma en la nube, usada para sustentar la restricción de escalabilidad que quedó pendiente desde el Challenge #1.
