## Descripción general

Cada nodo ejecuta un programa en Python 2 sobre la MCU-PT. El programa cumple tres funciones: declarar ante la plataforma qué variables reporta el dispositivo, componer los valores de esas variables en cada ciclo, y publicarlos mediante el cliente IoE del simulador.

El código es idéntico en los tres nodos salvo por una constante: la presión atmosférica, cuyo valor depende de la altitud del punto de monitoreo.

## Código

```python
# ---------------------------------------------------------------
# Nodo de monitoreo hidrico - Red Sabana Centro
# Actividad de refuerzo #2.3 - Conectividad en IoT
#
# Publica cinco variables ambientales hacia la plataforma IoT
# mediante el cliente IoE de Packet Tracer (MQTT).
# ---------------------------------------------------------------

from time import *
from ioeclient import *
import random

# ---------------------------------------------------------------
# Rangos de las variables ambientales
#
# Basados en los promedios climatologicos del IDEAM para los
# municipios de Sabana Centro (2.550-3.000 msnm) y en el calculo
# barometrico estandar para la altitud del sitio.
# Ver seccion de Referencias.
#
# NOTA: Packet Tracer no incluye sensor de presion atmosferica y
# su modelo de ambiente simulado no genero lecturas utilizables
# durante las pruebas. Los valores se componen en el nodo dentro
# de los rangos documentados. El objetivo de esta actividad es
# validar la conectividad MQTT, no la instrumentacion fisica,
# que se valida en el prototipo del Challenge.
# ---------------------------------------------------------------

TEMP_AMBIENTE_MIN, TEMP_AMBIENTE_MAX = 9.0, 20.0    # °C
HUMEDAD_MIN,       HUMEDAD_MAX       = 85.0, 90.0   # %
TEMP_AGUA_MIN,     TEMP_AGUA_MAX     = 8.0, 13.0    # °C
LUZ_MIN,           LUZ_MAX           = 0.0, 100000.0  # lux

# Constante por sitio: presion atmosferica segun altitud
# Neusa (~3.000 msnm): 70.0 kPa
# Cogua / Tomine (~2.600 msnm): 74.0 kPa
PRESION_KPA = 70.0

# Intervalo entre publicaciones (milisegundos)
INTERVALO_MS = 10000


def valorAleatorio(minimo, maximo):
    """Genera un valor dentro del rango documentado para la variable."""
    return round(random.uniform(minimo, maximo), 2)


def declararEstados():
    """
    Registra ante la plataforma las variables que este nodo reporta.
    El orden de esta lista define el orden esperado por reportStates().
    """
    IoEClient.setup({
        "type": "Estacion Hidrica",
        "states": [
            {"name": "temp_ambiente", "type": "number", "unit": "C"},
            {"name": "humedad",       "type": "number", "unit": "%"},
            {"name": "temp_agua",     "type": "number", "unit": "C"},
            {"name": "luz",           "type": "number", "unit": "lux"},
            {"name": "presion",       "type": "number", "unit": "kPa"}
        ]
    })


def componerLectura():
    """Devuelve la lista de valores en el orden declarado en setup()."""
    return [
        valorAleatorio(TEMP_AMBIENTE_MIN, TEMP_AMBIENTE_MAX),
        valorAleatorio(HUMEDAD_MIN, HUMEDAD_MAX),
        valorAleatorio(TEMP_AGUA_MIN, TEMP_AGUA_MAX),
        valorAleatorio(LUZ_MIN, LUZ_MAX),
        PRESION_KPA
    ]


def main():
    declararEstados()

    while True:
        IoEClient.reportStates(componerLectura())
        delay(INTERVALO_MS)


if __name__ == "__main__":
    main()
```

## Explicación de los componentes

### `declararEstados()`

Ejecutada una sola vez al iniciar, informa a la plataforma qué tipo de dispositivo es el nodo y qué variables expondrá. Cada estado se declara con tres atributos: nombre, tipo de dato y unidad de medida. La plataforma utiliza esta declaración para construir la vista del dispositivo en el tablero.

Los nombres de los estados corresponden al último nivel del esquema de tópicos documentado (temp_ambiente, humedad, temp_agua, luz, presion), de modo que la equivalencia entre diseño e implementación sea directa.

### `componerLectura()`

Devuelve una lista con los valores de las cinco variables. El orden de esta lista debe coincidir exactamente con el orden de la lista states declarada en setup(). Es la restricción más frágil del código: no hay correspondencia por nombre, solo por posición, de modo que intercambiar dos elementos produciría publicaciones con valores asignados a la variable equivocada sin generar ningún error.

### `main()`

Declara los estados y entra en un bucle indefinido que publica y espera. El intervalo de diez segundos es un valor de conveniencia para la demostración: permite observar la actualización de valores durante el video sin esperas prolongadas. Un despliegue real emplearía intervalos considerablemente mayores —del orden de minutos— dado que las variables monitoreadas cambian lentamente y cada transmisión consume batería.

Ahora, la diferencia por nodo fue el valor de la presión atmosférica, ya que depende de la altura (en msnm) a la que está ese embalse. En el embalse de Neusa, que está a ~3000 msnm, se estableció una presión de 70.0 kPa. En el embalse de Cogua y Tominé, en cambio, se estableció una de 74.0 kPa, debido a que su altura es ~2600 msnm.