## Descripción general

Cada nodo ejecuta un programa en Python 2 sobre la MCU-PT. El programa cumple tres funciones: declarar ante la plataforma qué variables reporta el dispositivo, componer los valores de esas variables en cada ciclo, y publicarlos mediante el cliente IoE del simulador.

El código es idéntico en los tres nodos salvo por una constante: la presión atmosférica, cuyo valor depende de la altitud del punto de monitoreo.

## Nodo Publicador

```python
# ---------------------------------------------------------------
# Nodo de monitoreo hidrico - Cliente MQTT
# Red Sabana Centro - Actividad de refuerzo #2.3
#
# Publica cinco variables ambientales hacia el broker MQTT
# siguiendo el esquema de topicos sabanacentro/<punto>/<variable>
# ---------------------------------------------------------------

import mqttclient
import random
from time import *

# --- Configuracion del nodo -------------------------------------

BROKER    = "192.168.1.102"
USUARIO   = "admin-sabana"
CLAVE     = "sabana123"
PUNTO     = "neusa"          # cambiar por cogua / tomine
QOS       = "0"
INTERVALO = 10000            # ms entre ciclos de publicacion

# --- Rangos de las variables ------------------------------------
# Basados en promedios climatologicos IDEAM para Sabana Centro
# y calculo barometrico estandar para la altitud del sitio.
# Ver seccion de Referencias.

TEMP_AMBIENTE_MIN, TEMP_AMBIENTE_MAX = 9.0, 20.0
HUMEDAD_MIN,       HUMEDAD_MAX       = 85.0, 90.0
TEMP_AGUA_MIN,     TEMP_AGUA_MAX     = 8.0, 13.0
LUZ_MIN,           LUZ_MAX           = 0.0, 100000.0
PRESION_KPA = 70.0           # ~3.000 msnm (Neusa)

# --- Callbacks --------------------------------------------------
# Sin CLI.exit(): el nodo publica de forma autonoma y no debe
# terminar la ejecucion tras cada operacion.

def on_connect(status, msg, packet):
	print "[CONNECT] " + str(status) + ": " + str(msg)

def on_publish(status, msg, packet):
	print "[PUBLISH] " + str(status) + ": " + str(msg)

def on_disconnect(status, msg, packet):
	print "[DISCONNECT] " + str(status) + ": " + str(msg)

# --- Logica del nodo --------------------------------------------

def valorAleatorio(minimo, maximo):
	return round(random.uniform(minimo, maximo), 2)

def topico(variable):
	return "sabanacentro/" + PUNTO + "/" + variable

def publicarLectura():
	mqttclient.publish(topico("temp_ambiente"),
		str(valorAleatorio(TEMP_AMBIENTE_MIN, TEMP_AMBIENTE_MAX)), QOS)
	delay(500)

	mqttclient.publish(topico("humedad"),
		str(valorAleatorio(HUMEDAD_MIN, HUMEDAD_MAX)), QOS)
	delay(500)

	mqttclient.publish(topico("temp_agua"),
		str(valorAleatorio(TEMP_AGUA_MIN, TEMP_AGUA_MAX)), QOS)
	delay(500)

	mqttclient.publish(topico("luz"),
		str(valorAleatorio(LUZ_MIN, LUZ_MAX)), QOS)
	delay(500)

	mqttclient.publish(topico("presion"),
		str(PRESION_KPA), QOS)

def main():
	mqttclient.init()
	mqttclient.onConnect(on_connect)
	mqttclient.onPublish(on_publish)
	mqttclient.onDisconnect(on_disconnect)

	mqttclient.connect(BROKER, USUARIO, CLAVE)
	delay(5000)   # margen para completar CONNECT / CONNACK

	while True:
		publicarLectura()
		delay(INTERVALO)

if __name__ == "__main__":
	main()
```

## Explicación de los componentes

### `topico(variable)`

Construye la cadena completa del tópico a partir del identificador del punto y el nombre de la variable, materializando el esquema jerárquico documentado. Cambiar la constante PUNTO reubica todas las publicaciones del nodo bajo su propia rama, sin tocar el resto del programa.

### `publicarLectura()` 

