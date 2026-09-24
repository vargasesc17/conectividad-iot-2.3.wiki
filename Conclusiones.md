## Sobre el diseño de conectividad

El ejercicio confirma que la elección de una tecnología de red no se resuelve eligiendo la más capaz, sino la que mejor se ajusta al perfil del tráfico y a las condiciones de despliegue. Para una red de monitoreo hídrico regional —volúmenes de datos mínimos, frecuencia baja, alimentación restringida, dispersión de decenas de kilómetros— las tecnologías de mayor ancho de banda quedan descartadas por alcance y consumo, y LPWAN aparece como la categoría adecuada precisamente por las limitaciones que impone, no a pesar de ellas.

Un segundo aprendizaje es que la arquitectura de red no es homogénea: el diseño por tramos permitió asignar a cada segmento la tecnología que le corresponde, en lugar de forzar una única solución a lo largo de todo el recorrido del dato.

## Sobre el modelo de publicación/suscripción

El valor del desacoplamiento que introduce MQTT se hizo evidente durante la propia implementación. Incorporar el tercer nodo a la red no requirió modificar el broker ni el tablero: el nuevo publicador comenzó a aparecer en la interfaz sin que ningún otro componente fuera reconfigurado. La misma propiedad se verificó del lado del consumo: el tablero, suscrito mediante comodín multinivel, recibe las publicaciones de puntos de monitoreo que nunca declaró explícitamente.

Esta característica es la que hace viable el escalamiento real del sistema. Un despliegue que cubriera los veinte municipios identificados en riesgo por la CAR no implicaría rediseñar la arquitectura, sino replicar nodos bajo el mismo esquema de tópicos.

El diseño de ese esquema resultó ser una decisión más significativa de lo que su aparente simplicidad sugiere. La jerarquía adoptada —región, punto de monitoreo, variable— no solo organiza el direccionamiento de los mensajes: determina qué consultas son posibles mediante comodines, y se tradujo directamente en la estructura del tablero, cuya tabla se construye descomponiendo el propio tópico recibido.

## Sobre la extensión del Challenge

La actividad muestra que un prototipo funcional y una red distribuida resuelven problemas distintos. El dispositivo del Challenge responde a la pregunta de cómo medir y alertar en un punto; la red responde a cómo consolidar y comparar entre puntos.

Esa diferencia tiene consecuencias de diseño concretas. La lógica de fusión permanece en el nodo, porque debe operar aunque el enlace caiga y la alerta física local debe funcionar con independencia de la red. Pero la capacidad de distinguir un descenso de nivel localizado —atribuible a una fuga o una extracción no autorizada— de uno generalizado por condiciones climáticas regionales solo existe cuando varios puntos reportan a una misma plataforma. Es una capacidad que ningún nodo aislado puede tener, por sofisticado que sea.

## Sobre la implementación

El desarrollo atravesó una migración completa de la capa de aplicación: una primera implementación basada en el modelo IoE del simulador fue reemplazada por MQTT nativo al identificarse que Packet Tracer ofrece soporte completo del protocolo.

Que las plantillas de MQTT estuvieran disponibles desde el primer momento, en el mismo diálogo empleado para crear el proyecto inicial, deja un aprendizaje claro sobre la exploración de herramientas: conviene examinar el catálogo completo antes de asumir los límites de lo que ofrecen. El supuesto de que solo existía la vía IoE se sostuvo durante buena parte del desarrollo sin ser cuestionado.

Resulta notable el mecanismo que llevó a descubrir el error: fue al redactar la limitación correspondiente, al intentar justificar con precisión por qué MQTT no podía implementarse literalmente, cuando surgió la duda que motivó revisar el catálogo. Documentar con rigor obliga a examinar los supuestos, y en este caso la documentación no registró el trabajo sino que lo corrigió.

La migración tuvo además un costo acotado que conviene señalar: la topología de red no requirió modificación alguna. Al operar MQTT sobre TCP/IP, todo el trabajo de direccionamiento, enrutamiento y validación de conectividad siguió siendo válido. El cambio afectó exclusivamente a la capa de aplicación —una consecuencia práctica del diseño en capas que hasta entonces era conocimiento teórico.

## Sobre las limitaciones

Una parte considerable del esfuerzo se destinó a obstáculos propios del simulador antes que a decisiones de diseño: el firewall no desactivable del Home Gateway, la ausencia de LoRaWAN y de sensor de presión atmosférica, el modelo de ambiente sin lecturas utilizables, la divergencia entre la API documentada y la disponible, la no persistencia del estado del broker.

El tratamiento dado a estos casos siguió un criterio uniforme: identificar la causa, adoptar una alternativa técnicamente equivalente cuando existía, y documentar explícitamente la diferencia respecto a un despliegue real. La sustitución de LoRaWAN por NB-IoT ilustra el enfoque: ambas son tecnologías LPWAN con el mismo perfil de alcance y consumo, y lo que cambia —el espectro empleado, el modelo de infraestructura— queda registrado en lugar de omitido.

Delimitar con precisión el alcance de lo validado resultó tan importante como la validación misma. El sistema demuestra su operación en condiciones normales; no cubre el comportamiento ante fallos de red, la persistencia histórica de las lecturas ni los mecanismos de seguridad que un despliegue real exigiría. Presentar esos límites de forma explícita es lo que permite que las conclusiones sobre lo que sí funciona sean creíbles.