Publica las cinco variables en tópicos independientes. La pausa de 500 ms entre publicaciones evita que los envíos se solapen sobre el mismo socket TCP y hace más legible la captura del tráfico en modo Simulation.

### `main()` 

Inicializa el cliente, registra los callbacks, establece la conexión con el broker y entra en el bucle de publicación. La espera de cinco segundos tras connect() da margen a que se complete el intercambio CONNECT/CONNACK; publicar antes de recibir la confirmación produce el error Not connected to broker.

Ahora, la diferencia por nodo fue el valor de la presión atmosférica, ya que depende de la altura (en msnm) a la que está ese embalse. En el embalse de Neusa, que está a ~3000 msnm, se estableció una presión de 70.0 kPa. En el embalse de Cogua y Tominé, en cambio, se estableció una de 74.0 kPa, debido a que su altura es ~2600 msnm.

## Tablero Suscriptor

En el PC de las autoridades, la plantilla se emplea sin modificar su lógica Python: la aplicación se usa en modo interactivo para conectarse al broker y suscribirse. Lo que sí se modificó es su interfaz gráfica, para presentar los valores de forma legible.

La plantilla original muestra cada mensaje recibido como una línea JSON cruda, lo que resulta poco práctico para un tablero de monitoreo: quince variables llegando cada diez segundos producen un flujo continuo de texto donde el valor actual de cada punto se pierde entre las lecturas anteriores.

La modificación sustituye la función `message_received()` del archivo `[gui]script.js` por una versión que descompone el tópico recibido y actualiza una tabla de monitoreo.

```javascript
var SITIOS = ["neusa", "cogua", "tomine"];
var VARIABLES = ["temp_ambiente", "humedad", "temp_agua", "luz", "presion"];
var UNIDADES = {
	"temp_ambiente": "°C",
	"humedad": "%",
	"temp_agua": "°C",
	"luz": "lux",
	"presion": "kPa"
};

function crearTablero() {
	if ($("#tablero").length > 0) { return; }

	var html = "<div class='panel panel-default' id='tablero'>";
	html += "<div class='panel-heading'>Tablero de Monitoreo Hídrico</div>";
	html += "<div class='panel-body'><table class='table'>";
	html += "<tr><th>Variable</th>";

	for (var i = 0; i < SITIOS.length; i++) {
		html += "<th>" + SITIOS[i].toUpperCase() + "</th>";
	}
	html += "</tr>";

	for (var v = 0; v < VARIABLES.length; v++) {
		html += "<tr><td>" + VARIABLES[v] + "</td>";
		for (var s = 0; s < SITIOS.length; s++) {
			html += "<td id='celda-" + SITIOS[s] + "-" + VARIABLES[v] + "'>—</td>";
		}
		html += "</tr>";
	}

	html += "</table></div></div>";
	$("#messagesPanel").before(html);
	$("#tablero td, #tablero th").css("color", "#fff");
}

function message_received(data) {
	crearTablero();

	var partes = data.topic.split("/");
	if (partes.length === 3) {
		var sitio = partes[1];
		var variable = partes[2];
		var unidad = UNIDADES[variable] || "";
		$("#celda-" + sitio + "-" + variable).text(data.payload + " " + unidad);
	}

	$("#messagesPanelBody").append("<samp class=\"message\"></samp><br>");
	$(".message").last().text(JSON.stringify(data));
}
```

### Funcionamiento

Funcionamiento

La tabla se construye una sola vez, al llegar el primer mensaje, con las variables como filas y los puntos de monitoreo como columnas. Cada celda recibe un identificador derivado de la combinación punto–variable.

Al recibir un mensaje, la función descompone su tópico en sus tres niveles. El segundo nivel identifica el punto de monitoreo y el tercero la variable, lo que permite localizar la celda correspondiente y actualizarla con el valor y su unidad. Los puntos que aún no han publicado muestran un guión.

Esta correspondencia directa entre la estructura del tópico y la estructura de la tabla ilustra el valor práctico de un esquema jerárquico bien diseñado: la organización de los datos en la interfaz se deriva del propio tópico, sin necesidad de metadatos adicionales.

La lista de mensajes en bruto se conserva debajo de la tabla, como registro del flujo recibido.